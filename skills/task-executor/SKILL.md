---
name: task-executor
description: Reads tech-design.md and generates an executable task plan (execution-plan.md) with concrete commands, code snippets, verification checkpoints, and rollback steps for every task. Use whenever someone has a technical design and wants to start implementation, says "generate an execution plan", "give me the task list", "how do I implement this", "break this into steps", or when an engineer or AI agent is ready to begin coding or deployment. Input is tech-design.md or any concrete technical goal; output is execution-plan.md that a human or AI agent can follow step by step. Trigger even without a full tech design if the user has a clear technical target.
---

# Task Executor Skill

Transform `tech-design.md` into `execution-plan.md` — a task list where every item has exact commands, a done criterion, and a rollback step.

## Guiding Principles

- **Atomic**: Each task does one thing and can be verified independently
- **Observable**: Every task has an explicit "Done Criterion" — a command whose output proves completion
- **Recoverable**: High-risk tasks include a rollback command
- **AI-executable**: Commands and code are specific enough for an AI agent to run directly
- **Human-intercept ready**: Any task can be paused and handed to a human without losing context

---

## Input Handling

**First, look for tech-design.md:**
1. Check the current directory or user-specified path
2. If found, read the full file for task decomposition
3. If not found, extract technical goals from the conversation — suggest: "Consider running tech-design skill first"

**Extract from tech-design:**
- Infrastructure setup work
- Database / schema changes
- Business logic modules (decompose by feature)
- Third-party integrations
- Test requirements
- Deployment and monitoring setup

---

## Task Granularity Rules

Read `references/granularity-guide.md` for detailed guidance. Quick reference:

| Work type | Granularity |
|-----------|-------------|
| Environment setup | 1 command sequence = 1 task |
| Database changes | 1 table or migration = 1 task |
| API development | 1 endpoint = 1 task |
| Frontend | 1 component or page = 1 task |
| Testing | 1 module = 1 task |
| Deployment | 1 environment = 1 task |

---

## Output

Read `references/task-template.md` for the full document structure and populate it.

Key rules:
- Task IDs follow `TASK-NNN` format, grouped by phase (001-009 Phase 1, 010-019 Phase 2, etc.)
- Every task must have a **Done Criterion** — a runnable command with expected output
- High-risk tasks (DB changes, production deploy) must have a rollback step and a warning flag
- Parallelizable tasks must be explicitly labeled "Can run in parallel with TASK-NNN"
- The dependency graph (Mermaid) is mandatory
- Human intervention points must be called out in a dedicated section

## Steps

1. Read `tech-design.md` (or extract technical goals from conversation)
2. Classify all work into phases and apply granularity rules
3. Write each task using the task template from `references/task-template.md`
4. Generate the dependency Mermaid diagram
5. Save as `execution-plan.md` in the same directory as `tech-design.md` (default)
6. Tell the user: tasks can be executed sequentially by a human or handed to an AI agent

## Quality Check

Before saving, verify:
- [ ] Every task has a Done Criterion with a runnable command?
- [ ] High-risk tasks flagged with a warning and rollback step?
- [ ] Dependency Mermaid diagram covers all tasks?
- [ ] Human intervention points section is present?
- [ ] No placeholder commands left unfilled (no "your-token-here" without instruction)?
