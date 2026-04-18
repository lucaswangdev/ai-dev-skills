# Tech Design Template

Use this structure when generating `tech-design.md`. Fill every section.

---

```markdown
# Technical Design: {Project Name}

> Version: v1.0 | Date: {today} | PRD version: v1.0

## 0. Document Info

- **Input**: prd.md
- **Output use**: Engineering implementation; input to task-executor skill
- **Scope**: {brief summary}

---

## 1. Technology Selection

### 1.1 Summary Table

| Category    | Choice | Version | Rationale |
|-------------|--------|---------|-----------|
| Language    | ...    | ...     | ...       |
| Framework   | ...    | ...     | ...       |
| Database    | ...    | ...     | ...       |
| Cache       | ...    | ...     | ...       |
| Deployment  | ...    | ...     | ...       |

### 1.2 Architecture Decision Records (ADR)

#### ADR-001: {Decision Title}
- **Context**: ...
- **Decision**: Choose {X} over {Y}
- **Rationale**: ...
- **Consequences**: ...

## 2. System Architecture

### 2.1 Component Diagram

```mermaid
graph TB
    ...
```

### 2.2 Core Data Flow

```mermaid
sequenceDiagram
    ...
```

### 2.3 Deployment Architecture

```mermaid
graph LR
    ...
```

## 3. Data Model

### 3.1 Core Entities

#### {Entity Name}
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id    | UUID | PK, NOT NULL | Primary key |
| ...   | ...  | ...         | ...         |

### 3.2 Entity Relationships
{ER description or Mermaid ER diagram}

### 3.3 Indexing Strategy
| Table | Index Fields | Type | Purpose |
|-------|-------------|------|---------|
| ...   | ...         | ...  | ...     |

## 4. API Design

### 4.1 Endpoint Overview
| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET    | /api/v1/... | ... | Required |
| POST   | /api/v1/... | ... | Required |

### 4.2 Core Endpoint Details

#### {Endpoint Name}
- **Method**: POST
- **Path**: `/api/v1/{path}`

**Request**:
```json
{
  "field": "type // description"
}
```

**Response**:
```json
{
  "code": 0,
  "data": {},
  "message": "success"
}
```

### 4.3 Authentication Scheme
{Describe JWT / OAuth / API Key approach}

## 5. Key Implementation Notes

### 5.1 {Feature Name} — Implementation Approach
- **Approach**: ...
- **Core logic**: ...
- **Pseudocode / flow**: ...
- **Caveats**: ...

## 6. Non-Functional Design

### 6.1 Performance
- Caching strategy: ...
- DB optimizations: ...
- Async processing: ...

### 6.2 Security
- Input validation: ...
- Auth enforcement: ...
- Sensitive data handling: ...

### 6.3 Observability
- Logging standard: ...
- Key metrics: ...
- Alerting: ...

## 7. Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| ...  | High/Med/Low | High/Med/Low | ... |

## 8. Work Estimate

| Module | Effort (person-days) | Notes |
|--------|---------------------|-------|
| ...    | ...                 | ...   |
| **Total** | ... | |

## 9. Milestones

| Milestone | Goal | Target Date |
|-----------|------|-------------|
| M1 | Infrastructure ready | ... |
| M2 | Core features done   | ... |
| M3 | Integration testing  | ... |
| M4 | Launch               | ... |
```
