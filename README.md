# github-actions-ci

A small FastAPI app with a CI pipeline built on GitHub Actions. On every push, the pipeline runs the tests and builds the Docker image.

## What it does

1. **Test:** installs dependencies and runs `pytest`.
2. **Build:** builds the Docker image from the `Dockerfile`.

If a test fails, the pipeline stops and the build step never runs.

## Project structure

- `app.py`: FastAPI application (two endpoints: `/` and `/health`)
- `test_app.py`: pytest tests
- `requirements.txt`: Python dependencies
- `Dockerfile`: image recipe
- `.github/workflows/ci.yml`: the GitHub Actions pipeline

## Run it locally

Tests: create a virtual environment, install dependencies, run pytest.

Docker: build the image, run the container, call the endpoints.

The exact commands are in the next sections.

### Tests

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    pytest -v

### Docker

    docker build -t github-actions-ci .
    docker run -d --name test-app -p 8080:8080 github-actions-ci
    curl http://localhost:8080/
    curl http://localhost:8080/health
    docker rm -f test-app

## Comparison with Cloud Build

| Cloud Build | GitHub Actions |
|---|---|
| `cloudbuild.yaml` | `.github/workflows/ci.yml` |
| trigger set in the console | `on: push` written in the file |
| each step is a container | steps run on one virtual machine |

## Pipeline in action

The pipeline history: a green run, a deliberately broken test (red), and the fix (green).

![Actions history](docs/actions-history.png)

When a test fails, the pipeline stops at `Run tests` and the `Build Docker image` step is skipped:

![Failed run](docs/failed-run.png)
