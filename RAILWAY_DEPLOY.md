# REX GLORY V3 — Railway deployment

## Deploy
1. Upload this ZIP to a GitHub repository and connect the repository to Railway.
2. Railway should detect Python and install `requirements.txt`.
3. The start command is `python app.py` (also configured in `railway.json` and `Procfile`).
4. In Railway Variables, set `ADMIN_PASSWORD` to a new, strong admin password. Do not use the source-code default.
5. Deploy, then open the generated Railway domain.

## Persistent data (recommended)
The app writes users, notices, account caches, and team JSON files. Railway's container filesystem is not a safe place for data that must survive redeploys.
1. Add a Railway Volume and mount it at `/data`.
2. Add the variable `DATA_DIR=/data`.
3. Redeploy. The included starter `users.json` and `notices.json` are copied into an empty volume on first startup.

## Notes
- Railway supplies `PORT`; the app binds to `0.0.0.0` and reads that variable.
- Python 3.11 is selected for a consistent deployment runtime.
- This package keeps the existing pages and app behavior. Only Railway startup/dependency configuration and persistent-data directory handling were adjusted.
- A successful package build cannot guarantee external game/API services will accept connections; test the deployed service and its logs.
