# AI Appointment Booking Chatbot

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

An end-to-end chatbot that books appointments through conversation. A LangChain service handles the multi-turn dialogue, an Express API handles auth, tokens and appointment records, and PostgreSQL stores users, appointments and chat sessions.

Built as a take-home engineering assessment. The brief is in [`description.md`](description.md).

## Architecture

```mermaid
flowchart LR
    FE["chatbot-frontend<br/>Next.js + Redux"] -->|REST / JWT| BE["chatbot-backend<br/>Express API :3001"]
    BE -->|/chat| AI["chatbot-ai<br/>FastAPI + LangChain :8000"]
    AI -->|create / update appointments| BE
    AI --> LLM["LLM provider<br/>OpenAI or Anthropic"]
    BE --> DB[("PostgreSQL<br/>users · appointments · chat_sessions")]
```

| Service | Stack | Responsibility |
|---|---|---|
| [`chatbot-ai`](chatbot-ai) | Python, FastAPI, LangChain | Conversation state and memory, LLM-based extraction of date, time, service and intent, availability checks, booking flow, interaction logging |
| [`chatbot-backend`](chatbot-backend) | Node.js, Express, `pg` | Signup and login with JWT, short-lived chatbot tokens, appointment CRUD, validation, logging and rate-limit middleware, Swagger docs |
| [`chatbot-frontend`](chatbot-frontend) | Next.js, TypeScript, Redux Toolkit, Tailwind | Login and signup, session handling, protected routes |

## How the booking flow works

1. The user sends a message. The AI service loads that session's conversation memory.
2. An LLM call with structured output pulls out `date`, `time`, `service_type` and `intent` (book, confirm, cancel, reschedule or general).
3. If details are missing or unclear, the bot asks a follow-up question instead of guessing.
4. Once it has everything, it checks the slot's availability, offers alternatives if the slot is taken, and asks for confirmation.
5. On confirmation, it creates or updates the appointment through the backend API and logs the interaction.

## API

Backend, served under `/api`:

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/signup` | Create an account |
| POST | `/auth/login` | Log in and receive a JWT |
| POST | `/chatbot/token` | Issue a short-lived chatbot access token |
| POST | `/chatbot/message` | Send a message to the bot |
| GET | `/appointments` | List your appointments |
| GET | `/appointments/availability` | Check open slots |
| GET | `/appointments/:id` | Get one appointment |
| PUT | `/appointments/:id` | Update an appointment |
| DELETE | `/appointments/:id` | Cancel an appointment |

In development, Swagger UI is served at `/api-docs`. Set `SWAGGER_ENABLED=true` to turn it on in other environments.

AI service: `POST /chat` and `GET /health`.

## Database

The schema is in [`chatbot-backend/src/database`](chatbot-backend/src/database): DDL in `schema.sql`, sample rows in `data.sql`, the indexing strategy in `indexing.sql`, and migrations run with `node-pg-migrate`.

## Running locally

Requirements: Docker, Node.js 18+, Python 3.11+, and an OpenAI or Anthropic API key.

```bash
# 1. Postgres and the backend API (http://localhost:3001)
cd chatbot-backend
docker compose up -d

# 2. AI service (http://localhost:8000)
cd ../chatbot-ai
cp .env.example .env    # set OPENAI_API_KEY or ANTHROPIC_API_KEY and LLM_PROVIDER
export BACKEND_API_URL=http://host.docker.internal:3001/api
docker compose up -d

# 3. Frontend (http://localhost:3000)
cd ../chatbot-frontend
cp .env.example .env.local
npm install && npm run dev
```

> The AI service's backend URL defaults to port 3000, but the backend listens on 3001. Set `BACKEND_API_URL` as shown above.

## Tests

```bash
cd chatbot-ai && pytest            # flow, state manager, LLM provider, storage, integration
cd chatbot-backend && npm test     # services, middleware and API integration tests (Jest)
```

## Status

The AI service, backend API, database schema and tests are in place. The frontend has authentication (login, signup, protected routes). The chat screen is not built yet.

## License

[MIT](LICENSE)
