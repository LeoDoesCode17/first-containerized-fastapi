# First Containerized FastAPI App

This project is a minimal example of running a **FastAPI** application with a **PostgreSQL** database using **Docker Compose**. It is designed so the same stack can run on any machine with Docker installed.

## Project structure

```text
first-containerized/
├── docker-compose.yml
├── .env
├── .env.example
├── .gitignore
└── fastapi/
    ├── Dockerfile
    ├── requirements.txt
    └── app/
        └── main.py
```

- `docker-compose.yml` – defines the `postgres` and `fastapi` services.  
- `.env` – real environment variables (not committed) used by Docker Compose.  
- `.env.example` – template env file with the same variable names, without secrets.  
- `fastapi/Dockerfile` – builds the FastAPI image (installs deps and runs Uvicorn).  
- `fastapi/app/main.py` – FastAPI application code.

## Prerequisites

- Docker  
- Docker Compose (comes with recent Docker Desktop / Docker Engine)

## Environment variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Then edit `.env` and set values, for example:

```env
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
POSTGRES_DB=mydb
DATABASE_URL=postgresql://myuser:mypassword@postgres:5432/mydb
```

Notes:

- `POSTGRES_*` are used by the official Postgres image in `docker-compose.yml`.  
- `DATABASE_URL` is used by the FastAPI app to connect to Postgres.  
- The host in `DATABASE_URL` is `postgres` (the service name), not `localhost`, because FastAPI connects over the internal Docker network.

## Running the stack

From the project root:

```bash
docker compose up --build
```

This will:

- Create a Docker network and a `pgdata` volume for Postgres data.  
- Start the `postgres` service and wait for it to become healthy.  
- Build the FastAPI image and start the `fastapi` service.

Once running:

- API root: <http://localhost:8000>  
- Interactive docs (Swagger UI): <http://localhost:8000/docs>

To stop the services:

```bash
docker compose down
```

The `pgdata` volume is preserved, so database data persists between runs.

## Development notes

- The FastAPI container runs Uvicorn with:

  ```text
  uvicorn app.main:app --host 0.0.0.0 --port 8000
  ```

- If you want local development without Docker, you can create a virtualenv, install dependencies from `fastapi/requirements.txt`, and run:

  ```bash
  cd fastapi
  uvicorn app.main:app --reload
  ```

  Make sure your local `DATABASE_URL` points to a reachable Postgres instance.