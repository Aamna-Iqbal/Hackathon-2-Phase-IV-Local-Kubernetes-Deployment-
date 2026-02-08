# Phase IV: Local Kubernetes Deployment of Todo Chatbot - Tasks

## Overview

This document outlines the tasks required to deploy the Todo Chatbot application (Next.js frontend + FastAPI backend + PostgreSQL) to a local Minikube cluster using AI-assisted DevOps tools (Gordon, kubectl-ai, kagent).

## Dependencies

- User Story 1 (Containerization) must be completed before User Story 3 (Deployment)
- User Story 2 (Environment Setup) must be completed before all other user stories
- User Story 4 (Database Setup) should be completed before User Story 3 (Deployment)

## Parallel Execution Opportunities

- Dockerfile generation for frontend and backend can happen in parallel (US1-T002, US1-T003)
- Frontend and backend image builds can happen in parallel (US1-T004, US1-T005)
- Frontend and backend deployments can happen in parallel after database is ready (US3-T002, US3-T003)

## Implementation Strategy

1. MVP Scope: Focus on User Story 2 (Environment Setup) and User Story 1 (Containerization) first
2. Incremental Delivery: Complete each user story with its dependencies before moving to the next
3. AI Tool Integration: Leverage Gordon, kubectl-ai, and kagent as specified in the requirements

## Phase 1: Environment Setup

Goal: Verify all prerequisite tools are installed and functional

- [x] T001 Install and verify Minikube installation
- [x] T002 Install and verify Docker Desktop with Kubernetes enabled
- [x] T003 Install and verify kubectl
- [x] T004 Install and verify Helm
- [ ] T005 Install and verify Gordon (Docker AI Agent) - PENDING
- [ ] T006 Install and verify kubectl-ai plugin - PENDING
- [ ] T007 Install and verify kagent CLI tool - PENDING
- [x] T008 Create required directory structure: infra/docker/, infra/helm/todo-chatbot-chart/

## Phase 2: Foundational Tasks

Goal: Prepare foundational elements needed for all user stories

- [x] T009 Create initial Chart.yaml for the Helm chart
- [x] T010 Create initial values.yaml for the Helm chart
- [x] T011 Create templates directory structure: infra/helm/todo-chatbot-chart/templates/
- [ ] T012 Verify Minikube cluster is running and accessible

## Phase 3: [US1] Containerize Applications with Gordon

Goal: Create optimized Docker images for frontend and backend applications

Independent Test Criteria: Docker images for frontend and backend are built and available in local registry

- [ ] T001 [US1] Verify Docker Desktop is running
- [ ] T002 [P] [US1] Use Gordon to generate Dockerfile for Next.js frontend application in infra/docker/Dockerfile.frontend
- [ ] T003 [P] [US1] Use Gordon to generate Dockerfile for FastAPI backend application in infra/docker/Dockerfile.backend
- [ ] T004 [P] [US1] Build frontend Docker image: todo-chatbot-frontend:latest
- [ ] T005 [P] [US1] Build backend Docker image: todo-chatbot-backend:latest
- [ ] T006 [US1] Verify frontend image is available in local Docker registry
- [ ] T007 [US1] Verify backend image is available in local Docker registry
- [ ] T008 [US1] Optimize Docker images using Gordon for security best practices

## Phase 4: [US2] Start Minikube Cluster

Goal: Start a local Kubernetes cluster with one or two commands and have all prerequisites installed

Independent Test Criteria: Minikube cluster starts successfully and reports healthy status

- [ ] T001 [US2] Start Minikube cluster with Docker driver: minikube start --driver=docker
- [ ] T002 [US2] Verify cluster is running: kubectl cluster-info
- [ ] T003 [US2] Verify nodes are ready: kubectl get nodes
- [ ] T004 [US2] Enable required Minikube addons (if needed)

Note: Docker Desktop must be running before starting Minikube. Currently receiving error: "Docker Desktop is unable to start". Please ensure Docker Desktop is installed and running before proceeding.

## Phase 5: [US3] Generate Kubernetes Manifests with kubectl-ai

Goal: Generate and apply Kubernetes manifests or Helm charts via natural language prompts instead of hand-writing YAML

Independent Test Criteria: Helm chart exists with proper structure and includes deployments for all components

- [ ] T001 [US3] Use kubectl-ai to generate frontend deployment manifest in infra/helm/todo-chatbot-chart/templates/frontend-deployment.yaml
- [ ] T002 [P] [US3] Use kubectl-ai to generate frontend service manifest in infra/helm/todo-chatbot-chart/templates/frontend-service.yaml
- [ ] T003 [P] [US3] Use kubectl-ai to generate backend deployment manifest in infra/helm/todo-chatbot-chart/templates/backend-deployment.yaml
- [ ] T004 [US3] Use kubectl-ai to generate backend service manifest in infra/helm/todo-chatbot-chart/templates/backend-service.yaml
- [ ] T005 [US3] Update Helm chart to include frontend and backend deployments and services

## Phase 6: [US4] Deploy PostgreSQL Database

Goal: Deploy PostgreSQL dependency either as part of the Helm chart or as a separate release

Independent Test Criteria: PostgreSQL is running and accessible to the application

- [ ] T001 [US4] Use kubectl-ai to generate PostgreSQL StatefulSet manifest in infra/helm/todo-chatbot-chart/templates/postgres-statefulset.yaml
- [ ] T002 [US4] Use kubectl-ai to generate PostgreSQL service manifest in infra/helm/todo-chatbot-chart/templates/postgres-service.yaml
- [ ] T003 [US4] Update Helm chart to include PostgreSQL components
- [ ] T004 [US4] Create database initialization scripts if needed
- [ ] T005 [US4] Verify PostgreSQL is running and accessible

## Phase 7: [US5] Deploy Full Application Stack

Goal: Deploy the full application stack (frontend + backend + database) using a Helm chart and see it running

Independent Test Criteria: All pods reach Running/Ready state within reasonable time

- [ ] T001 [US5] Install the Helm chart: helm install todo-chatbot ./infra/helm/todo-chatbot-chart
- [ ] T002 [US5] Verify all pods are running: kubectl get pods
- [ ] T003 [US5] Verify all services are available: kubectl get svc
- [ ] T004 [US5] Check pod readiness: kubectl get pods --field-selector=status.phase=Running
- [ ] T005 [US5] Verify database migrations run successfully if needed

## Phase 8: [US6] Make Application Accessible and Test Functionality

Goal: Make the chat interface accessible in browser and verify full functionality

Independent Test Criteria: Chat interface is reachable in browser and full task creation/listing loop works

- [ ] T001 [US6] Use kubectl-ai to expose frontend service externally
- [ ] T002 [US6] Get the service URL: minikube service todo-chatbot-frontend --url
- [ ] T003 [US6] Access the chat interface in browser
- [ ] T004 [US6] Test creating a task via chat: "add task buy milk tomorrow"
- [ ] T005 [US6] Test listing tasks via chat: "list tasks"
- [ ] T006 [US6] Verify task persistence by checking database directly if needed

## Phase 9: [US7] Analyze and Optimize with kagent

Goal: Use kagent to analyze cluster health, find issues, or suggest optimizations after deployment

Independent Test Criteria: kagent has been used to analyze the deployment and provide insights

- [ ] T001 [US7] Use kagent to analyze the current state of the todo-chatbot namespace
- [ ] T002 [US7] Apply any optimization recommendations from kagent
- [ ] T003 [US7] Verify all optimizations are working correctly
- [ ] T004 [US7] Document any security or performance improvements made

## Phase 10: Polish & Cross-Cutting Concerns

Goal: Final touches and documentation

- [ ] T001 Update README with deployment instructions
- [ ] T002 Create troubleshooting guide for common failure modes
- [ ] T003 Document the AI tools used and prompts for future reference
- [ ] T004 Verify all acceptance criteria are met
- [ ] T005 Clean up any temporary files or unused resources