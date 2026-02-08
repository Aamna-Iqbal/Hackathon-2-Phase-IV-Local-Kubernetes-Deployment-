# Phase IV: Local Kubernetes Deployment of Todo Chatbot

## Overview

This specification outlines the requirements for deploying the Todo Chatbot application locally on a Kubernetes cluster using Minikube. The deployment will leverage AI-assisted DevOps tools to minimize manual configuration and demonstrate cloud-native principles in a local environment.

The Todo Chatbot application consists of:
- A Next.js frontend with a chat interface
- A FastAPI Python backend implementing the agent orchestrator and sub-agents
- Persistent storage using PostgreSQL (either Neon or local instance for development)

The objective is to containerize the application, deploy it to a local Kubernetes cluster, and ensure it functions properly with minimal manual intervention using AI tools.

## User Stories

### Developer Stories
1. **As a developer**, I can containerize both frontend and backend easily using AI assistance (Gordon preferred) so that I don't write Dockerfiles from scratch.

2. **As a developer**, I can start a local Kubernetes cluster (Minikube) with one or two commands and have all prerequisites installed.

3. **As a developer**, I can generate and apply Kubernetes manifests or Helm charts mostly via natural language prompts to kubectl-ai and/or kagent instead of hand-writing YAML.

4. **As a developer**, I can deploy the full application stack (frontend + backend + database) using a Helm chart and see it running with `kubectl get pods` showing Ready status.

5. **As a developer**, I can use kagent at least once to analyze cluster health, find issues, or suggest optimizations after deployment.

### End-User/Judge Stories
6. **As an end-user/judge**, I can open a browser, interact with the chat interface, create a task via natural language, and see it persisted (proving the full loop works in Kubernetes).

## Acceptance Criteria

### Prerequisites Setup
- [ ] Minikube cluster starts successfully and reports healthy status (`kubectl get nodes` shows Ready)
- [ ] Docker Desktop is running and configured as the container runtime
- [ ] kubectl is installed and can connect to the Minikube cluster
- [ ] Helm is installed and available in PATH

### Containerization
- [ ] Gordon (Docker AI Agent) successfully generates Dockerfile for frontend
- [ ] Gordon (Docker AI Agent) successfully generates Dockerfile for backend
- [ ] Both frontend and backend images build successfully and are available in local Docker registry
- [ ] Images follow security best practices (non-root user, minimal base images)

### Helm Chart Creation
- [ ] Helm chart exists with proper structure: `Chart.yaml`, `values.yaml`, `templates/`
- [ ] Chart includes deployments for frontend and backend services
- [ ] Chart includes services to expose frontend and backend within the cluster
- [ ] Chart includes PostgreSQL deployment (either as part of the chart or as a dependency)
- [ ] Values can be customized for different environments

### Deployment
- [ ] kubectl-ai is used meaningfully at least 3 times during the process (manifest generation, scaling, debugging)
- [ ] Gordon is used at least once (for Dockerfile creation, optimization, or explanation)
- [ ] kagent is used at least once (for analysis, troubleshooting, or optimization)
- [ ] All pods reach Running/Ready state within reasonable time (5 minutes)
- [ ] Database migrations/init scripts run successfully if needed
- [ ] Services are accessible within the cluster

### Application Functionality
- [ ] Chat interface is reachable in browser (e.g., http://localhost:<port> or via minikube service)
- [ ] User can send a message like "add task buy milk tomorrow" → task is created
- [ ] User can list tasks and see previously created tasks
- [ ] Full application loop works: frontend ↔ backend ↔ database in Kubernetes

### Quality Assurance
- [ ] No critical security issues (no root containers unless justified, basic resource limits exist)
- [ ] Basic observability: pod logs and events are accessible
- [ ] Resource requests and limits are set appropriately for local development
- [ ] Common failure modes are documented with solutions

## Non-Functional Requirements

### Reproducibility
- Someone else should be able to run `minikube start` + `helm install` from the repo and get a working app

### AI Tool Usage
- Maximize use of AI tools (Gordon, kubectl-ai, kagent) to minimize manual YAML editing
- At least 3 meaningful uses of kubectl-ai
- At least 1 use of Gordon for containerization
- At least 1 use of kagent for analysis/troubleshooting

### Observability
- Basic pod logs and events should be easy to check
- Health checks should be implemented where appropriate

### Resource Efficiency
- Configuration should be suitable for laptop deployment
- Use Minikube defaults or small resource requests/limits
- Efficient Docker images to minimize disk usage

### Error Handling
- Include documentation on common failure modes
- Address potential issues like image pull errors, port conflicts, PostgreSQL initialization failures

## Constraints & Assumptions

### Technical Constraints
- Local only – Minikube (single-node cluster)
- Docker Desktop must be used as the container runtime
- No cloud providers (AWS/GCP/Azure)
- No external load balancers
- Application must be accessible in browser via port forwarding or Minikube service

### Database Options
- PostgreSQL can run as:
  - A StatefulSet inside the Helm chart (simpler for demo)
  - Or as a separate Bitnami PostgreSQL Helm release

### Infrastructure Tools
- Use Gordon (Docker AI Agent) for containerization
- Use kubectl-ai for Kubernetes manifest generation
- Use kagent for cluster analysis and optimization
- Use Helm for packaging and deployment

## Out of Scope

- Production-grade ingress/TLS
- Horizontal Pod Autoscaling (HPA)
- External secrets management
- CI/CD pipeline implementation
- Multi-node cluster setup
- Cloud deployment
- Advanced monitoring solutions (Prometheus/Grafana)
- Service mesh implementation

## Recommended Folder Structure

```
hackathon-todo/
├── frontend/
├── backend/
├── specs/
│   ├── infrastructure/
│   │   ├── kubernetes-deployment.spec.md (this file)
│   │   ├── docker.md
│   │   ├── minikube.md
│   │   ├── helm-chart.md
│   │   └── ai-devops-tools.md
│   └── ...
├── infra/
│   ├── docker/
│   │   ├── Dockerfile.frontend
│   │   └── Dockerfile.backend
│   ├── helm/
│   │   └── todo-chatbot-chart/
│   │       ├── Chart.yaml
│   │       ├── values.yaml
│   │       └── templates/
│   │           ├── frontend-deployment.yaml
│   │           ├── frontend-service.yaml
│   │           ├── backend-deployment.yaml
│   │           ├── backend-service.yaml
│   │           ├── postgres-statefulset.yaml (if included)
│   │           └── postgres-service.yaml (if included)
│   └── minikube/
│       └── config.yaml
└── ...
```

## Success Metrics

- [ ] Minikube cluster operational
- [ ] All application components deployed and running
- [ ] Application functionality verified through UI interaction
- [ ] AI tools utilized as specified
- [ ] Documentation provided for setup and troubleshooting
- [ ] Reproducible deployment process