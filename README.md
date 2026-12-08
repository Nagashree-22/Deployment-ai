# DeployGuard AI

DeployGuard AI is a DevOps and SRE dashboard for deployment health, incident triage, preflight checks, pipeline analysis, and chaos simulations. It uses deterministic, offline rule-based analysis; a Gemini API key is optional.

## Requirements

- Node.js 20 or newer
- npm

## Run locally

```powershell
npm ci --legacy-peer-deps
Copy-Item .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). MongoDB is optional; without a reachable MongoDB instance, the app uses its in-memory store.

## Configuration

Copy `.env.example` to `.env.local` and set values as needed:

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | App port; defaults to `3000`. |
| `MONGODB_URI` | No | MongoDB connection string. In-memory storage is used when MongoDB is unavailable. |
| `GEMINI_API_KEY` | No | Optional Gemini key; rule-based analysis works without it. |

Do not commit `.env.local` or other secrets. The repository ignores local environment files and includes `.env.example` as a safe template.

## Checks

```powershell
npm test
npm run lint
npm run build
```

## Run with Docker Compose

```powershell
docker compose up --build
```

This starts the app and MongoDB. The dashboard is available at [http://localhost:3000](http://localhost:3000).
