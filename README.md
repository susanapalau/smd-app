# smd-app

Personal finance ledger for the terminal: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

susanapalau
## Run it with Docker

The API, a PostgreSQL database and the web page, all in containers:

1. Copy `.env.example` to `.env` and choose your own password: `cp .env.example .env`
2. Start everything: `docker compose up --build`
3. The page is at http://localhost:8080 and the API at http://localhost:8000/api/accounts
4. Load the CSV file into the database (with your password from `.env`):
   `DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import`

Stop it with `docker compose down`. The data stays in the volume `pgdata`;
`docker compose down -v` deletes it.
