#  Wallet Assignment API (FastAPI)

A clean **FastAPI** implementation of a wallet ledger with users, wallet transactions, and interactive **Swagger docs**.

---

##  Features
- User management (create, list)
- Wallet ledger with credit/debit support
- Real-time balance calculation
- Transaction history with optional **idempotency**
- RESTful API with **Swagger UI** and **OpenAPI JSON**
- SQLite by default, easy switch to Postgres

---

## Endpoints
- `GET /users` — List users with computed `balance`
- `POST /wallet/{user_id}/update` — Credit/debit a user wallet
- `GET /users/{user_id}/transactions` — List all transactions for a user
- `POST /users` — Create a user (helper for demo/testing)

Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)  
OpenAPI JSON: [http://localhost:8000/openapi.json](http://localhost:8000/openapi.json)

---

##  Run locally

### 1. Setup environment
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

2. Install dependencies
pip install -r requirements.txt
# For app + tests
pip install -r requirements-dev.txt

3. (Optional) Seed demo users
python -m app.seed

4. Start API
uvicorn app.main:app --reload

Run with Docker
docker build -t wallet-api .
docker run -p 8000:8000 wallet-api

Hosting Options

GitHub Codespaces (one-click cloud dev)

Railway / Render (Docker deploy, free tiers)

Fly.io (global container hosting)

 SQLite resets on redeploy in cloud. Use Postgres with DATABASE_URL for persistence.

Environment
Copy .env.example → .env
DATABASE_URL=sqlite:///./wallet.db
# Example Postgres:
# DATABASE_URL=postgresql+psycopg://user:pass@host:5432/dbname


Quick cURL sanity checks
# Create user
curl -X POST http://localhost:8000/users \
-H "Content-Type: application/json" \
-d '{"name":"Alice","email":"alice@example.com","phone":"+91-9000000099"}'

# Credit 250
curl -X POST http://localhost:8000/wallet/1/update \
-H "Content-Type: application/json" \
-d '{"amount":250.00,"description":"Signup bonus"}'

# List users
curl http://localhost:8000/users

# Get transactions
curl http://localhost:8000/users/1/transactions

Run Tests
pytest -q
