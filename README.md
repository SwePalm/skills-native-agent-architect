# Skills-Native Agent Architect

A specialized AI agent skill designed to architect single-agent control planes using the [Agent Skills Specification](https://agentskills.io/specification).

## Philosophy: Code-Governed Autonomy

This architect follows a **"Skills-Native"** philosophy:
1. **Capability Separation**: Agents never call tools directly; they only invoke skills.
2. **Code over Probability**: Complex logic is delegated to skill scripts (`scripts/` folder) to ensure deterministic outcomes.
3. **Control-Plane First**: It generates the `AGENTS.md` and supporting control files (`MEMORY.md`, `EVALS.md`, `STATE_SCHEMA.md`) that act as a strict contract for agent execution.

## Directory Structure

```text
.
├── SKILL.md                 # Core architect instructions and workflow
├── references/
│   ├── design-principles.md  # The 11 core principles of skills-native design
│   └── agents-template.md    # The canonical AGENTS.md structure
└── README.md                # You are here
```

## How to Use

1. **Load the Skill**: Import `SKILL.md` into your agentic environment.
2. **Trigger the Design**: Ask the agent to "design an agent" or "architect a skills-based solution."
3. **Structured Intake**: Follow the 7-question intake phase to define purpose, risk, and existing skills.
4. **Implementation**: Take the resulting `AGENTS.md` and use it as the prompt/configuration for your runtime agent or as a spec for a `skill-creator` agent.

## Features

- **Risk-Based Artifacts**: Automatically generates extra governance files (`EVALS.md`, etc.) based on defined risk levels.
- **I/O Contracts**: Enforces strict Data Contracts for all defined skills to prevent integration errors.
- **Multi-Agent Guardrails**: Prevents over-engineering by focusing on robust single-agent control loops.

---
Created by [Stefan Palm](https://github.com/SwePalm)
