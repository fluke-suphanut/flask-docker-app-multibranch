# Flask Docker Application

![Banner: a lab flask inside an open shipping container on a rail car, a bell on a post, and a small container car backing up along a dotted line on a second track](docs/banner.png)

Portfolio: https://suphanut.pages.dev

A RESTful Flask API that runs in a Docker container. It has CI/CD pipelines in Jenkins and GitHub Actions, and sends notifications through N8N.

<img src="https://miro.medium.com/v2/1*XzIRJGujfqAiOV2EIQgR_Q.png" width="300">


## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Docker Commands](#docker-commands)
- [Testing](#testing)
- [Jenkins Pipeline](#jenkins-pipeline)
- [GitHub Actions](#github-actions)
- [Webhook Payload Format](#webhook-payload-format)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Flask REST API** - Three `GET` endpoints: `/api/hello`, `/api/goodbye`, and `/api/users`
- **Docker Support** - A `Dockerfile` for the app and a `docker-compose.dev.yml` for development with auto-reload
- **Unit Testing** - pytest tests for `/api/hello`
- **Jenkins Pipeline** - A multibranch `Jenkinsfile` that tests, builds, pushes, and deploys to local Docker
- **GitHub Actions** - A workflow that tests, builds, and pushes the image to Docker Hub
- **Test Reports** - JUnit XML test results
- **Branch-based tags** - The short commit hash plus `latest` on `main`, and `dev-<build number>` on other branches
- **Production approval** - A manual approval step before the production deploy on `main`
- **Rollback** - A manual run that redeploys an earlier image tag to dev or prod
- **N8N Notifications** - Webhook calls on success and failure

## Project Structure

```
flask-docker-app-multibranch/
├── .github/
│   └── workflows/
│       └── main.yml            # GitHub Actions workflow
├── tests/
│   ├── __init__.py             # Test package initializer
│   ├── conftest.py             # Adds the project root to the import path
│   └── test_app.py             # Application tests and the test client fixture
├── app.py                      # Flask application
├── docker-compose.dev.yml      # Development container with auto-reload
├── Dockerfile                  # Docker build configuration
├── Jenkinsfile                 # Jenkins CI/CD pipeline
├── pytest.ini                  # Pytest configuration
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
└── .gitignore                  # Git ignore rules
```

## Prerequisites

- **Python 3.13** (the version the Dockerfile and both pipelines use)
- **Docker** (and Docker Compose for `docker-compose.dev.yml`)
- **Git**
- **Jenkins** (for the Jenkins pipeline)
- **N8N** (for notifications, optional)

## Quick Start

### 1. Clone Repository

```bash
git clone <repository-url>
cd flask-docker-app-multibranch
```

### 2. Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py

# Access the API
curl http://localhost:5000/api/hello
```

### 3. Docker Development

```bash
# Build Docker image
docker build -t flask-docker-app .

# Run container
docker run -p 5000:5000 flask-docker-app

# Access the API
curl http://localhost:5000/api/hello
```

### 4. Docker Compose with Auto-Reload

`docker-compose.dev.yml` mounts the project into the container and runs `flask run` with `FLASK_DEBUG=1`. It maps host port 5002 to container port 5000.

```bash
docker compose -f docker-compose.dev.yml up

# Access the API
curl http://localhost:5002/api/hello
```

## Docker Commands

Replace `<your-dockerhub-user>` with your Docker Hub username.

```bash
# Build image with tag
docker build -t <your-dockerhub-user>/flask-docker-app:latest .

# Run container in background
docker run -d -p 5000:5000 --name flask-app <your-dockerhub-user>/flask-docker-app:latest

# View logs
docker logs flask-app

# Stop container
docker stop flask-app

# Remove container
docker rm flask-app

# Push to Docker Hub
docker push <your-dockerhub-user>/flask-docker-app:latest
```

## Testing

```bash
# Install test dependencies
pip install -r requirements.txt

# Run all tests
pytest

# Run tests with verbose output
pytest -v

# Run specific test
pytest tests/test_app.py::test_hello_endpoint

# Generate XML report (the same command both pipelines run)
pytest -v --tb=short --junitxml=test-results.xml
```

For a coverage report, install `pytest-cov` first. It is not in `requirements.txt`.

```bash
pip install pytest-cov
pytest --cov=app
```

### Test Structure

- **Unit Tests**: `tests/test_app.py` - 4 tests for `/api/hello`: the JSON reply, the content type, 405 for `POST`, and 404 for an unknown path. It also defines the `client` fixture.
- **Path setup**: `tests/conftest.py` - Adds the project root to `sys.path` so the tests can import `app`.
- **Configuration**: `pytest.ini` - See [Test Configuration](#test-configuration).

## Jenkins Pipeline

The `Jenkinsfile` is a declarative pipeline for a Jenkins **Multibranch Pipeline** job. It uses `BRANCH_NAME` to choose the deploy target, so it needs a multibranch job.

### Parameters

| Parameter | Values | Use |
|-----------|--------|-----|
| `ACTION` | `Build & Deploy` (default), `Rollback` | Choose a normal build or a rollback |
| `ROLLBACK_TAG` | Image tag, for example a short commit hash or `dev-123` | Required for `Rollback` |
| `ROLLBACK_TARGET` | `dev`, `prod` | Environment to roll back |

Jenkins adds these parameters to the job after the first build. Use **Build with Parameters** for a rollback.

### Stages

| Stage | Runs when | What it does |
|-------|-----------|--------------|
| Checkout | `Build & Deploy` | `checkout scm` |
| Install & Test | `Build & Deploy` | Runs `pip install` and `pytest` inside a `python:3.13-slim` container and publishes `test-results.xml` as a JUnit report |
| Build & Push Docker Image | `Build & Deploy` | Builds `DOCKER_REPO:<tag>` and pushes it to Docker Hub. The tag is the short commit hash on `main` and `dev-<BUILD_NUMBER>` on other branches. On `main`, it also pushes `latest`. |
| Deploy to DEV (Local Docker) | `Build & Deploy` on `develop` | Replaces the `flask-app-dev` container on the Jenkins agent, on host port 5001 |
| Approval for Production | `Build & Deploy` on `main` | Waits up to 1 hour for a manual approval |
| Deploy to PRODUCTION (Local Docker) | `Build & Deploy` on `main` | Replaces the `flask-app-prod` container on the Jenkins agent, on host port 5000 |
| Execute Rollback | `Rollback` | Pulls `DOCKER_REPO:<ROLLBACK_TAG>` and replaces the dev or prod container |

The deploy and rollback stages send a `success` notification to N8N. If the pipeline fails, Jenkins sends a `failed` notification. After a `Build & Deploy` run, the pipeline removes the built images from the agent. After every run, it cleans the workspace.

### Jenkins Setup

1. Install these plugins: Pipeline, Docker Pipeline, HTTP Request, JUnit, and Workspace Cleanup.
2. Use a Jenkins agent that can run Docker. The pipeline runs `docker` commands and deploys containers on that agent.
3. Add these credentials:

| Credential ID | Type | Use |
|---------------|------|-----|
| `dockerhub-cred` | Username with password | Docker Hub login for build and push |
| `n8n-webhook` | Secret text | N8N webhook URL |

4. Set `DOCKER_REPO` in the `environment` block of the `Jenkinsfile` to `<your-dockerhub-user>/flask-docker-app`.
5. Create a Multibranch Pipeline job that points to this repository.

### Jenkins Environment Variables

These are set in the `environment` block of the `Jenkinsfile`.

| Variable | Description | Value |
|----------|-------------|-------|
| `DOCKER_HUB_CREDENTIALS_ID` | Jenkins credential ID for Docker Hub | `dockerhub-cred` |
| `DOCKER_REPO` | Docker image repository | `<your-dockerhub-user>/flask-docker-app` |
| `DEV_APP_NAME` | Dev container name | `flask-app-dev` |
| `DEV_HOST_PORT` | Dev host port | `5001` |
| `PROD_APP_NAME` | Prod container name | `flask-app-prod` |
| `PROD_HOST_PORT` | Prod host port | `5000` |

## GitHub Actions

The workflow is in `.github/workflows/main.yml` and is named `CI/CD - Flask Docker App`. All jobs run on GitHub-hosted `ubuntu-latest` runners.

### Triggers

- Push to `develop` or `main`
- Pull request to `develop` or `main`
- Manual run (`workflow_dispatch`) with these inputs:
  - `action`: `Build & Deploy` (default) or `Rollback`
  - `rollback_tag`: the image tag to roll back to
  - `rollback_target`: `dev` (default) or `prod`

### Jobs

```mermaid
graph TD
    A[build-and-test] --> B[build-and-push-docker]
    B -->|develop| C[deploy-dev]
    B -->|main| D[approval-prod]
    D --> E[deploy-prod]
    R[rollback: manual run with action Rollback]
    F[notify-failure: runs if a job fails]
```

| Job | Runs when | What it does |
|-----|-----------|--------------|
| `build-and-test` | Not a rollback | Sets up Python 3.13, installs `requirements.txt`, runs `pytest -v --tb=short --junitxml=test-results.xml`, and uploads `test-results.xml` as the `test-results` artifact (kept 30 days). Sets the image tag: the short commit hash on `main`, and `dev-<run number>` otherwise. |
| `build-and-push-docker` | Not a rollback | Logs in to Docker Hub and pushes `DOCKER_REPO:<tag>`. On `main`, it also pushes `latest`. |
| `deploy-dev` | `develop` branch | Prints the deploy details and sends a `success` notification to N8N |
| `approval-prod` | `main` branch | Uses the `production-approval` environment. It waits for approval only if you add required reviewers to that environment in the repository settings. |
| `deploy-prod` | `main` branch, after `approval-prod` | Prints the deploy details and sends a `success` notification to N8N |
| `rollback` | Manual run with `action` set to `Rollback` | Checks that `rollback_tag` is set, prints the rollback details, and sends a `success` notification to N8N |
| `notify-failure` | A listed job fails | Sends a `failed` notification to N8N |

Notes:

- The deploy and rollback jobs do not deploy anything yet. Their `docker` commands are commented out, because a GitHub-hosted runner cannot reach your local Docker. To deploy, use a self-hosted runner or SSH.
- `build-and-push-docker` also runs for pull requests. Pull requests from forks get no secrets, so that job fails at the Docker Hub login.
- A failed webhook call does not fail the job. Each `curl` call ends with `|| echo`.
- Set `DOCKER_REPO` in the workflow `env` block to `<your-dockerhub-user>/flask-docker-app`.

### GitHub Secrets Configuration

The project stores sensitive values in GitHub Secrets:

| Secret Name | Description | Required |
|-------------|-------------|-----------|
| `DOCKERHUB_USERNAME` | Docker Hub username | ✅ |
| `DOCKERHUB_TOKEN` | Docker Hub access token | ✅ |
| `N8N_WEBHOOK_URL` | N8N webhook endpoint URL | ✅ |

### Setting Up GitHub Secrets

```bash
# Navigate to your GitHub repository
# Go to Settings > Secrets and variables > Actions
# Add the following secrets:

1. DOCKERHUB_USERNAME: your-docker-username
2. DOCKERHUB_TOKEN: your-docker-access-token
3. N8N_WEBHOOK_URL: https://your-n8n-instance.com/webhook/github-actions
```

### Manual Workflow Trigger

```bash
# Run a build with the default inputs
gh workflow run "CI/CD - Flask Docker App"

# Roll back dev to an earlier image tag
gh workflow run "CI/CD - Flask Docker App" -f action=Rollback -f rollback_tag=<tag> -f rollback_target=dev

# Check workflow status
gh run list --workflow="CI/CD - Flask Docker App"

# View workflow logs
gh run view --log

# Download the test-results artifact
gh run download
```

## Webhook Payload Format

Both pipelines send the same JSON shape to N8N. `status` is `success` or `failed`.

**Success notification** (deploy or rollback):
```json
{
  "project": "<owner>/flask-docker-app-multibranch",
  "stage": "Deploy to DEV",
  "status": "success",
  "build": "42",
  "image": "<your-dockerhub-user>/flask-docker-app:dev-42",
  "container": "flask-app-dev",
  "url": "http://localhost:5001/",
  "timestamp": "2025-01-01T00:00:00Z"
}
```

**Failure notification:**
```json
{
  "project": "<owner>/flask-docker-app-multibranch",
  "stage": "Pipeline Failed",
  "status": "failed",
  "build": "42",
  "image": "N/A",
  "container": "N/A",
  "url": "N/A",
  "timestamp": "2025-01-01T00:00:00Z"
}
```

Differences between the pipelines:

- `project`: GitHub Actions sends the repository name. Jenkins sends the job name (`JOB_NAME`).
- `stage`: GitHub Actions sends `Deploy to DEV`, `Deploy to PROD`, `Rollback DEV`, or `Rollback PROD`. Jenkins sends `Deploy to DEV (Local Docker)`, `Deploy to PRODUCTION (Local Docker)`, `Rollback DEV`, or `Rollback PROD`. Both send `Pipeline Failed` on failure.
- In a Jenkins failure notification, `image` is `<DOCKER_REPO>:N/A` and `url` is `http://localhost:N/A/`.

## API Endpoints

| Method | Endpoint | Description | Response |
|--------|----------|-------------|-----------|
| `GET` | `/api/hello` | Hello endpoint | `{"message": "Hello from Flask API!"}` |
| `GET` | `/api/goodbye` | Goodbye endpoint | `{"message": "Goodbye from Flask API!"}` |
| `GET` | `/api/users` | Sample user list | A JSON array of 3 users with `id`, `name`, and `email` |

### Example Requests

```bash
# Get hello message
curl -X GET http://localhost:5000/api/hello

# Response
{
  "message": "Hello from Flask API!"
}

# Get the user list
curl http://localhost:5000/api/users

# Response
[
  {"email": "john@example.com", "id": 1, "name": "John Doe"},
  {"email": "jane@example.com", "id": 2, "name": "Jane Smith"},
  {"email": "bob@example.com", "id": 3, "name": "Bob Johnson"}
]
```

## Configuration

### Flask Configuration

The app always listens on port 5000 on all interfaces. It does not read a port from the environment.

```python
# app.py
app.run(host='0.0.0.0', port=5000)
```

`docker-compose.dev.yml` sets `FLASK_APP=app.py`, `FLASK_DEBUG=1`, and `PYTHONDONTWRITEBYTECODE=1`, and starts the app with `flask run`.

### Docker Configuration

```dockerfile
# Dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Test Configuration

```ini
# pytest.ini
[tool:pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
python_classes = Test*
addopts = -v --tb=short --strict-markers
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```

Note: pytest reads `pytest.ini` only from a `[pytest]` section. `[tool:pytest]` is the section name for `setup.cfg`. So pytest likely ignores these options. Both pipelines pass `-v --tb=short` on the command line.

## Contributing

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add some amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Workflow

```bash
# Setup development environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run tests before committing
pytest
```

## License

The repository has no license file.

---

**Technology Stack:**

- **Language**: Python 3.13
- **Framework**: Flask 3.0.3
- **Testing**: pytest 8.2.2 and pytest-flask 1.3.0
- **Containerization**: Docker (`python:3.13-slim` image)
- **CI/CD**: Jenkins Pipeline + GitHub Actions
- **Automation**: N8N Webhooks
