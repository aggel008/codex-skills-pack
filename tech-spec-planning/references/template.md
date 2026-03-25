# Tech Spec Template

Use this as the default structure for `work/<feature>/tech-spec.md`.

```md
---
created: YYYY-MM-DD
status: draft | approved
size: S | M | L
branch: <branch>
---

# Tech Spec: <feature name>

## Solution

High-level implementation approach.

## Architecture

### Components Affected

- component
- component

### Data Flow

Describe how requests, data, or events move.

### Shared Resources

- database pool
- client singleton
- browser instance
- or `None`

## Decisions

### Decision 1

- decision
- rationale
- alternatives considered
- user-spec anchor or `[TECHNICAL]`

## Data Model

Only when relevant.

## Dependencies

- new dependencies
- existing modules used

## Testing Strategy

- unit
- integration
- e2e if needed

## Risks

- risk and mitigation

## User-Spec Deviations

- explicit deviations or `None`

## Technical Acceptance Criteria

- [ ] criterion 1
- [ ] criterion 2

## Implementation Tasks

### Wave 1

#### Task 1
- Description:
- Files to modify:
- Files to read:
- Verification:

### Wave 2
```

## Notes

- Keep tasks brief.
- Put reasoning in Decisions, not inside task descriptions.
- Include only real files and plausible verification steps.
