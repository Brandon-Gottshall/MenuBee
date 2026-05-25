# RFC 0001: Pre-Phase 3 Architecture Gate

Status: accepted
Date: 2026-05-25
Phase: mid-planning, blocks Phase 3
Related:
- `docs/planning/phase-0-research-and-decisions.md`
- `docs/planning/phase-1-implementation-plan.md`
- `docs/testing/phase-2-test-plan.md`
- `rfcs/0002-scheduling-and-launchagent.md`
- `rfcs/0003-run-persistence-and-ndjson.md`
- `rfcs/0004-target-packaging-signing-and-privacy.md`
- `rfcs/0005-configuration-and-catalog-contract.md`
- `rfcs/0006-user-facing-workflows-and-wf.md`
- `rfcs/0007-release-operations.md`

## Summary

Phase 3 must not start by writing tests against undecided architecture. The
planning critique found several decisions that were described as recommendations
but left open in ways that would directly shape test APIs, target layout,
bundle structure, UI flows, and release validation. This RFC makes those
decisions explicit as a pre-Phase 3 gate.

## Context

The original planning artifacts are organized, but several core decisions remain
ambiguous:

- `SMAppService` scheduling with a static plist was chosen while exact cadence
  and due semantics were left open.
- Raw NDJSON persistence assumes `runs/<run_id>.ndjson`, but the wrapper does
  not know upstream `run_id` until output exists.
- The GUI app and scan-runner target need shared code, but the packaging model
  is not specified.
- TCC and Full Disk Access recovery are acknowledged but not designed.
- Cross-process notification from scan-runner to GUI is not specified.
- `scan.profiles` is plural while Bumblebee accepts a singular `--profile`.
- `launchAgent.enabled` defaulting to true conflicts with first-run trust.
- The LaunchAgent plist path in Phase 1 is wrong for `SMAppService`.
- Release validation is referenced but not defined.

Writing Phase 3 tests before these decisions are settled would turn design
debates into test rewrites.

## Decision

Phase 3 is blocked until the RFC set introduced with this document is accepted
or explicitly revised. Phase 3 test scaffolding must use the accepted RFCs as
the source of truth when a Phase 0, Phase 1, or Phase 2 document conflicts with
an RFC.

For the first implementation cycle, the RFCs are the decision authority for:

- LaunchAgent registration, cadence, and first-run enablement.
- Run file naming, raw NDJSON storage, cache format, retention, and locks.
- Target sharing, bundle locations, signing identity shape, TCC/FDA UX, privacy
  manifest scope, and logging.
- Configuration schema, catalog resource shape, and Bumblebee argument mapping.
- First-run UX, settings routing, WF checklist shape, and release-candidate
  manual validation.
- Sparkle key custody, notarization, appcast, and release evidence.

## Detailed Contract

### RFC Authority

When an accepted RFC conflicts with a previous planning document, the RFC wins.
The planning document must be updated before Phase 3 starts so future agents do
not have to infer precedence.

### Blocking Decisions

The following RFCs are blocking for Phase 3:

> "None of these below are explicitly approved in the acceptance of this RFC. However, further planning based on acceptance is acceptable practice."
> Brandon Gottshall (Approval Authority) 

| RFC | Blocking area |
| --- | --- |
| RFC 0002 | `SMAppService`, LaunchAgent cadence, due semantics, first-run enablement. |
| RFC 0003 | Run ID provenance, raw NDJSON pathing, cache format, retention, locks, GUI update notification. |
| RFC 0004 | Shared code packaging, bundle paths, signing identifiers, Full Disk Access, privacy manifest, logging. |
| RFC 0005 | Defaults schema, singular profile model, catalog resources, findings-only validation. |
| RFC 0006 | First-run workflow, menu bar/settings routing, notifications stance, WF severity/evidence. |
| RFC 0007 | Release validation, Sparkle key custody, notarization, appcast, update packaging. |

### Phase 3 Entry Criteria

Before Phase 3 starts:

1. The blocking RFCs are accepted or explicitly amended.
2. Phase 0, Phase 1, and Phase 2 docs are patched to match accepted RFCs.
3. Phase 2 test plan includes the tests required by accepted RFCs.
4. Any spike called out as required by an RFC has either been completed or
   converted into a Phase 3 failing test with a bounded assumption.
5. `git status` is clean.

### RFC Scope Discipline

An RFC records decisions and contracts, not full implementation plans. File-level
tasks remain in Phase 1 and later implementation plans. Test names and required
behaviors belong in RFCs only when the decision cannot be safely implemented
without them.

## Alternatives Considered

### Proceed To Phase 3 And Fix As Tests Fail

Rejected. Test-first discipline only helps when the desired behavior is known.
For unsettled target layout, LaunchAgent semantics, and persistence naming,
tests would encode guesses.

### One Large Omnibus RFC

Rejected. One document would hide decision boundaries and make future superseding
hard. The critique spans separate axes with different owners and acceptance
evidence.

### Patch Phase 0-2 Directly Without RFCs

Rejected. Direct edits would lose the decision rationale. The RFC pattern exists
so mid-planning changes are explicit, reviewable, and durable.

## Consequences

- Phase 3 starts later but with clearer test contracts.
- The initial test scaffolding will be narrower and less likely to be rewritten.
- Future agents can read accepted RFCs before touching code.
- Some Phase 0-2 text will become historical and must be amended or linked to
  RFC supersession.

## Required Planning Doc Updates

After acceptance:

- Add an RFC section to `README.md`.
- Patch Phase 0, Phase 1, and Phase 2 to state that accepted RFCs supersede
  conflicting earlier planning text.
- Update the Phase 1 module table and Phase 2 test plan to include accepted RFC
  decisions.

## Test Plan Updates

No direct XCTest or WF case is introduced by this RFC. The subordinate RFCs
define the test updates.

## Acceptance Gate

This RFC is accepted when:

- the RFC set exists in `rfcs/`;
- every critique item classified P0 or P1 is covered by at least one RFC;
- Phase 3 is explicitly blocked on accepted RFCs in repo documentation.

## Open Questions

None. This RFC is procedural; technical open questions are owned by the
subordinate RFCs.

