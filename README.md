# Node.js API - Full DevOps Setup

This repository contains the complete implementation for Test Cases 3, 4, and 5.

## Test Case 3: Node.js API
- A simple Express server setup in `index.js`.
- Configured to listen on port `8080`.
- Includes a `/health` endpoint that returns `{ "status": "OK" }`.

## Test Case 4: Docker Containerization
- **Dockerfile**: Packages the Node.js API using `node:18-alpine`.
- **docker-compose.yml**: Configures the API to run as a background service on port `8080`.

## Test Case 5: CI/CD Pipeline
- **.github/workflows/deploy.yml**: A GitHub Actions pipeline that triggers on push to the `main` branch.
- The pipeline checks out the code, installs dependencies, builds the Docker image, and simulates a deployment.
