# kakuho

イベント・ステージ・座席・チケット・予約を管理する Web アプリ。FastAPI + React の monorepo。GitHub description: 「席、確保しときました」。

## スタック

- Backend: Python / FastAPI / SQLAlchemy（ドライバは psycopg 3 = `psycopg[binary]`）/ Alembic / pydantic-settings / PyJWT / argon2-cffi + bcrypt / slowapi / gunicorn (prod) + uvicorn (dev)（uv 管理）
- Frontend: TypeScript / React / Vite / MUI（@mui/x-date-pickers）/ react-router / React Hook Form / axios / date-fns / react-zxing + qrcode.react（QR スキャン・生成）/ Biome / vitest（npm 管理）
- DB: PostgreSQL（本番）/ SQLite in-memory（テスト）
- 認証: JWT（HttpOnly Cookie、PyJWT 直叩き）。パスワードは argon2id でハッシュし、既存の bcrypt ハッシュは検証のみ対応
- デプロイ: Render（BE: Web Service / FE: Static Site）

## 開発

```bash
# Backend (uv)
cd backend
uv sync --group dev
uv run uvicorn main:app --reload    # :8000
uv run pytest tests/ -v

# Frontend (npm)
cd frontend/app
npm install
npm run dev                          # :5173
npm run test:run
npm run build
```

環境変数（`.env.example` は無い）:

- backend（`backend/.env` または環境変数）: `DATABASE_URL` と `SECRET_KEY` が必須。そのほかの任意項目は `backend/config.py` を参照
- frontend: `VITE_APP_API_URL`（未設定なら `http://127.0.0.1:8000/`）

マイグレーションは Alembic。接続先は `alembic.ini` の `sqlalchemy.url`（本番の Render PostgreSQL）で `DATABASE_URL` は読まないため、手元で `alembic upgrade` を打つと本番に効く（詳細は `backend/README.md`）。

## デプロイ

- Render が GitHub push を検知して自動デプロイ
- CI は `.github/workflows/`（`ci.yml` / `test.yml`）、PR レビューは `gemini-review.yml`

## 運用ルール

- main 直 commit 禁止、PR 経由でマージ
