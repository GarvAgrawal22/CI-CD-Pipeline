# CI-CD-Pipeline

Automated CI/CD pipeline for a containerized Python Flask application using Jenkins, Docker, and Amazon ECR.

## Project Structure

```text
.
├── .dockerignore      # Files and directories excluded from the Docker build context
├── Dockerfile         # Container image definition using python:3.11-slim
├── Jenkinsfile        # Declarative Jenkins pipeline for building and pushing to Amazon ECR
├── app.py             # Flask application exposing / and /health endpoints
└── requirements.txt   # Python dependencies (Flask==3.1.0)
```

## Application Overview

The Flask application (`app.py`) uses `Flask==3.1.0` and listens on `0.0.0.0:5000`.

### Endpoints

| Method | Path | Description | Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Root endpoint | `{"message": "Cloud Computing and DevOps Assignment 5", "status": "success"}` |
| `GET` | `/health` | Health check endpoint | `{"status": "healthy"}` (HTTP `200`) |

## Docker Configuration

- **Base Image:** `python:3.11-slim`
- **Working Directory:** `/app`
- **Dependencies:** Installed from `requirements.txt` with `pip install --no-cache-dir -r requirements.txt`
- **Exposed Port:** `5000`
- **Startup Command:** `python app.py`
- **Build Context Exclusions (`.dockerignore`):** `.git`, `__pycache__`, `*.pyc`, `.env`, `venv`

### Running Locally with Docker

```bash
docker build -t student-service:latest .
docker run -p 5000:5000 student-service:latest
```

Once running, the service is accessible at `http://localhost:5000/` and `http://localhost:5000/health`.

### Running Locally without Docker

```bash
pip install -r requirements.txt
python app.py
```

## Jenkins CI/CD Pipeline

The declarative pipeline in `Jenkinsfile` runs on `agent any` and automates building and pushing the Docker image to Amazon ECR.

### Environment Variables

| Variable | Value |
| :--- | :--- |
| `AWS_REGION` | `ap-south-1` |
| `AWS_ACCOUNT_ID` | `320107919379` |
| `ECR_REPOSITORY` | `student-service` |
| `IMAGE_TAG` | `latest` |
| `ECR_REGISTRY` | `320107919379.dkr.ecr.ap-south-1.amazonaws.com` |

### Pipeline Stages

1. **Checkout:** Checks out the repository source code (`checkout scm`).
2. **Build Docker Image:** Builds the local image `student-service:latest` using `docker build -t $ECR_REPOSITORY:$IMAGE_TAG .`.
3. **Login to Amazon ECR:** Authenticates Docker to Amazon ECR in `ap-south-1` using `aws ecr get-login-password`.
4. **Tag and Push Image:** Tags the image as `320107919379.dkr.ecr.ap-south-1.amazonaws.com/student-service:latest` and pushes it to ECR.

### Post-Build Actions

- **Success:** Logs `Pipeline completed successfully!`
- **Failure:** Logs `Pipeline failed. Check the stage logs.`
