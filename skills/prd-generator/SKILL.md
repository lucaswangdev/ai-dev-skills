---
name: prd-generator
description: Generates a structured prd.md product requirements document by interviewing the user. Use whenever someone wants to define a product or feature, says "write a PRD", "generate requirements doc", "I have an idea I want to spec out", "help me define the product", or is starting any software/system project. Even if the user's description is vague, trigger this skill immediately and gather information through dialogue. The output prd.md serves as input to the tech-design skill.
---

# PRD Generator Skill

Turn a user's idea into a structured `prd.md` through a short, focused interview.

## Guiding Principles

- **Progressive collection**: Ask questions in priority order across 2-3 rounds, not all at once
- **Guided clarification**: When the user's answer is vague, offer choices or examples
- **80% fast**: Produce a solid first draft quickly, iterate from there
- **Stable interface**: The output `prd.md` structure is a contract with the tech-design skill — never drop sections

---

## Interview Flow

### Round 1 — Core (always ask)

"Please describe in 1-2 sentences:
1. What problem does this product/feature solve?
2. Who is the target user?"

### Round 2 — Scope (always ask)

Based on Round 1, ask:
"1. What are the must-have features? (list 3-5)
2. What is explicitly out of scope?
3. Any reference products or competitors?"

### Round 3 — Constraints (ask only if relevant context exists)

"1. Technology preferences? (e.g., must be Python, must be web-based)
2. Performance or scale requirements?
3. Any deadline or milestones?
4. Integration with existing systems?"

### Confirm Before Generating

Show the user a brief summary of collected info and ask for confirmation before writing the file.

---

## Output

Read `references/prd-template.md` for the full section structure and fill it in based on the interview.

Key rules:
- Write "N/A" for sections with no information — never drop sections
- Feature table must include Priority (P0/P1/P2) and Acceptance Criteria columns
- Success metrics must be quantifiable where possible
- Out of Scope section is mandatory — leaving it blank causes downstream problems

## Steps

1. Extract any info already present in the conversation
2. Run the interview (max 3 rounds) to fill gaps
3. Show a key-info summary; ask for user confirmation
4. Render `prd.md` from the template, save to the user's specified directory (default: current)
5. Tell the user: this file is the input for the **tech-design skill** to generate a technical design

## Quality Check

Before saving, verify:
- [ ] Every P0 feature has an acceptance criterion
- [ ] Out of Scope is explicitly listed
- [ ] At least one quantifiable success metric exists
- [ ] User profile table has at least one row
