# Quiz_Conf

CI/CD configuration, Dockerfiles, and Kubernetes manifests for the **QuizGenerator** project.

## Repository Structure

```
Quiz_Conf/
├── docker/
│   ├── backend/
│   │   └── Dockerfile
│   └── frontend/
│       ├── Dockerfile
│       └── nginx.conf
├── docker-compose.yml
├── k8s/
│   ├── namespace.yml
│   ├── backend/
│   │   ├── deployment.yml
│   │   ├── service.yml
│   │   └── configmap.yml
│   ├── frontend/
│   │   ├── deployment.yml
│   │   └── service.yml
│   └── ingress.yml
└── ci/
    ├── variables.yml
    ├── common-jobs.yml
    ├── dev-flow.yml
    ├── scan-ci.yml
    └── stages-ci.yml
```

## Usage

### In QuizGenerator `.gitlab-ci.yml`

```yaml
include:
  - project: '<group>/Quiz_Conf'
    ref: main
    file: '/ci/stages-ci.yml'
```

### Local Docker Development

```bash
# From the Quiz_Conf directory (QuizGenerator should be a sibling directory)
docker-compose up --build
```

## CI/CD Pipeline Stages

| Stage | Description |
|-------|-------------|
| `lint` | Code linting (flake8, eslint) |
| `test` | Unit tests (pytest, jest) |
| `scan` | Security scanning (SAST, dependency, container, secrets) |
| `build` | Docker image build & push |
| `deploy-staging` | Deploy to staging K8s cluster |
| `deploy-production` | Deploy to production K8s cluster (manual trigger) |
