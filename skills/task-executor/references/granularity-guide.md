# Task Granularity Guide

Rules for deciding how fine-grained to make each task.

---

## Core Rule

A task is correctly sized when:
1. It can be completed in 0.5–4 hours
2. Its done state can be verified with a single command
3. If it fails, you can roll it back without affecting other tasks

---

## Granularity by Work Type

### Infrastructure / Environment Setup
- **Right size**: One logical environment operation = one task
- Good: "Initialize Node.js project and install dependencies"
- Good: "Create docker-compose.yml with postgres and redis services"
- Too big: "Set up the entire backend environment"
- Too small: "Create a directory"

### Database / Schema
- **Right size**: One table or one migration file = one task
- Good: "Create users table"
- Good: "Add index on tasks(agent_id, status)"
- Too big: "Create all database tables"
- Too small: "Add one column" (combine with related columns in same migration)

### API Endpoints
- **Right size**: One endpoint = one task
- Good: "Implement POST /api/v1/agents/register"
- Good: "Implement PATCH /api/v1/tasks/{id}/status"
- Too big: "Implement all task endpoints"
- Too small: "Write the route handler" (include handler + service + tests as one task)

### Frontend Components
- **Right size**: One component or one page = one task
- Good: "Build AgentCard component with status badge and progress bar"
- Good: "Build Dashboard page with agent list"
- Too big: "Build the entire frontend"

### Testing
- **Right size**: One module or one feature flow = one task
- Good: "Write integration tests for agent registration flow"
- Good: "Write unit tests for TaskService"
- Too big: "Write all tests"

### Deployment
- **Right size**: One environment = one task
- Good: "Deploy to staging"
- Good: "Configure Nginx with WebSocket proxy headers"
- Too big: "Deploy everything"

---

## Parallelism Rules

Mark a task as parallelizable when:
- It has no shared file edits with the parallel task
- It has no shared database migrations with the parallel task
- Its output is not consumed by the parallel task

Common parallel pairs:
- Frontend scaffold + Backend scaffold (after project init)
- Python SDK + Node.js SDK (after API is stable)
- Unit tests for module A + Unit tests for module B

---

## Risk Classification

Mark a task as HIGH RISK (add warning + rollback) when:
- It runs a database migration (schema changes are hard to reverse)
- It deploys to production or staging
- It deletes or modifies existing data
- It changes authentication or security configuration
- It modifies infrastructure (DNS, load balancer, firewall rules)
