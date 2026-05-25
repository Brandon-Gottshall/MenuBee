# RFC 0004: Target Packaging, Signing, And Privacy Access

Status: proposed
Date: 2026-05-25
Phase: mid-planning, blocks Phase 3
Related:
- `docs/planning/phase-0-research-and-decisions.md`
- `docs/planning/phase-1-implementation-plan.md`
- `docs/testing/phase-2-test-plan.md`
- `vendor/bumblebee/docs/deployment-macos.md`

## Summary

MenuBee uses an Xcode workspace with a shared Swift package for non-UI logic,
a main app target, and a scan-runner executable target. The LaunchAgent plist is
bundled under `Contents/Library/LaunchAgents/`, and the scan-runner plus
Bumblebee binary live under `Contents/Library/Helpers/`.

MenuBee v1 is unsandboxed, Developer ID signed, hardened-runtime notarized, and
explicit about Full Disk Access limitations. Full Disk Access guidance is a
first-class product surface, not a hidden troubleshooting note.

## Context

The Phase 1 file layout lists `ScanRunner/MenuBeeScanRunner.swift`, but does not
define how the runner shares configuration, persistence, process, and error code
with the GUI. It also lists the LaunchAgent under `Resources/`, which is not the
runtime bundle location required by `SMAppService`.

The planning critique also identified that TCC/FDA behavior affects the product
claim. A background LaunchAgent may see silent denials where an interactive app
would show user-facing context. MenuBee must help the user grant access and must
not call a partial scan clean.

## Decision

Use this target model:

| Target | Type | Role |
| --- | --- | --- |
| `MenuBeeShared` | local Swift package/library target | Configuration, persistence, NDJSON parsing, runner services, state, logging, errors. |
| `MenuBee` | macOS SwiftUI app target | Menu bar, findings, settings, first-run, Sparkle, user-facing state. |
| `MenuBeeScanRunner` | command-line executable target | LaunchAgent entrypoint and manual scan worker. Imports `MenuBeeShared`. |
| `bumblebee` | Go executable copied from `vendor/bumblebee` build | Scanner invoked by `MenuBeeScanRunner`. |

The app bundle contains:

```text
Contents/MacOS/MenuBee
Contents/Library/Helpers/MenuBeeScanRunner
Contents/Library/Helpers/bumblebee
Contents/Library/LaunchAgents/com.moonsout.menubee.scan.plist
```

## Detailed Contract

### Shared Code

`MenuBeeShared` owns:

- defaults schema and validation;
- runtime configuration;
- application-support paths;
- run store and state store;
- NDJSON reader;
- Bumblebee binary locator;
- Bumblebee process runner;
- scan lock;
- sidecar and state metadata;
- privacy access guidance model;
- logging helpers;
- user-facing error taxonomy.

SwiftUI views and app-only Sparkle code remain outside `MenuBeeShared`.

### Bundle Identifiers

Use this identifier scheme:

```text
com.moonsout.menubee
com.moonsout.menubee.scan-runner
```

The nested Bumblebee executable is not an app bundle and does not need its own
bundle identifier, but it must be signed as nested code by the same Developer ID
Team ID.

### Signing

Sign inside out:

1. `Contents/Library/Helpers/bumblebee`
2. `Contents/Library/Helpers/MenuBeeScanRunner`
3. Sparkle frameworks and helper code through the normal Xcode/Sparkle path
4. `MenuBee.app`

All MenuBee-owned code uses Developer ID Application signing, hardened runtime,
secure timestamping, and no App Sandbox for v1.

### Full Disk Access

MenuBee must include a `PrivacyAccessService` or equivalent shared model with
these responsibilities:

- describe when Full Disk Access may be needed;
- identify common partial-scan symptoms from Bumblebee diagnostics;
- expose a UI action to open System Settings Privacy & Security;
- explain that macOS may not prompt automatically for background scans;
- tell the user that a partial or denied scan is not a clean result.

The app should attempt the most specific System Settings deep link available for
Full Disk Access. If the deep link fails, it must fall back to visible
instructions.

MenuBee does not require Full Disk Access to launch. It requires clear recovery
when paths are blocked.

### Privacy Manifest

`Resources/PrivacyInfo.xcprivacy` must be explicit before first distributable
build. At minimum it must account for:

- UserDefaults APIs;
- file timestamp or metadata APIs used for retention and sidecars;
- disk-space APIs if used for preflight;
- system boot time APIs if used for post-reboot or stale-lock behavior.

If an API category is not used, it must not be declared speculatively.

### Logging

Use unified logging with subsystem:

```text
com.moonsout.menubee
```

Required categories:

- `app`
- `settings`
- `launchagent`
- `scanrunner`
- `process`
- `persistence`
- `privacy`
- `updates`

The README or operations docs must include:

```bash
log show --predicate 'subsystem == "com.moonsout.menubee"' --last 1h
```

Logs must not contain raw NDJSON, package lockfile contents, secrets, tokens,
environment values, or complete user file contents.

## Alternatives Considered

### Source Files Added To Both App And Runner Targets

Rejected. It is simple at scaffold time but encourages divergent target
membership and subtle behavior drift.

### Embedded Framework Instead Of Swift Package

Rejected for v1. A framework is viable but adds another nested signing and
embedding artifact. A local Swift package keeps code sharing explicit and
testable.

### Sandboxed Mac App Store Build

Rejected for v1. It conflicts with broad local scanning and LaunchAgent behavior.

### Full Disk Access As Documentation Only

Rejected. FDA denial is a core recovery path, not a support-page concern.

## Consequences

- The app scaffold must be a workspace or project that can host a local Swift
  package and multiple targets cleanly.
- Signing and notarization tests must inspect nested helper paths.
- The settings and findings UI need a privacy/access recovery surface.
- The scan-runner must not depend on SwiftUI or Sparkle.

## Required Planning Doc Updates

- Phase 1 module layout must add `MenuBeeShared` and move shared files under it.
- Phase 1 must correct `Resources/LaunchAgents` to bundle
  `Contents/Library/LaunchAgents`.
- Phase 1 must add `Services/PrivacyAccessService.swift` or equivalent.
- Phase 1 must add unified logging support.
- Phase 0 signing section must include identifier scheme and helper location.

## Test Plan Updates

Add or amend tests:

- `testSharedConfigurationIsAvailableToScanRunnerTarget`
- `testLaunchAgentPlistUsesBundleProgramInsideContentsLibraryHelpers`
- `testBumblebeeBinaryLocatorResolvesContentsLibraryHelpersPath`
- `testPrivacyAccessGuidanceClassifiesPermissionDeniedDiagnostics`
- `testPartialPermissionDeniedScanDoesNotMarkClean`
- `testLoggerRedactsUserSecretsAndRawRecordContent`

Release validation must include:

- `codesign -dvvv --entitlements :-` for app, scan-runner, and Bumblebee;
- `spctl -a -vv` on the packaged app;
- verification that LaunchAgent plist is in `Contents/Library/LaunchAgents/`;
- validation that FDA guidance opens or explains the correct System Settings
  path.

## Acceptance Gate

This RFC is accepted when:

- local Swift package sharing is approved;
- bundle helper and LaunchAgent paths are approved;
- FDA recovery as first-class UI is approved;
- unified logging and privacy manifest scope are approved.

## Open Questions

The exact System Settings deep link should be verified during implementation.
Failure to deep-link does not block v1 if fallback instructions are clear.
