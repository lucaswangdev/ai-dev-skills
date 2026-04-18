# AI Product Development Skills

A set of three Claude skills that take you from idea to executable implementation plan — each skill is independently usable or can be chained together as a pipeline.

```
Idea → [prd-generator] → prd.md → [tech-design] → tech-design.md → [task-executor] → execution-plan.md
```

---

## Skills

| Skill | Input | Output | Purpose |
|-------|-------|--------|---------|
| `prd-generator` | Conversation | `prd.md` | Turn a vague idea into a structured Product Requirements Document |
| `tech-design` | `prd.md` | `tech-design.md` | Turn requirements into architecture, data model, and API design |
| `task-executor` | `tech-design.md` | `execution-plan.md` | Turn a technical design into atomic, executable tasks with verification steps |

The three skills are **fully independent** — you can use any one of them on its own, or chain them. The connection between skills is just a Markdown file, which you can also write by hand.

---

## Installation (Claude Code)

### Option A — Install from this repo

Clone or download this repo, then install each skill with the `claude` CLI:

```bash
git clone https://github.com/lucaswangdev/ai-dev-skills.git
cd ai-dev-skills

claude skills add skills/prd-generator
claude skills add skills/tech-design
claude skills add skills/task-executor
```

Verify installation:

```bash
claude skills list
```

You should see `prd-generator`, `tech-design`, and `task-executor` in the list.

### Option B — Install from .skill files

If you have the packaged `.skill` files:

```bash
claude skills add prd-generator.skill
claude skills add tech-design.skill
claude skills add task-executor.skill
```

---

## Usage

### Full pipeline (recommended)

**Step 1 — Generate a PRD**

```bash
claude
```

Then in the session:

> "Help me write a PRD for an AI agent task tracking platform"

Claude will interview you across 2–3 rounds, then generate `prd.md` in your current directory.

---

**Step 2 — Generate a Technical Design**

With `prd.md` in your current directory:

> "Generate a technical design based on prd.md"

Claude reads `prd.md` and produces `tech-design.md` covering architecture diagrams, data model, API design, technology selection with ADRs, and work estimates.

---

**Step 3 — Generate an Execution Plan**

With `tech-design.md` in your current directory:

> "Generate an execution plan from tech-design.md"

Claude reads `tech-design.md` and produces `execution-plan.md` — a task list where every item has exact shell commands, a done criterion, and a rollback step.

---

### Use any skill standalone

Each skill works without the others:

```bash
# Just need a PRD? Start here
> "Write a PRD for a user authentication system"

# Already have a PRD or requirements doc? Skip to tech design
> "Generate a tech design for this PRD: [paste requirements]"

# Already have a technical design? Jump straight to tasks
> "Break this tech design into an executable task list: [paste design]"
```

---

## Output Files

### `prd.md`
Structured product requirements document with: problem statement, success metrics, user profiles, feature list (P0/P1/P2) with acceptance criteria, non-functional requirements, scope boundaries, and risk table.

### `tech-design.md`
Technical design document with: technology selection table, Architecture Decision Records (ADRs), system architecture diagrams (Mermaid), data model and indexing strategy, API endpoint list with request/response examples, key implementation notes, and work estimates.

### `execution-plan.md`
Executable task plan with: phase-based task breakdown, per-task shell commands, done criteria (runnable verification commands), rollback steps for high-risk tasks, dependency graph (Mermaid), status tracker table, and human intervention checkpoints.

---

## Skills Structure

```
skills/
├── prd-generator/
│   ├── SKILL.md                        # Skill definition and interview flow
│   └── references/
│       └── prd-template.md             # Full PRD document template
├── tech-design/
│   ├── SKILL.md                        # Skill definition and design steps
│   └── references/
│       ├── tech-design-template.md     # Full tech design document template
│       └── tech-selection-guide.md     # Technology selection reference by category
└── task-executor/
    ├── SKILL.md                        # Skill definition and granularity rules
    └── references/
        ├── task-template.md            # Task and document format template
        └── granularity-guide.md        # Rules for sizing tasks correctly
```

Each skill follows Claude's three-level loading system: the `SKILL.md` stays lean (triggers and steps only); reference files are loaded on demand during execution.

---

## Requirements

- Claude Code with skills support enabled
- Claude CLI (`claude`) installed and authenticated

---

## Contributing

1. Fork this repo
2. Edit the relevant `SKILL.md` or reference files
3. Test locally with `claude skills add skills/<skill-name>`
4. Open a PR with a description of what you changed and why

To package a skill for distribution:

```bash
# From the repo root
python scripts/package_skill.py skills/prd-generator ./dist
python scripts/package_skill.py skills/tech-design ./dist
python scripts/package_skill.py skills/task-executor ./dist
```

---

## License

MIT
