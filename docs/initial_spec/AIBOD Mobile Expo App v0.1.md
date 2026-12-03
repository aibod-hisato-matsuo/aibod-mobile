# AIBOD Mobile — Bootstrap & Vertical Slice Implementation Spec v0.1

2026-12-03 | Draft | M0–M1 | iOS / Expo / Django / Tailscale

## 1. Objective

既存Workcode Management Systemの実データ1件をiPhoneに表示する。SVA Design Factoryは接続契約の調査まで。Chat、登録、Spec Viewer、TestFlight外部審査は後続Milestone。Mockによる成功を実接続成功とみなさない。

## 2. Repository bootstrap

新規の空Repositoryで実行する。既存ファイルを上書きしない。

```sh
mkdir aibod-mobile && cd aibod-mobile
git init
mkdir -p apps services contracts/upstream deploy specs fixtures/demo
npx create-expo-app@latest apps/mobile
cd apps/mobile
npx expo install expo-dev-client expo-secure-store
npm install @tanstack/react-query zod
cd ../..
mkdir -p services/gateway
cd services/gateway
python3 -m venv .venv
source .venv/bin/activate
pip install django djangorestframework httpx 'psycopg[binary]' gunicorn
python -m django startproject config .
python manage.py startapp registry
```

Expo SDK・Node・Python・依存パッケージは互換性確認後に固定し、lockfileをコミットする。生成されたExpo Router構成を確認してから変更する。

```text
aibod-mobile/
  apps/mobile/             # Expo Router, TypeScript
  services/gateway/        # Django REST Framework
    config/
    registry/
    integrations/workcode/
    integrations/sva/
    tests/
  contracts/mobile-api.openapi.yaml
  contracts/upstream/workcode.yaml
  contracts/upstream/sva.yaml
  deploy/compose.yaml
  fixtures/demo/workcodes.json
  specs/bootstrap.md
  AGENTS.md
  README.md
```

## 3. API discovery (Track A)

両既存Repositoryを読み取り調査し、endpoint、HTTP method、認証、権限、ID、検索、ページング、エラー、登録・採番、revisionを確認する。source pathとcommit SHAを証拠として残す。未確認はunverified、未実装はmissingとする。既存コードやDBを変更しない。秘密情報を出力しない。

成果物: contracts/upstream/{workcode,sva}.yaml と gap-analysis.md。実APIが未確認の場合Real Adapterは有効化しない。

## 4. Gateway contract (Track B)

以下は新規Gateway APIであり、既存APIの実態を表すものではない。

| Method | Path | Auth |
|---|---|---|
| GET | /api/v1/health | minimal anonymous |
| POST | /api/v1/auth/login | credentials |
| POST | /api/v1/auth/refresh | refresh token |
| POST | /api/v1/auth/logout | authenticated |
| GET | /api/v1/me | authenticated |
| GET | /api/v1/capabilities | authenticated |
| GET | /api/v1/registries/workcode/records?q=&limit=20 | workcode.read |
| GET | /api/v1/registries/workcode/records/{id} | workcode.read |

Response example (synthetic fixture):

```json
{"data":{"ref":{"source_system":"workcode","resource_type":"workcode","id":"DEMO-001"},"title":"生産計画（サンプル）","summary":"Mock fixture"},"meta":{"mode":"mock","request_id":"example"}}
```

一覧はdata配列、meta.next_cursor（nullable）。limit最大50。エラーはerror.code/message/retryableとmeta.request_id。401/403/404/429/502/503/504を区別する。healthは内部URL・秘密情報を返さない。OpenAPIを正本としてTypeScript clientを生成する。

## 5. Adapter

M1は同期DRF view + 同期httpxを採用し、前仕様のasync Protocolは将来の非同期化候補とする。

```python
from typing import Protocol

class WorkcodeAdapter(Protocol):
    def search(self, query: str, limit: int, cursor: str | None, context: dict) -> dict: ...
    def get(self, resource_id: str, context: dict) -> dict: ...
```

Mockは合成fixtureのみ。Realは確認済み契約に基づく。接続先はサーバ設定で固定、TLS検証必須、redirect禁止、timeout設定。認可済み利用者コンテキストを伝達し、上流が利用者単位認可を提供しない場合はGateway側で明示的に許可範囲を制限する。制限できなければ接続を停止する。上流障害時にMockへ自動切替しない。

## 6. Authentication

既存共通認証を優先。未確定の場合は検証用Django user + 短寿命access token（15分案）+ rotation/revocation対応refresh token（7日案）。実装には検証済みライブラリを採用し、独自暗号は作らない。ログインrate limit、失効、logout、権限変更を検証する。iOSではrefresh tokenをSecureStore、access tokenをメモリに保持。認証失敗時はfail closed。Tailnet参加だけで認証済みとしない。

## 7. Deployment

Gateway Dockerfileは固定依存をインストールし非rootでgunicorn config.wsgi:applicationを起動。Composeの例（DockerfileとsettingsはAgentが実装する）:

```yaml
services:
  gateway:
    build: ../services/gateway
    env_file: .env
    ports:
      - "127.0.0.1:8000:8000"
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:17
    env_file: .env
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 10
volumes:
  pgdata:
```

.env.example: DJANGO_SECRET_KEY, DJANGO_ALLOWED_HOSTS, DATABASE_URL, POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB, APP_ENV, WORKCODE_ADAPTER_MODE, WORKCODE_API_BASE_URL, WORKCODE_API_TOKEN。実.envはgitignore。DEBUG=false、ALLOWED_HOSTSは実hostnameに限定。proxy HTTPS設定は信頼境界を確認して設定。DBポート非公開。internal環境ではmock禁止、developmentでは明示選択。migrationは明示的に実行。

```sh
docker compose -f deploy/compose.yaml up -d db
docker compose -f deploy/compose.yaml run --rm gateway python manage.py migrate
docker compose -f deploy/compose.yaml up -d gateway
curl --fail http://127.0.0.1:8000/api/v1/health
```

## 8. Tailscale

既存Serve設定・ACL/Grants・MagicDNS・HTTPS有効化状況を確認。専用hostまたは競合しない構成で、管理者承認後に設定する。以下はCLIバージョン確認後に実行する例。

```sh
tailscale status
tailscale serve status
tailscale serve --help
tailscale serve --bg http://127.0.0.1:8000
tailscale serve status
```

Funnel禁止。iPhoneをTailnetに参加させ、Safariで実際のhttps://<host>.<tailnet>.ts.net/api/v1/healthを確認。Wi-Fiと携帯回線で検証。証明書検証を無効化しない。既存Serve設定をresetしない。

## 9. Mobile UI

Expo Router: login / home / registry/workcode/index / registry/workcode/[id] / settings。Homeに接続先環境とGateway状態、Mockの場合は常時Mock表示。検索debounce 300ms、一覧20件、詳細、loading/empty/error/retry。AppState復帰時に疎通・認証を再確認。永続的なRegistry cacheなし、logoutでquery cache消去。外部URLや任意Gateway入力を許可しない。EXPO_PUBLIC_GATEWAY_BASE_URLは公開可能な設定値であり秘密を入れない。

## 10. iOS development build

```sh
cd apps/mobile
npx expo-doctor
npx eas-cli@latest build:configure
npx eas-cli@latest device:create
npx eas-cli@latest build --platform ios --profile development
npx expo start --dev-client
```

EAS project、Apple法人Team、Bundle ID com.aibod.mobile（仮）を管理者が確定。実機UDID登録と署名が必要。Metroへの接続は開発時のみ必要。必要に応じてLANまたは承認済み開発接続を使う。TestFlightはstore distributionの別profileで後続実施。最新Apple/Expo要件は着手時に公式資料で確認する。

## 11. Acceptance gates

| Gate | Evidence |
|---|---|
| M0-A | 両上流のCapability Contractと根拠 |
| M0-B | lint/typecheck/tests成功、lockfile、OpenAPI |
| M1a | Mock検索・詳細を実機で表示、Mock明示 |
| M1b | Tailnet HTTPS、認証、権限拒否、切断復帰 |
| M1c | Real Adapterで実Workcode 1件を表示、上流ID一致 |
| M1d | 上流停止時にエラー、Mock fallbackなし |

M1完了にはM1cが必須。API不足はblockerとして記録。401/403、timeout、TLS失敗、404、空検索、ページング、logout、ログの秘密情報非出力をテスト。実機未実施は未実施と記録する。

## 12. Agent execution task

1. AGENTS.mdを作成し、上記guardrailsを反映する。
2. Expo/Gatewayを初期化し、Mockでcontract testを実装する。
3. OpenAPI、Docker Compose、README、.env.exampleを整備する。
4. 実機疎通手順を記載し、実施可能なテストを実行する。
5. API discoveryの結果が揃ったらReal Adapterを追加する。上流変更は別承認。
6. 実装結果、変更ファイル、テスト結果、未実施事項、次の課題を報告する。

禁止: 既存DB直接アクセス、未確認APIの捏造、秘密のcommit、TLS無効化、Funnel、本番データのfixture化、無断の上流変更・Apple申請・ACL変更。Chat・登録は今回実装しない。

## 13. Pending decisions

実Repository名・URL、認証方式、Gateway host、Apple Team、SDK/依存versionは未確認。Django同期構成、PostgreSQL 17、token TTL、Mock-firstは提案値。実コード・実機・審査は本仕様作成時点で未検証。
