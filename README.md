# Card renewal portal

A Next.js and Flask demo for tracking a card renewal and exchanging messages about it. SQLite stores the renewal, its progress events and the conversation. The demo uses a fixed operator and a seeded renewal.

## Run locally

Start the backend from the repository root in one terminal.

```sh
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Start the frontend in another terminal with Node.js and npm.

```sh
cd frontend
npm ci
npm run dev
```

Open [the portal](http://localhost:3000). Next.js forwards `/api/` requests to `http://127.0.0.1:5000`. Set `BACKEND_API_URL` before starting Next.js if Flask runs elsewhere. Set `DATABASE_PATH` to override `backend/instance/renewals.sqlite`.

## Check the conversation

Open [the seeded renewal](http://127.0.0.1:5000/api/renewals/demo-renewal-1), send a message through the portal and refresh. The message should persist and the renewal status should stay the same.

`POST /api/renewals/demo-renewal-1/messages` accepts JSON with `text` of up to 2,000 characters and a UUID `request_id`. Retry with the same ID and text to retrieve the original message. Changing the text while reusing the ID produces a conflict.

## Tests

Run `python -m pytest` from `backend/` with the virtual environment active. In `frontend/` run `npm run lint` and `npm run typecheck`. The [API tests](backend/tests/test_api.py) cover validation, persistence, access checks and duplicate submissions.
