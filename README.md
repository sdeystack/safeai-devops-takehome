# Tiny HTTP service

A small Python 3.12 HTTP service using only the standard library.

## Endpoints

- `GET /health` returns `{"status":"ok"}`.
- `GET /` returns JSON with the running hostname and a configurable message.

The root message comes from the `MESSAGE` environment variable. If it is unset,
the service uses `Hello from the service!`.

## Run with Docker Compose

Start and build the service with:

```sh
docker compose up --build -d
```

Compose publishes port 8080, checks `/health` using Python's standard library,
and restarts the service unless it is explicitly stopped.

Check the endpoints:

```sh
curl http://localhost:8080/health
curl http://localhost:8080/
```

In Windows PowerShell, `curl` may be an alias for `Invoke-WebRequest`. Use
`curl.exe` for the commands above, or use PowerShell's `Invoke-RestMethod`:

```powershell
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod http://localhost:8080/
```

The health response should be `{"status": "ok"}`. The root response includes
the container hostname and `Hello from Docker Compose!`.

Check container health and logs:

```sh
docker compose ps
docker compose logs web
```

Stop the service:

```sh
docker compose down
```

## Run tests locally

No packages need to be installed. From the repository root, run:

```sh
python -m unittest discover -s tests -v
```

If Python is not installed locally, run the tests in the official Python image
with Docker. From the repository root in Windows PowerShell:

```powershell
docker run --rm -v "${PWD}:/app" -w /app python:3.12-slim python -m unittest discover -s tests -v
```
