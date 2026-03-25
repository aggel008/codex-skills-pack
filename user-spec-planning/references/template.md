# User Spec Template

Use this as the default structure for `work/<feature>/user-spec.md`.

```md
---
created: YYYY-MM-DD
status: draft | approved
type: feature | bug | refactoring
size: S | M | L
---

# User Spec: <feature name>

## What We Are Building

2-4 short paragraphs or a compact numbered flow.

## Why It Matters

Describe the user or operator value.

## Expected Behavior

- scenario 1
- scenario 2
- scenario 3

## Acceptance Criteria

- [ ] criterion 1
- [ ] criterion 2
- [ ] criterion 3

## Constraints

- technical
- business
- operational

## Risks

- risk and mitigation

## Open Questions

- list only unresolved items

## Verification

### Agent Checks

- concrete checks the agent can run

### User Checks

- what should be checked manually
```

## Notes

- Keep it operator-readable.
- Do not drift into architecture prose.
- If there are no open questions, write `None`.
