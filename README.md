# Simple Maven Java Project with GitHub Actions

This project contains:
- A simple Java application (`App.java`)
- A unit test (`AppTest.java`)
- A Dockerfile
- A GitHub Actions pipeline with these points:
  - `Git Checkout`
  - `Build`
  - `Test`
  - `Docker Push`
  - `Deploy`

## Run locally

```bash
mvn clean test
```

## Build Docker image locally

```bash
docker build -t java-project:local .
```

## GitHub Actions workflow

Workflow file:

`.github/workflows/ci-cd.yml`

It pushes container images to `ghcr.io/<owner>/java-project` on `main` branch pushes.
