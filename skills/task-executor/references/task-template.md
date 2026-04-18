# Task Template Reference

Use this structure for `execution-plan.md`. Every task follows the same format.

---

## Document Header

```markdown
# Execution Plan: {Project Name}

> Version: v1.0 | Date: {today} | Source: tech-design.md v1.0

## Overview

- **Total tasks**: {N}
- **Estimated effort**: {X} person-days
- **Execution order**: Sequential unless marked "Can run in parallel"
- **Prerequisites**:
  - [ ] prd.md confirmed
  - [ ] tech-design.md reviewed
  - [ ] Dev environment ready

---

## Phase Summary

| Phase | Tasks | Description |
|-------|-------|-------------|
| Phase 1: Environment | N | Docker, DB, project scaffold |
| Phase 2: Data layer  | N | Schema, migrations, indexes  |
| Phase 3: Backend     | N | API, business logic          |
| Phase 4: Frontend    | N | UI components                |
| Phase 5: Testing     | N | Integration and E2E tests    |
| Phase 6: Deploy      | N | CI/CD, monitoring, launch    |
```

---

## Single Task Format

```markdown
### TASK-{NNN}: {Task Title}

**Status**: pending
**Priority**: P0 / P1 / P2
**Estimated time**: {Xh}
**Can run in parallel with**: TASK-NNN (or "No")

**Prerequisites**:
- TASK-NNN complete (or "None — first task")

**Steps**:

```bash
# Step 1: {description}
{exact command}

# Step 2: {description}
{exact command}
```

**Done Criterion**:
```bash
{verification command}
# Expected output: {what success looks like}
```

**Rollback** (include for DB changes, deploys, and other destructive operations):
```bash
{rollback command}
```

**Notes**:
- {any important warning or context}
```

---

## Document Footer

```markdown
---

## Dependency Graph

```mermaid
graph LR
    T001 --> T002
    T001 --> T003
    T002 --> T010
    ...
```

---

## Status Tracker

| Task ID | Title | Status | Completed | Notes |
|---------|-------|--------|-----------|-------|
| TASK-001 | ... | pending | - | - |
...

Status key: pending | in-progress | done | failed | blocked

---

## Human Intervention Points

List tasks that require human review before continuing:

- **TASK-NNN** ({reason}): {what to check}

---

## Troubleshooting

### TASK-NNN fails — {common error}
1. Check: ...
2. Fix: ...
3. Re-run: ...
```
