---
name: tech-design
description: Reads prd.md and produces a complete technical design document (tech-design.md). Use whenever someone has a PRD and wants a technical implementation plan, says "generate a technical design", "do the architecture", "tech spec", "technology selection", or is moving from requirements to engineering. Input is prd.md or equivalent requirements text; output is tech-design.md suitable for engineers to implement or for the task-executor skill to consume. Trigger even without a full PRD as long as there is a concrete technical goal.
---

# Tech Design Skill

Transform `prd.md` into an actionable `tech-design.md` covering architecture, technology selection, data model, API design, and deployment.

## Guiding Principles

- **Requirements-driven**: Every technical decision must trace back to a functional or non-functional requirement in the PRD
- **Transparent decisions**: Technology choices must explain "why this, why not that"
- **Actionable depth**: Detailed enough for an engineer to start coding
- **Stable interface**: Output structure is a contract with the task-executor skill

---

## Input Handling

**First, look for prd.md:**
1. Check the current directory or path the user specified
2. If found, read the full file as design input
3. If not found, extract requirements from the conversation — but note: "Tip: run prd-generator skill first for a complete PRD"

**Extract from PRD:**
- Core feature list (P0 first)
- Non-functional requirements (performance, security, scale)
- Technical constraints (mandated stack, integrations)
- Data entities (inferred from feature descriptions)

---

## Design Steps

**Step 1 — Technology selection**: For each dimension (language, framework, database, cache, queue, deployment, observability), apply the "requirements → candidates → decision rationale" pattern. See `references/tech-selection-guide.md` for common patterns.

**Step 2 — System architecture**: Draw overall component diagram, core data-flow diagram, and deployment diagram using Mermaid.

**Step 3 — Data model**: Define core entities, fields, relationships, and indexing strategy.

**Step 4 — API design**: List all endpoints; provide full request/response shapes for critical ones; specify auth scheme.

**Step 5 — Key implementation notes**: For complex P0 features, document the implementation approach, algorithm choice, and concurrency/caching strategy.

---

## Output

Read `references/tech-design-template.md` for the full document structure and populate it.

Key rules:
- Every technology choice needs a rationale sentence
- Architecture diagrams are mandatory (Mermaid)
- Each core API endpoint needs a JSON request/response example
- Work estimate table must be filled; mark unknowns as TBD
- ADR (Architecture Decision Record) entries are required for any non-obvious choice

## Steps

1. Read `prd.md` (or extract requirements from conversation)
2. Analyze non-functional requirements to anchor technology selection
3. Generate each section following the design steps above
4. Save as `tech-design.md` in the same directory as `prd.md` (default)
5. Tell the user: this file is the input for the **task-executor skill** to generate an execution plan

## Quality Check

Before saving, verify:
- [ ] Every technology choice has a rationale?
- [ ] Architecture diagram rendered with Mermaid?
- [ ] Data model covers all entities needed by P0 features?
- [ ] Core API endpoints have full request/response examples?
- [ ] Work estimate has numbers (not all TBD)?
