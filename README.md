
# FlagIt

An interactive flag guessing game built with FastAPI, Redis, and an automated CI/CD pipeline.

## Overview

FlagIt is a web application where players identify countries based on their flags, receive immediate feedback, and track their consecutive correct answers.

Developed as part of the S107 — DevOps course at the National Institute of Telecommunications (Inatel), the project demonstrates continuous integration, continuous delivery, containerization, automated testing, and feature management.

## Features

- Random country flags retrieved from the REST Countries API.
- Interactive country guessing game.
- Immediate feedback on player answers.
- Persistent streak tracking using Redis.
- Responsive web interface.
- RESTful backend API.
- Redis-based caching.
- Dynamic feature flags.
- Automated CI/CD pipeline.

## Tech Stack

| Component | Technology |
| --- | --- |
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Cache and persistence | Redis |
| Reverse proxy | Nginx |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins |
| Testing | pytest |
| Packaging | setuptools |
| External API | REST Countries |

## Architecture

The application is organized into four containerized services:

```mermaid
flowchart TD
    U[User] --> N[Nginx]
    N --> A[FastAPI]
    A <--> R[(Redis)]
    A --> API[REST Countries API]
    J[Jenkins] -. CI/CD .-> A
```

| Service | Responsibility |
| --- | --- |
| Web | Application backend and frontend |
| Redis | Caching, streak tracking, and feature flags |
| Nginx | Reverse proxy |
| Jenkins | Automated integration and delivery pipeline |

Docker volumes provide persistent storage for Redis and Jenkins.

## Getting Started

### Prerequisites

- Git
- Docker
- Docker Compose

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/flagit.git
cd flagit
```

Build and start the containers:

```bash
docker-compose up -d --build
```

### Available Services

| Service | Address |
| --- | --- |
| Web application | http://localhost:8000 |
| Nginx | http://localhost:80 |
| Jenkins | http://localhost:8081 |
| Redis | localhost:6379 |

Stop the containers:

```bash
docker-compose down
```

## CI/CD Pipeline

The Jenkins pipeline automates dependency installation, testing, packaging, artifact storage, and email notifications.

```mermaid
flowchart TD
    A[Checkout] --> B[Python Setup]
    B --> C[Install Dependencies]
    C --> D[Automated Tests]
    D --> E[Build Package]
    E --> F[Store Artifacts]
    F --> G[Email Notification]
```

The pipeline includes:

- Unit and integration tests.
- A minimum test coverage requirement of 90%.
- Automated Python package generation.
- Test and coverage report storage.
- Email notifications through Jenkins credentials.
- Pipeline configuration through a Jenkinsfile.

### Jenkins Credentials

Configure the following credentials in Jenkins:

| Credential | Type | Purpose |
| --- | --- | --- |
| `EMAIL_DESTINO` | Secret text | Notification recipient |
| `mailtrap-smtp` | Username and password | SMTP authentication |

Notification recipients and authentication credentials should not be hardcoded.

## Feature Flags

FlagIt implements a Redis-based feature flag system that allows application features to be enabled or disabled at runtime without redeployment.

The system supports gradual feature releases, operational flexibility, and rapid rollback.

If Redis becomes unavailable, the application uses predefined fallback values.

### Available Flags

| Flag | Description | Default |
| --- | --- | --- |
| `enable_streak_system` | Streak tracking | Enabled |
| `enable_redis_cache` | Redis caching | Enabled |
| `enable_difficulty_mode` | Future difficulty mode | Disabled |
| `enable_hints` | Future hint system | Disabled |

### API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/flags` | List all feature flags |
| GET | `/api/flags/{flag_name}` | Retrieve a specific flag |
| POST | `/api/flags/{flag_name}` | Update a flag |

### Usage Example

Disable the streak tracking system:

```bash
curl -X POST http://localhost:8000/api/flags/enable_streak_system \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

Enable it again:

```bash
curl -X POST http://localhost:8000/api/flags/enable_streak_system \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

### Security Considerations

The feature flag management endpoints should be protected with authentication and authorization before production deployment.

The current implementation is intended for educational and development environments.

## Testing

The project includes unit and integration tests using pytest and FastAPI TestClient.

External API calls and Redis operations are mocked to support deterministic testing.

### Local Setup

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Or on Linux and macOS:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Run Tests

```bash
pytest
```

Run tests with coverage enforcement:

```bash
pytest tests/ --cov=app --cov-report=html --cov-report=term-missing --cov-fail-under=90
```

Run feature flag tests:

```bash
pytest tests/test_feature_flags.py -v
pytest tests/test_feature_flags_integration.py -v
```

The HTML coverage report is generated in `reports/coverage_html/`.

## Build

Generate the Python distribution packages:

```bash
pip install build
python -m build
```

The generated wheel and source distribution are stored in `dist/`.

## Docker Hub

The project image is available on Docker Hub:

[felipesouzasi/projeto-devops](https://hub.docker.com/r/felipesouzasi/projeto-devops)

Pull the published image:

```bash
docker pull felipesouzasi/projeto-devops:1.0
```

## Project Structure

```text
flagit/
├── app/                  # Application source code
├── tests/                # Unit and integration tests
├── scripts/              # Notification scripts
├── Dockerfile            # Application container
├── jenkins.Dockerfile    # Jenkins container
├── docker-compose.yml    # Container orchestration
├── Jenkinsfile           # CI/CD pipeline
└── requirements.txt      # Python dependencies
```

## Academic Context

- Institution: National Institute of Telecommunications (Inatel)
- Course: S107 — DevOps
- Focus: CI/CD, containerization, automated testing, and feature management

## Contributors

- Bianca Ribeiro de Souza
- Felipe Santos de Souza
- Lavínia Vitória Ribeiro Amaral
- Thomas Victor Dias Carvalho

## License

This project is licensed under the [MIT License](LICENSE).
