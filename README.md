# Github
A MERN based Github replica with custom version control implemented from scratch.

## Setup

The backend reads its settings from environment variables. Copy `backend-main/.env.example` to `backend-main/.env` and fill in your own values. The `.env` file is ignored by Git and must never be committed.

```bash
cd backend-main && npm install && node index.js start   # API server
cd frontend-main && npm install && npm run dev          # web app
```
