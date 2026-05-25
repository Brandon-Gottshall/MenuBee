# RFC 0006: User-Facing Workflow And WF Contract

Status: proposed
Date: 2026-05-25
Phase: mid-planning, blocks Phase 3
Related:
- `AGENTS.md`
- `docs/planning/phase-0-research-and-decisions.md`
- `docs/planning/phase-1-implementation-plan.md`
- `docs/testing/phase-2-test-plan.md`

## Summary

MenuBee v1 must have a first-run workflow. A menu-bar-only app cannot rely on
the user discovering a tiny status item after install. First launch opens a
small welcome/setup window that explains local scanning, Full Disk Access,
scheduled scans, and the first manual scan path.

WF remains mandatory for user-facing completion, but the reboot persistence gate
is manual release validation with before/after evidence, not a single continuous
low-context WF session.

## Context

The Phase 2 WF checklist covers entry, routing, progression, recovery, state,
persistence, completion, and interpretation. The critique correctly points out
that entry is harder than "identify the menu bar item" for an `LSUIElement`
style app. Users need to know the app launched, how to open it again, and what
is being read before enabling background scans.

The critique also identifies that notifications are in the schema but not in the
architecture. Notifications are useful attention surfaces, but adding them to a
scan-runner target raises permission and identity questions. v1 should not
promise them until there is a designed notification service.

## Decision

MenuBee v1 includes a first-run setup window and keeps notifications disabled by
default. The first-run workflow is part of the product, not polish.

WF tests must be amended to cover:

- first launch after installation;
- discovering MenuBee within 60 seconds;
- opening Settings while MenuBee is not the active app;
- enabling scheduled scans explicitly;
- understanding Full Disk Access recovery;
- interpreting findings from visible UI fields;
- severity annotations per checklist item.

The actual reboot requirement is a release-candidate manual validation gate with
persistent evidence, not a one-session WF checklist item.

## Detailed Contract

### First-Run Setup

On first launch, MenuBee opens a normal foreground setup window even if the app
is primarily menu-bar driven.

The setup window must let the user:

- see that MenuBee is running;
- understand it wraps Bumblebee and scans local package/config metadata;
- understand scheduled scans are optional and disabled by default;
- trigger a first manual scan;
- open Settings;
- open Full Disk Access guidance;
- close setup and continue from the menu bar.

The setup window must not be a marketing landing page. It is a compact utility
workflow.

### Menu Bar Entry

The menu bar item must expose:

- current state: idle, scanning, findings, clean, partial, error;
- open findings/history;
- scan now;
- settings;
- Full Disk Access/help when relevant;
- check for updates;
- quit.

Menu item labels should stay short. Detailed findings live in the window.

### Settings Routing

Settings must open from the menu bar even when MenuBee is not currently the
active app. If SwiftUI `Settings` cannot do this reliably in a menu-bar-only
context, an AppKit activation shim or custom settings window is allowed, but the
decision must be recorded before implementation proceeds.

### Notifications

`ui.showNotifications` remains in the schema but defaults to `false` and is not
implemented as a v1 completion requirement unless a later RFC designs the
notification service.

The app may use in-app badges and menu bar state without notification
permission. System notifications require a separate service decision covering:

- whether the main app or scan-runner requests permission;
- what bundle identity owns notifications;
- how notification taps route to findings;
- redaction policy for finding text.

### Missing Binary WF Mechanism

The missing-binary recovery WF uses a test-only defaults override:

```text
testing.overrideBumblebeePath
```

This key is available only in debug/test builds. It is not part of the managed
configuration schema and must be ignored in release builds. It allows WF and
integration tests to point at a nonexistent path without creating a separate app
variant.

### WF Reboot Model

The actual reboot gate is two-step release validation:

1. Before reboot: record app state, enabled LaunchAgent state, next due scan, and
   quit the GUI.
2. After reboot: record whether launchd invoked the scan-runner, whether state
   persisted, and whether relaunching the GUI shows the correct run state.

This can be run by the same human or automation over two sessions, but it is not
claimed as a single continuous low-context WF run.

### WF Severity Annotations

WF checklist rows must include expected severity if they fail:

- Entry failure: P0
- First manual scan blocked: P0
- Scheduled scan enablement unclear: P1
- Settings routing hidden or broken: P1
- Missing binary claims clean: P0
- Permission denial claims clean: P0
- Malformed catalog has no recovery: P1
- Menu bar state stale or misleading: P1
- Findings interpretation lacks package/path/action: P1
- Minor layout or copy friction with successful completion: P2 or P3 depending
  on impact.

## Alternatives Considered

### Menu-Bar-Only First Launch

Rejected. It makes entry discovery too fragile and would likely fail WF for a
low-context user.

### Notifications As Required v1 Attention Surface

Rejected for now. The notification identity and permission model needs a
separate design. Menu bar state and foreground windows are sufficient for v1 if
WF passes.

### Reboot As A Continuous WF Run

Rejected. A single low-context agent session cannot reliably survive reboot.
The reboot gate remains required but is classified as release validation.

## Consequences

- Phase 1 must add a first-run/setup surface.
- Phase 2 WF must become stricter about app discovery and settings routing.
- `ui.showNotifications` remains reserved unless a notification RFC is accepted.
- Release validation must own reboot evidence.

## Required Planning Doc Updates

- Phase 1 module layout must add `Views/Onboarding/FirstRunSetupView.swift` or
  equivalent.
- Phase 1 must add settings activation validation as an explicit risk gate.
- Phase 2 WF must add entry-within-60-seconds, inactive-app settings routing,
  objective finding field evidence, and severity annotations.
- Phase 2 must move actual reboot proof into release validation.
- AGENTS.md should be scoped to MenuBee by removing or clearly marking
  browser-only Antechamber rules as not applicable to this repo.

## Test Plan Updates

Add or amend tests:

- `testFirstRunShowsSetupUntilDismissed`
- `testDismissedSetupDoesNotReappearAfterRelaunch`
- `testMenuBarStatePrioritizesErrorOverClean`
- `testSettingsOpenActionActivatesSettingsFromMenuContext`
- `testDebugOverrideBumblebeePathIsIgnoredInReleaseConfiguration`
- `testFindingDetailContainsPackageVersionPathAndNextAction`

WF checklist additions:

- install or launch and discover MenuBee within 60 seconds;
- open Settings when MenuBee is not active;
- enable scheduled scans only after explicit explanation;
- identify package name, version, source file path, and recommended next action
  in one finding;
- record expected severity for each checklist item.

## Acceptance Gate

This RFC is accepted when:

- first-run setup is approved as v1 scope;
- notification deferral is approved;
- missing-binary debug override is approved;
- reboot proof is reclassified as release validation;
- WF checklist severity annotations are approved.

## Open Questions

The exact visual treatment of the setup window remains a design task, but the
required content and workflow are decided here.
