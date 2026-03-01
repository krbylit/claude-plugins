# SPEC.md Mandatory Schema

Every spec MUST include these 12 sections. If a section is not applicable, include it with a brief note explaining why.

## 1. Purpose

One paragraph describing why this work exists and what it achieves.

## 2. Users and Stakeholders

Who benefits from this work? Who has opinions or authority over decisions?

## 3. Problem Statement

**Current state**: What exists today and what's wrong with it.
**Desired state**: What the world looks like after this work ships.

## 4. Scope

**In-scope**: Explicit list of what this work covers.
**Out-of-scope**: Explicit list of what this work does NOT cover (non-goals).

## 5. Success Criteria

Measurable, observable criteria. Avoid vague language like "improved" or "better."

## 6. Constraints and Invariants

Non-negotiable technical, business, timeline, or resource constraints. Things that MUST remain true.

## 7. Open Questions

Link to `OPEN_QUESTIONS.md` for the authoritative list. Summarize count and critical items here.

## 8. Proposed Approach

The recommended approach, including:
- High-level architecture or design
- Key technology choices
- **Alternatives considered** and why they were rejected

## 9. Interfaces and Data

API contracts, data models, message formats, file schemas. Only if applicable — mark N/A otherwise.

## 10. Edge Cases and Failure Modes

What happens when things go wrong? Include:
- Known edge cases
- Failure scenarios and recovery strategies
- Degraded-mode behavior

## 11. Acceptance Tests

Concrete, testable scenarios that prove the work is done. Format:
- **Given** [precondition]
- **When** [action]
- **Then** [expected result]

## 12. Rollout and Rollback Plan

How this work gets deployed and what happens if it needs to be undone.

---

## Progressive Disclosure Rule

If any section grows beyond ~50 lines, split it into a dedicated sub-spec file and link it from SPEC.md:

```markdown
## 9. Interfaces and Data

See [API_SPEC.md](./API_SPEC.md) for detailed API contracts.
```
