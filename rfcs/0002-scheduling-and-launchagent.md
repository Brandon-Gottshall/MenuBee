# RFC 0002: Scheduling And LaunchAgent Contract

Status: proposed
Date: 2026-05-25
Phase: mid-planning, blocks Phase 3
Related:
- `docs/planning/phase-0-research-and-decisions.md`
- `docs/planning/phase-1-implementation-plan.md`
- `docs/testing/phase-2-test-plan.md`
- `vendor/bumblebee/docs/deployment-macos.md`

## Summary

MenuBee v1 uses a bundled `SMAppService` LaunchAgent on a fixed cadence. The
scan-runner performs due checks using `NSUserDefaults` and sidecar state. Exact
wall-clock launch is not promised in v1; the product promises a daily scheduled
scan that runs on the first LaunchAgent tick inside the configured schedule
window, or reports why it did not run.

The LaunchAgent is disabled by default and enabled only after explicit user
action.

## Context

`SMAppService.agent(plistName:)` registers a LaunchAgent plist bundled inside
the app. That plist is part of the signed bundle and is not a good place for
user-generated schedule mutations. The original Phase 0 plan chose
`SMAppService` but left the cadence and due semantics open. That ambiguity
would leak into tests for `LaunchAgentService`, `ScanCoordinator`, settings UI,
and WF persistence.

Bumblebee's deployment docs include a baseline LaunchAgent pattern, but MenuBee
has a stronger product invariant: all settings live in `NSUserDefaults` under
`com.moonsout.menubee`, including MDM-overridable schedule settings.

## Decision

Use a fixed-cadence LaunchAgent with in-runner due checks for v1.

The default cadence is every 15 minutes. This is the maximum scheduling drift
MenuBee accepts for v1. A user setting of `09:00` with `15` minutes of jitter
means:

- the runner computes a deterministic per-day due instant between `09:00` and
  `09:15`;
- the first LaunchAgent tick at or after that due instant runs the scan;
- the scan may start up to one cadence interval after the due instant;
- the UI describes this as "around 9:00 AM" and exposes the next eligible scan
  time, not an exact alarm.

`launchAgent.enabled` defaults to `false`. First launch shows a user-facing
setup path explaining scheduled scans, what they read, and how to enable them.
Manual scan remains available without enabling the LaunchAgent.

## Detailed Contract

### Bundle Location

The LaunchAgent plist must be bundled at:

```text
Contents/Library/LaunchAgents/com.moonsout.menubee.scan.plist
```

The Phase 1 path `Resources/LaunchAgents/com.moonsout.menubee.scan.plist` is
wrong for `SMAppService` and must be corrected.

The plist should use `BundleProgram` to point at the scan-runner inside the same
app bundle, not a user-writable path.

### Cadence

The LaunchAgent fires every 15 minutes using launchd interval semantics.

The runner is cheap when not due:

1. read effective configuration;
2. read last-run sidecar state;
3. compute whether a scan is due;
4. exit zero with a `not_due` log record when no scan should run.

### Due Semantics

For each local calendar day, the scheduled due instant is:

```text
scan.schedule.hour:scan.schedule.minute + deterministic jitter
```

Jitter is deterministic per local date and installation identity so the same
machine does not shift within a day, but multiple machines do not all scan at
the exact same second. The jitter range is `0...scan.schedule.jitterMinutes`.

A scheduled scan is due when all are true:

- `scan.enabled == true`;
- `launchAgent.enabled == true`;
- no complete scheduled scan has been recorded for the same local day and same
  effective schedule key;
- now is greater than or equal to the due instant.

If the Mac was asleep or powered off during the due instant, the next cadence
tick after wake may run the scan.

### Manual Scans

Manual scan uses the current GUI-effective configuration and bypasses due checks.
It still uses the same scan coordinator and lock. It must not require
`launchAgent.enabled == true`.

Manual scan must not rely on cross-process defaults propagation timing. The GUI
must either:

- run the scan through an in-process coordinator using the already-validated
  effective configuration; or
- write a wrapper-owned config snapshot and pass that snapshot to
  `MenuBeeScanRunner`.

Scheduled LaunchAgent scans read defaults directly because they are not expected
to reflect an edit made seconds earlier in the GUI.

### First-Run Enablement

The app must not silently register the LaunchAgent on first launch. The user
must press an explicit enable action.

The enable flow must show:

- MenuBee runs a local package/config scanner;
- scheduled scans may read project manifests and developer configuration paths;
- Full Disk Access may be needed for complete coverage;
- the schedule is approximate within the 15-minute cadence;
- the user can disable background scans later.

### MDM Behavior

If `launchAgent.enabled` is forced true by managed preferences, the app may
register the LaunchAgent without user toggling, but the UI must show that the
setting is managed.

If schedule fields are forced, the settings controls are read-only and show the
managed state.

### Prototype Requirement

Before production LaunchAgent code is claimed complete, run a small local spike
or scaffolded test app that proves:

- `SMAppService.agent(plistName:)` can register the bundled plist from
  `Contents/Library/LaunchAgents/`;
- the scan-runner path resolves through `BundleProgram`;
- the helper is invoked repeatedly by launchd;
- a disabled setting makes the runner exit without scanning.

This spike can be deleted after its result is recorded.

## Alternatives Considered

### Manual User LaunchAgent Plist Generation

Rejected for v1. It supports exact `StartCalendarInterval`, but it creates
mutable plist lifecycle, uninstall, update, and MDM complexity. It is a possible
v2 path if exact schedule semantics become more important than bundled
registration.

### In-Process Swift Timer

Rejected. It violates the invariant that scheduled scans survive GUI quit.

### Hourly Or Six-Hour Cadence

Rejected for v1 because the drift would be too large to reconcile with a user
selecting an hour/minute schedule.

### Five-Minute Cadence

Deferred. It improves schedule precision but increases background wakeups. A
15-minute cadence is a conservative v1 default.

## Consequences

- MenuBee's schedule language must say "around" or show a window, not imply
  alarm-clock precision.
- The scan-runner must be able to do a cheap not-due exit.
- Phase 2 tests must cover due computation and first-run disabled behavior.
- Exact wall-clock launch remains a documented non-goal for v1.

## Required Planning Doc Updates

- Phase 0 must replace "exact calendar-only scheduling is an open prototyping
  question" with the fixed 15-minute cadence contract.
- Phase 0 defaults must change `launchAgent.enabled` from `true` to `false`.
- Phase 1 module layout must move the LaunchAgent plist to
  `Contents/Library/LaunchAgents/`.
- Phase 1 must add first-run enablement work before LaunchAgent registration.

## Test Plan Updates

Add or amend tests:

- `testLaunchAgentDefaultsToDisabled`
- `testScheduledScanRunsOnFirstTickAfterDailyDueInstant`
- `testScheduledScanDoesNotRunTwiceForSameLocalDayAndScheduleKey`
- `testDeterministicJitterIsStableWithinLocalDay`
- `testManualScanBypassesDueCheckAndLaunchAgentEnabled`
- `testManualScanUsesCurrentEffectiveConfigurationWithoutWaitingForDefaultsSync`
- `testManagedLaunchAgentEnabledCanRegisterWithoutUserToggle`
- `testDisabledScheduleDoesNotRegisterAgent`

WF must include:

- first-run user chooses whether to enable scheduled scans;
- user can understand schedule is approximate;
- disabled LaunchAgent still allows a manual scan.

## Acceptance Gate

This RFC is accepted when:

- the 15-minute cadence and approximate schedule language are approved;
- the default disabled LaunchAgent posture is approved;
- the bundle path correction is accepted;
- Phase 0-2 docs are queued for updates.

## Open Questions

None for v1. Exact wall-clock scheduling is intentionally deferred.
