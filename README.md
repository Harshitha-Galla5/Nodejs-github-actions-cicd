# DevOps Health Dashboard CICD Using Github Actions 

A production-oriented Node.js application demonstrating an end-to-end CI/CD pipeline using GitHub Actions, Docker, DockerHub, and AWS EC2.

## Project Overview

This project was built to automate the software delivery lifecycle using CI/CD practices. The application provides health monitoring and runtime metrics through a lightweight dashboard while showcasing automated testing, containerization, image publishing, and deployment.

## Features

* Health Monitoring Dashboard
* Health Check API Endpoint
* Runtime Metrics Endpoint
* Unit Testing with Jest
* Docker Containerization
* GitHub Actions CI/CD Pipeline
* DockerHub Image Publishing
* Automated AWS EC2 Deployment
* Deployment Health Validation

## Technology Stack

| Category           | Technology          |
| ------------------ | ------------------- |
| Backend            | Node.js, Express.js |
| Testing            | Jest, Supertest     |
| Containerization   | Docker              |
| CI/CD              | GitHub Actions      |
| Container Registry | DockerHub           |
| Cloud Platform     | AWS EC2             |
| Version Control    | Git & GitHub        |

---

## Application Endpoints

### Home Dashboard

```http
GET /
```

Displays the DevOps Health Dashboard UI.

### Health Check

```http
GET /health
```

Response:

```json
{
  "status": "UP"
}
```

### Runtime Metrics

```http
GET /metrics
```

Response:

```json
{
  "uptime": 120,
  "memoryUsage": 73400320,
  "timestamp": "2026-05-29T12:00:00.000Z"
}
```

---

## CI/CD Pipeline Architecture


![Architecture Diagram](screenshots/architecture-diagram.png)


---

## GitHub Actions Workflow

The workflow is triggered automatically whenever code is pushed to the `main` branch.

### CI Stage

* Checkout Source Code
* Install Dependencies
* Execute Unit Tests
* Build Docker Image

### CD Stage

* Push Docker Image to DockerHub
* Deploy Latest Image to AWS EC2
* Validate Application Health

---

## Docker Image Optimization

The Docker image was optimized using:

* Alpine Linux Base Image
* Production-Only Dependencies
* Docker Ignore Rules
* Lightweight Container Design

---

## Local Setup

### Clone Repository

```bash
git clone https://github.com/Harshitha-Galla5/Nodejs-github-actions-cicd.git
cd devops-health-dashboard
```

### Install Dependencies

```bash
npm install
```

### Start Application

```bash
npm start
```

### Run Tests

```bash
npm test
```


---

## Docker Commands

Build Image

```bash
docker build -t devops-health-dashboard .
```

Run Container

```bash
docker run -d -p 3000:3000 devops-health-dashboard
```

---

## Project Structure

```text
devops-health-dashboard
│
├── .github/
│   └── workflows/
│       └── main.yml
│
├── src/
│   ├── public/
│   ├── app.js
│   └── server.js
│
├── tests/
│   └── health.test.js
│
├── Dockerfile
├── .dockerignore
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## Screenshots

### Dashboard

![Dashboard](screenshots/dashboard.png)

### GitHub Actions Pipeline

![GitHub Actions](screenshots/github-actions.png)

### DockerHub Repository

![DockerHub](screenshots/dockerhub.png)

### AWS EC2 Deployment

![EC2 Deployment](screenshots/ec2-deployment.png)

---

## Key Learnings

* CI/CD pipeline design using GitHub Actions.
* Docker image creation and optimization.
* Container registry integration with DockerHub.
* Secure secret management in GitHub Actions.
* Automated deployments to AWS EC2.
* Health monitoring and deployment verification.

```
```
