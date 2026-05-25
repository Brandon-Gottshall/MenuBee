# MenuBee RFCs

MenuBee RFCs record architectural and product decisions that should survive
phase boundaries. They are not implementation plans and they do not replace the
phase documents. They bind or propose intent so later phases do not harden
accidental assumptions into tests or code.

## Format

RFCs use the Antechamber-style root `rfcs/000N-kebab-title.md` pattern.

Required header:

```markdown
# RFC 000N: Title

Status: proposed
Date: YYYY-MM-DD
Phase: phase or milestone context
Related: linked planning documents
```

Expected sections:

- `Summary`
- `Context`
- `Decision`
- `Detailed Contract`
- `Alternatives Considered`
- `Consequences`
- `Required Planning Doc Updates`
- `Test Plan Updates`
- `Acceptance Gate`
- `Open Questions`, only when the RFC intentionally leaves something open

## Status Values

- `draft`: being shaped, not ready for review.
- `proposed`: ready for review; not yet binding.
- `accepted`: binding for future planning, tests, and implementation.
- `rejected`: kept for history.
- `superseded`: replaced by a later RFC.

## Phase Rule

Phase 3 must not begin while any RFC marked as blocking Phase 3 remains
`draft` or has unresolved acceptance-gate items. A proposed RFC may become
accepted by review approval, or it may be revised or split before acceptance.
