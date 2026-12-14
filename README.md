# Pragmatic Clean Architecture

This repository documents my progress of the [Milan Jovanović's Pragmatic Clean Architecture course](https://courses.milanjovanovic.tech/courses/pragmatic-clean-architecture-community/).

## Run Bookify with Docker Compose

1. Start Docker Desktop with Linux containers enabled.
2. Create `Bookify\.env` next to `docker-compose.yml` and add `BOOKIFY_DB_PASSWORD=<your-local-password>`. Replace the placeholder with a random alphanumeric password. This file is ignored by Git; Compose uses the same password for PostgreSQL and the API.
3. In Visual Studio, select the **Docker Compose** launch profile and start debugging. The API is available at `https://localhost:5001` with the development HTTPS certificate configured.

PostgreSQL data persists in the `bookify-db-data` volume. Use `bookify-db:5432` from the API container and `localhost:5432` from a database client on Windows. If you run the API directly on Windows instead of in Compose, set `ConnectionStrings:Database` in its .NET User Secrets to `Host=localhost;Port=5432;Database=bookify;Username=postgres;Password=<your-local-password>`.
