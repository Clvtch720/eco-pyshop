# Eco-PyShop

Eco-PyShop is a full-stack e-commerce application built with FastAPI, React, PostgreSQL, and Redis.

## Features

- JWT-based registration and login
- Customer and administrator roles
- Product catalog with search and price filters
- Redis-backed shopping cart
- Order creation and order history
- Administrator product and order management
- PostgreSQL persistence through SQLAlchemy and Alembic
- Interactive FastAPI API documentation

## Stack

| Area | Technology |
|---|---|
| Frontend | React 19, React Router, Axios, Tailwind CSS |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Authentication | JWT with `python-jose` and bcrypt |
| Data stores | PostgreSQL, Redis |
| Infrastructure | Docker Compose |

## Project Structure

```text
eco-pyshop/
├── backend/
│   ├── app/
│   │   ├── api/v1/routes/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│   ├── alembic/
│   └── requirements.txt
├── frontend/
│   └── src/
├── docker-compose.yml
└── README.md
```

## Getting Started

### Prerequisites

- Docker with Docker Compose
- Node.js and npm

### 1. Configure the backend

Create a `.env` file in the repository root:

```env
POSTGRES_USER=pyshop
POSTGRES_PASSWORD=secret123
POSTGRES_DB=pyshop
POSTGRES_HOST=db
POSTGRES_PORT=5432

REDIS_HOST=redis
REDIS_PORT=6379

SECRET_KEY=replace-with-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

BACKEND_CORS_ORIGINS=["http://localhost:5173"]
```

Use a strong `SECRET_KEY` outside local development. The `.env` file is ignored by Git.

### 2. Start PostgreSQL, Redis, and the API

```bash
docker compose up --build -d
docker compose exec backend alembic upgrade head
```

The API is available at `http://localhost:8000`. Interactive documentation is available at `http://localhost:8000/docs`.

To add the sample catalog:

```bash
docker compose exec backend python -m app.db.seed
```

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## API

The API is versioned under `/api/v1`:

| Resource | Endpoints |
|---|---|
| Authentication | `/auth/register`, `/auth/login` |
| Products | `/products` |
| Cart | `/cart` |
| Orders | `/orders` |

Most cart and order endpoints require a Bearer JWT. Product creation, updates, deletion, and global order management require an administrator account.

## Local Development

Run frontend checks:

```bash
cd frontend
npm run lint
npm run build
```

Stop the backend services:

```bash
docker compose down
```

To remove the local database volume as well:

```bash
docker compose down -v
```
