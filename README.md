# MenuBee

MenuBee is a planned macOS menu bar wrapper around
[perplexityai/bumblebee](https://github.com/perplexityai/bumblebee). It will run
Bumblebee on a daily launchd-backed schedule, persist raw NDJSON scan output, and
surface findings in native SwiftUI windows.

This repository currently contains the project kickoff documentation and test
planning only. No Swift, plist, build, or production test scaffolding has been
implemented yet.

## Product Scope

MenuBee v1 is intentionally local-first:

- macOS menu bar app.
- Upstream Bumblebee vendored as a git subtree under `vendor/bumblebee/`.
- Wrapper code under `MenuBee/`.
- Settings stored in `NSUserDefaults` under `com.moonsout.menubee`.
- launchd LaunchAgent invokes scans so scheduled scans survive GUI quit.
- Raw Bumblebee NDJSON persisted as-is under
  `~/Library/Application Support/MenuBee/runs/`.
- Code signed and notarized from v1.
- Sparkle with EdDSA-signed appcast for direct distribution.
- Reserved remote endpoint and auth settings, but no upload code in v1.

## Current Phase

The project has completed planning through Phase 2:

1. [Phase 0 - Research and Decisions](docs/planning/phase-0-research-and-decisions.md)
2. [Phase 1 - Implementation Plan](docs/planning/phase-1-implementation-plan.md)
3. [Phase 2 - Test Plan](docs/testing/phase-2-test-plan.md)

Phase 3 is intentionally not started. Phase 3 will be the first code phase and
must create failing XCTest cases and WF harness artifacts before production code.

## RFCs

Mid-planning architectural decisions live in [rfcs/](rfcs/). Accepted RFCs
supersede conflicting earlier planning text. Phase 3 is blocked until the
pre-Phase 3 RFC gate is accepted and Phase 0-2 documents are patched to match.

## Hard Invariants

- Patch-wrapper layout: subtree upstream, wrapper code separate.
- No hardcoded settings in views.
- launchd owns scheduled scans; an in-process timer is not acceptable.
- Raw NDJSON run files are canonical and must remain round-trippable.
- Scan and upload are separate concerns.
- Future remote ingestion remains open architecturally but is not built in v1.

## Testing Doctrine

This repo follows the WF testing rule in [AGENTS.md](AGENTS.md):

> Regression tests prove the app still works as built. WF tests prove a
> low-context user can actually use it.
