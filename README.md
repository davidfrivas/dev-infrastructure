# Development Infrastructure

Local development infrastructure setup using Docker Compose. Contains configurations for CI/CD tools, databases, and other services commonly used in backend development.

## Services

### Jenkins
CI/CD automation server for building, testing, and deploying applications.

- **Location:** `jenkins/`
- **Web UI:** http://localhost:8080
- **Documentation:** [jenkins/README.md](jenkins/README.md)

## Prerequisites

- Docker Desktop for Mac

## Quick Start

Navigate to the service directory you want to run:
```bash
cd jenkins
docker compose up -d
```

See individual service READMEs for specific setup instructions.

## Repository Structure
```
dev-infrastructure/
├── jenkins/              # Jenkins CI/CD server
│   ├── docker-compose.yml
│   └── README.md
└── README.md
```

## Usage Notes

- Each service runs independently
- Data persists in local directories (ignored by git)
- All services can run simultaneously on different ports

## Learning Resources

This repository supports preparation for backend development roles with focus on:
- CI/CD pipelines (Jenkins)
- Container orchestration (Docker)
- DevOps practices
- Infrastructure as Code

---