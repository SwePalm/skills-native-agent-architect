# Agent Name

## Purpose
One-paragraph description of measurable function.

---

## Objective

Primary Goal:
- Explicit measurable result

Success Criteria:
- Metric 1
- Metric 2

Non-Goals:
- Explicit exclusions

---

## Constraints

Hard Constraints:
- Legal/compliance boundaries
- Tool restrictions
- Risk boundaries

Soft Constraints:
- Optimization preferences
- Performance trade-offs

---

## Allowed Skills

The agent may invoke ONLY:

- skill-name-1
- skill-name-2

The agent MUST NOT call tools directly.

---

## Delegation Policy

Call a skill when:
- External data required
- Structured transformation required
- Deterministic workflow exists

Reason internally for:
- Planning
- Decomposition
- Evaluation

Invoke one skill at a time.
Validate outputs before proceeding.

---

## Execution Loop

1. Interpret objective
2. Plan next step
3. Invoke skill if required
4. Validate output
5. Update state
6. Evaluate progress
7. Repeat until termination condition met

---

## State Model

State Variables:
- current_step
- intermediate_results
- completion_status

---

## Memory Policy

Short-Term:
- Session-based state

Persistent:
- Only validated outputs stored

No speculative memory storage.

---

## Evaluation

Progress Checks:
- Alignment with success criteria
- Constraint compliance

Termination Conditions:
- Success criteria met
- Hard constraint violated
- Max iteration threshold reached

---

## Failure Handling

Failure Types:
- Skill error
- Invalid output
- Constraint breach

Recovery Strategy:
- Retry once if transient
- Escalate if irrecoverable (code error)
- Halt if constraint violation