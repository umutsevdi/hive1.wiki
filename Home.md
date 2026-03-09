# Hive1 Wiki

The Hive is an open source community platform.

## Building From Source

Use provided docker-compose file to launch the application.

```sh
docker-comopose up
```

## Quick Start: Run Web + Backend with Docker

This is the easiest path for someone unfamiliar with the project.

1. Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) if it is not already installed, then open it and wait until Docker says it is running.
2. Open a terminal in the repository root.
3. Create a root `test.env` file with the following content:

```env
POSTGRES_HOST=db
POSTGRES_USER=hive1
POSTGRES_PASSWORD=123
POSTGRES_DB=hive1

JWT_SECRET=change-this-secret
JWT_ISSUER=com.hive1

HIVE_PASSWORD=123
ALLOWED_ORIGINS=http://localhost:3000
```

4. Build and start the stack:

```bash
docker compose up --build
```

5. Open the applications:

- Web: `http://localhost:3000`
- Backend API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/docs/swagger-ui.html`

To stop everything:

```bash
docker compose down
```

To remove database data as well:

```bash
docker compose down -v
```


## Deployment

Deployment requires Dockerhub credentials and can be only done by merging 
to the master branch.

- [Front-end](./apps)
    `docker build -f apps/Dockerfile -t sevdiumut/hive-web:latest --build-arg  VITE_API={YOUR_ENDPOINT} .`
- [Back-end](./backend)
    `docker build -f backend/Hive1/Dockerfile -t sevdiumut/hive:latest .`


> [!TIP]
> Useful links:
> - [Back-end](https://github.com/umutsevdi/hive1/tree/master/backend/Hive1)
> - [Front-end](https://github.com/umutsevdi/hive1/tree/master/apps)
> - [Project Page](https://github.com/users/umutsevdi/projects/3)
> - [Mobile APK Guide for Milestone 1](https://github.com/umutsevdi/hive1/wiki/12-Using-the-Hive1-First-Milestone-APK)


