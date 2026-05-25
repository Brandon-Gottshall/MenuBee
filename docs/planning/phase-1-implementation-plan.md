# MenuBee Phase 1 - Implementation Plan

This is the file-level build plan for MenuBee. It intentionally contains no
production code.

## Module Layout

All wrapper code lives under `MenuBee/`.

| Path | Role |
| --- | --- |
| `MenuBeeApp.swift` | App entry point, scenes, command wiring, Sparkle controller ownership. |
| `App/MenuBeeAppDelegate.swift` | Minimal AppKit activation behavior for menu-bar/settings/window edge cases. |
| `Models/RunRecord.swift` | Parsed run metadata, run IDs, run status, finding summaries. |
| `Models/BumblebeeRecord.swift` | Lossless typed wrappers around upstream NDJSON records. |
| `Models/MenuBeeError.swift` | User-facing and internal error taxonomy. |
| `Configuration/MenuBeeDefaults.swift` | All defaults keys, defaults suite, validation, managed-key detection. |
| `Configuration/MenuBeeConfiguration.swift` | Validated runtime config consumed by services and views. |
| `Persistence/ApplicationSupportPaths.swift` | Directory layout under `~/Library/Application Support/MenuBee/`. |
| `Persistence/RunStore.swift` | Enumerates raw runs, sidecars, retention, derived summary reads. |
| `Persistence/NDJSONReader.swift` | Streaming parser for raw Bumblebee NDJSON without transformation. |
| `Services/BumblebeeBinaryLocator.swift` | Resolves bundled scanner path and validates executable/signature presence. |
| `Services/BumblebeeProcessRunner.swift` | `Process` wrapper for manual/on-demand scans. |
| `Services/ScanCoordinator.swift` | Single-scan locking, due checks, status updates, result recording. |
| `Services/LaunchAgentService.swift` | `SMAppService` registration/status for bundled LaunchAgent. |
| `Services/SparkleUpdaterService.swift` | SwiftUI-friendly wrapper around Sparkle update checks. |
| `ScanRunner/MenuBeeScanRunner.swift` | LaunchAgent-invoked helper executable; reads defaults and invokes scanner. |
| `Views/MenuBar/MenuBarStatusView.swift` | MenuBarExtra content and actions. |
| `Views/Findings/FindingsWindow.swift` | Main findings/history window. |
| `Views/Findings/FindingDetailView.swift` | Single finding interpretation surface. |
| `Views/Settings/SettingsView.swift` | Settings tabs; no hardcoded defaults. |
| `Views/Settings/*SettingsPane.swift` | Scan, catalog, retention, update panes. |
| `Support/DateFormatting.swift` | Stable date/display helpers. |
| `Support/PathDisplay.swift` | Home-relative path display without mutating stored paths. |
| `Resources/LaunchAgents/com.moonsout.menubee.scan.plist` | Bundled LaunchAgent definition. |
| `Resources/PrivacyInfo.xcprivacy` | Required privacy manifest declarations. |
| `Resources/Licenses/bumblebee-LICENSE.txt` | Upstream license attribution. |
| `Scripts/build_bumblebee.sh` | Builds universal vendored Bumblebee binary for app embedding. |
| `Scripts/package_release.sh` | Archive/sign/notarize/package/appcast helper. |
| `docs/vendor-bumblebee.md` | Subtree add/pull/update policy. |
| `vendor/bumblebee/` | Upstream git subtree only. |

## Build Sequence

1. Project scaffold and targets
   - Create Xcode project/app target, scan-runner target, test target, Sparkle
     dependency, bundle IDs, and entitlements placeholders.
   - This must exist before tests and signing can be meaningful.

2. Configuration layer
   - Build defaults keys, validation, managed-preference detection, and runtime
     config objects first.
   - Every other layer depends on this.
   - Views must never invent defaults.

3. Persistence layer
   - Implement application-support paths, raw run discovery, sidecar handling,
     retention policy, and NDJSON streaming parse.
   - This comes before UI so the UI can be fed from real persisted run shape.

4. Bumblebee vendoring/build
   - Add subtree documentation and build script that compiles universal
     Bumblebee from `vendor/bumblebee`.
   - This is needed before subprocess integration and packaging.

5. Subprocess runner
   - Implement binary resolution, process invocation, stdout/stderr capture,
     timeout handling, atomic run persistence, and exit-state sidecars.

6. Scan coordinator and LaunchAgent
   - Add scan lock, due-check logic, `SMAppService` registration, bundled
     LaunchAgent plist, and scan-runner executable.
   - This satisfies the invariant that launchd invokes scans independent of GUI
     lifetime.

7. SwiftUI app shell
   - Add `MenuBarExtra`, findings window, settings scene, app commands, and
     activation behavior.

8. Findings and settings UI
   - Build the user-facing workflows: open findings, inspect finding, configure
     scan/catalog/retention, register schedule, trigger manual scan.

9. Sparkle and release packaging
   - Wire `SPUStandardUpdaterController`, appcast keys, release package script,
     signing/notarization validation, license inclusion.

10. WF hardening pass
    - Fix discoverability, recovery, state, and persistence issues found by the
      low-context WF run.

## Dependency Graph

`MenuBeeDefaults` -> `MenuBeeConfiguration` -> `ScanCoordinator` ->
`LaunchAgentService` / `BumblebeeProcessRunner`

`ApplicationSupportPaths` -> `RunStore` -> `FindingsWindow` /
`MenuBarStatusView`

`NDJSONReader` -> `RunStore` -> `FindingDetailView`

`BumblebeeBinaryLocator` -> `BumblebeeProcessRunner` -> `ScanCoordinator` ->
`MenuBeeScanRunner`

`SparkleUpdaterService` -> app commands / menu bar menu / settings update pane

## Public vs Internal Surfaces

Public to SwiftUI:

- `MenuBeeConfiguration`
- `RunStore`
- `RunRecord`
- `ScanCoordinator`
- `LaunchAgentService`
- `SparkleUpdaterService`

Internal service/model surfaces:

- raw `BumblebeeRecord` parsing details
- process pipes, timeouts, termination handling
- launch-agent plist names and `SMAppService` mechanics
- filesystem locking
- sidecar metadata format
- retention deletion mechanics
- vendored binary location details

Rule: SwiftUI can request actions and observe state, but it cannot build scanner
arguments, touch raw file paths directly, or decide defaults.

## Component Risks

| Component | Risk | Mitigation |
| --- | --- | --- |
| `MenuBarExtra` | Status/menu updates or settings activation are flaky in menu-bar-only mode. | Keep AppKit delegate shim isolated; fall back to `NSStatusItem` only if WF proves necessary. |
| `SMAppService` | Static bundled plist may not support exact user-edited schedule. | Fixed launchd cadence plus due-checking in scan runner; prototype exact scheduling before changing approach. |
| Scan runner | GUI quit/reboot state can diverge from actual scan status. | File lock plus sidecar state; UI reads persisted state only. |
| NDJSON parsing | Accidental transformation breaks round-trippability. | Store raw bytes as canonical; parser emits views over raw decoded JSON. |
| Permissions/TCC | Scanner may not read expected roots. | Preserve diagnostics, show clear recovery, never silently mark clean on partial/error runs. |
| Signing/notarization | Nested Bumblebee or Sparkle helpers fail notarization. | Sign nested executables first; validate with `codesign`, `spctl`, `notarytool`, `stapler`. |
| Managed defaults | UI lets user edit forced MDM values. | Central forced-key API; disabled controls with managed-state display. |
| Future upload fields | v1 accidentally couples scan to remote behavior. | Reserved keys only; no uploader module or network code in v1. |

## Commit/Work Units For Build Phases

1. Scaffold app, targets, bundle IDs, minimal app launch.
2. Add configuration models and tests.
3. Add persistence paths, run store, NDJSON reader, tests.
4. Add Bumblebee subtree docs/build script.
5. Add subprocess runner and integration tests.
6. Add scan coordinator and scan runner.
7. Add LaunchAgent registration and status.
8. Add menu bar and findings UI.
9. Add settings UI.
10. Add Sparkle and packaging/notarization scripts.
11. Add WF harness fixes and release-readiness validation.

## Phase Boundaries

- Phase 2 creates the test plan only.
- Phase 3 creates failing tests, WF harness files, and only minimum compile
  stubs.
- Phase 4 implements production behavior against the red tests and WF checklist.

