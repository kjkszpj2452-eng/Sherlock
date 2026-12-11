# SHERLOCK v0.2.0 — Authorized Organization Audit

A local-first dashboard for auditing **organization-owned public accounts** listed in an explicit authorization inventory. It is not a general-purpose people-search or identity-resolution tool.

## Implemented in this release
1. Modular connector registry and async HTTP engine.
2. React + Vite dashboard with connector registry, latest results, history, and exports.
3. Exact handle comparison and conservative confidence labels.
4. SQLite by default; PostgreSQL through `DATABASE_URL`.
5. JSON, CSV, and PDF reports.
6. Docker Compose development deployment with API, frontend, and PostgreSQL.
7. Authorization expiry/ticket/asset-owner checks, bounded concurrency, timeouts, local audit records.

## Connectors
- GitHub public user API — public API.
- GitLab public user API — public API.
- Bluesky public profile endpoint — public API; handle resolution can require the full handle.
- Chess.com public player API — public API.
- Lichess public user API — public API.
- Reddit — OAuth app credentials required; configure only an organization-approved app.
- Stack Exchange — connector explains limitation: username search requires site-specific user ID, so no speculative username lookup is attempted.

Connector coverage is intentionally API-led. A source is not added merely because it has a login page or a publicly viewable website. Do not scrape platforms or bypass access controls. Dating services and private messaging services are excluded.

## Termux (Android)
Termux runs the API locally; the React UI can be served by Vite if Node.js is available in your Termux package repository.

```sh
pkg update && pkg upgrade
pkg install python nodejs-lts
cd SHERLOCK-v0.2.0/backend
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
cp authorized_targets.example.json authorized_targets.json
# Edit authorized_targets.json and .env using nano.
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

In another Termux session:
```sh
cd SHERLOCK-v0.2.0/frontend
cp .env.example .env
npm install
npm run dev
```
Open `http://127.0.0.1:5173`. If `nodejs-lts` is unavailable on your Termux build, use the API dashboard/docs at `http://127.0.0.1:8000/docs` or run the frontend on a PC.

## Docker (PC/server)
1. Copy `backend/authorized_targets.example.json` to `backend/authorized_targets.json` and edit it.
2. Change the example database password in `docker-compose.yml`.
3. Run `docker compose up --build`.
4. Open `http://127.0.0.1:5173`.

Do not expose this development stack directly to the internet. Add authentication, TLS, secrets management, backups, and a security review before any multi-user deployment.

## Authorization inventory
Every entry must represent an account owned by or explicitly authorized for audit by the organization. Use a real approval ticket, expiry, and named asset owner. The example record is a template, not evidence of permission. The authorization file is a workflow safeguard, not cryptographic proof of consent.

## API
- `GET /api/health`
- `GET /api/connectors`
- `POST /api/audit` — runs only configured authorized targets
- `GET /api/history`
- `GET /api/report/json`
- `GET /api/report/csv`
- `GET /api/report/pdf`

## Important limitations
- Exact username equality is evidence of a platform handle match only, not proof of common identity.
- API responses may omit fields, rate-limit requests, or change.
- No arbitrary username input, private profiles, private messages, dating-app enumeration, deanonymization, contact discovery, search-engine scraping, or authentication automation.
- This is a development starter. Test with assets your organization owns and review local laws, platform terms, and retention obligations.

## Official API references
- GitHub: https://docs.github.com/en/rest/users/users
- GitLab: https://docs.gitlab.com/api/users/
- Bluesky: https://docs.bsky.app/docs/api/app-bsky-actor-get-profile
- Mastodon: https://docs.joinmastodon.org/methods/accounts/
- YouTube: https://developers.google.com/youtube/v3/docs/channels/list
- Twitch: https://dev.twitch.tv/docs/api/reference/#get-users
- Steam: https://steamcommunity.com/dev
- Reddit: https://www.reddit.com/dev/api/
- Chess.com: https://www.chess.com/news/view/published-data-api
- Lichess: https://lichess.org/api
