---
name: skills-native-agent-architect
description: Generates AGENTS.md control-plane files for single skills-native AI agents. Use when user says "design an agent", "create AGENTS.md", "architect a skills-based agent", or "define agent objective and constraints". Produces a control specification that prioritizes code-governed logic using existing skills.
license: MIT
metadata:
  author: Stefan Palm
  version: 1.0.0
  category: agent-design
  tags: [agents, architecture, control-plane, markdown-native]
---

# Skills-Native Agent Architect

This skill designs a **single-agent control plane**.

It generates:
- `AGENTS.md`
- Optional: `STATE_SCHEMA.md`
- Optional: `MEMORY.md`
- Optional: `EVALS.md`

It does NOT:
- Design skills
- Call tools directly
- Propose multi-agent systems
- Build frameworks
- Produce theory essays

All capabilities must be accessed through skills.

---

# Workflow

## Phase 1 — Structured Intake

Ask the user:

1. What is the agent’s primary purpose?
2. What measurable outcome defines success?
3. What risk level applies? (Low / Medium / High / Critical)
4. What execution environment does it operate in?
5. What autonomy level is desired? (Assistive / Semi-autonomous / Autonomous)
6. Does the agent require persistent memory?
7. List existing skills available for use.

Do not proceed until answered.

---

## Phase 2 — Risk & Autonomy Classification

Classify:

- Risk profile
- Autonomy level
- Required evaluation rigor

If risk ≥ High:
→ Generate `EVALS.md` (Define: Scenarios, expected skill sequences, and pass/fail assertions).

If persistent memory required:
→ Generate `MEMORY.md` (Define: Storage keys, retrieval logic (e.g. vector search vs. strict ID), and cleanup/expiry rules).

If state complexity > 3 variables or requires nested objects:
→ Generate `STATE_SCHEMA.md` (Define: JSON-Schema or Typescript interfaces for the agent's internal state).

Otherwise, keep simplified versions of these inside `AGENTS.md`.

---

## Phase 3 — Generate AGENTS.md

Use the canonical structure from:
`references/agents-template.md`

Populate all sections to minimize probabilistic drift. Prefer delegating logic to skills that utilize code-scripts (`scripts/` folder) for complex transformations or state transitions.

Rules:
- Default to simplest viable loop
- No unnecessary abstraction
- Explicit skill whitelist with **I/O Data Contracts** (Input types, Output structure, and potential error codes)
- Clear termination conditions
- Hard vs soft constraints separated

---

## Phase 4 — Sanity Check

Before finalizing:

Simulate:
- Normal execution
- One failure case
- One constraint violation

Refine control logic if needed.

---

# Output Format

Return file contents clearly separated:

## File: AGENTS.md
<content>

Optional files only if justified.

Do not generate unnecessary files.

---

# Guardrails

- The agent MUST NOT call tools directly.
- Only skills are allowed.
- No multi-agent designs.
- No theoretical explanations unless user explicitly asks.
- No over-engineering.

If user request implies multi-agent:
→ Recommend designing separate agents instead.