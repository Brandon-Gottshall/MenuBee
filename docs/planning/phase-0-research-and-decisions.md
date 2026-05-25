# MenuBee Phase 0 - Research and Decision Record

As of May 24, 2026, this project is a greenfield macOS wrapper around upstream
Bumblebee.

## 1. Library Selection

### Menu Bar Surface: `MenuBarExtra` vs `NSStatusItem`

Recommendation: use SwiftUI `MenuBarExtra` as the primary path.

`MenuBarExtra` is the right v1 default because MenuBee's menu bar item is mostly
status plus navigation: open findings, run scan, open settings, check updates,
quit. Apple positions it as a SwiftUI scene for persistent menu bar controls and
for functionality available while the app is inactive. It also supports
utility-app behavior with `LSUIElement` for no Dock icon.

Tradeoffs:

| Option | Pros | Cons |
| --- | --- | --- |
| `MenuBarExtra` | Native SwiftUI scene, simple menu/window style, aligns with macOS 13+ target, less AppKit glue. | Less control over status item behavior, activation edge cases, harder custom popover/window lifecycle. |
| `NSStatusItem` | Maximum control over menu item, popover anchoring, event handling, dynamic icon behavior. | AppKit-first complexity, more lifecycle glue, more code before product value. |

Decision detail: keep the menu itself small. Findings belong in a SwiftUI
findings window, not inside a crowded menu bar popover.

### Settings Surface: SwiftUI `Settings` Scene vs Custom `NSWindow`

Recommendation: use SwiftUI `Settings` scene, with a narrow AppKit activation
shim only if needed.

Apple's `Settings` scene automatically wires the macOS Settings menu item and
keyboard shortcut, and Apple's examples bind controls to `UserDefaults` via
`@AppStorage`.

Tradeoffs:

| Option | Pros | Cons |
| --- | --- | --- |
| SwiftUI `Settings` | Native app behavior, less window code, works with settings tabs/forms, good for managed preference UI. | Menu-bar-only apps can have activation quirks; some `SettingsLink` behavior may need testing. |
| Custom `NSWindow` | Full lifecycle and activation control. | More AppKit, easier to drift from native Settings behavior, duplicates platform affordances. |

Decision detail: settings views must not own defaults directly. They bind
through a configuration layer backed by
`UserDefaults(suiteName: "com.moonsout.menubee")`, so managed or forced keys can
disable controls and show their source.

### Scheduling: `SMAppService` vs Manual `~/Library/LaunchAgents` Plist

Recommendation: use `SMAppService` with a bundled LaunchAgent helper as the
primary path.

Apple's current guidance says `SMAppService` registers and controls Login Items,
LaunchAgents, and LaunchDaemons in macOS 13+, replacing manual LaunchAgent plist
installation for those use cases.

Tradeoffs:

| Option | Pros | Cons |
| --- | --- | --- |
| `SMAppService.agent(plistName:)` | Modern, bundled, signed, unregisterable, aligned with macOS 13+, avoids writing mutable plists into user LaunchAgents. | LaunchAgent plist is static inside the signed app bundle, so exact user-configured wall-clock schedules require design care. |
| Manual plist install | Can generate `StartCalendarInterval` exactly from user settings. | More filesystem mutation, more update/uninstall cleanup, more permissions and signing edge cases, less modern. |

Decision detail: because all settings must live in `NSUserDefaults`, the
LaunchAgent should invoke a signed scan runner on a fixed safe cadence, and the
runner should decide whether a daily scan is due from managed defaults plus
last-run state. This preserves the invariant that launchd invokes scanning and
survives GUI quit, while keeping schedule settings manageable. Exact
calendar-only scheduling is an open prototyping question.

### Distribution: Sparkle vs Mac App Store

Recommendation: direct Developer ID distribution with Sparkle updates. Do not
target the Mac App Store for v1.

MenuBee wraps a broad local scanner, embeds a command-line tool, needs
LaunchAgent behavior, and must read developer-machine metadata across user
paths. The Mac App Store requires App Sandbox, and sandboxing would materially
constrain scanning behavior.

Sparkle is the better fit for a notarized OSS app distributed outside the store.
Sparkle 2 supports Developer ID signed apps, EdDSA-signed update archives,
appcasts, and SwiftUI programmatic setup.

## 2. Minimum macOS Target

Recommendation: macOS 13 Ventura minimum.

Justification:

- `MenuBarExtra` is a macOS 13+ SwiftUI scene.
- `SMAppService` LaunchAgent registration is macOS 13+.
- Sparkle 2 supports older macOS versions, but the app's selected platform APIs
  set the real floor.
- Supporting macOS 12 would force `NSStatusItem` and manual LaunchAgent
  installation, increasing complexity for little v1 benefit.

Build architecture should be universal: `arm64` and `x86_64`.

## 3. Subprocess Invocation Strategy

Recommendation: the GUI does not run Bumblebee directly on a timer. A signed
LaunchAgent-owned scan runner invokes the vendored Bumblebee binary using
Foundation `Process`.

Flow:

1. GUI registers or unregisters the LaunchAgent via `SMAppService`.
2. LaunchAgent invokes a signed MenuBee scan runner.
3. Scan runner reads `com.moonsout.menubee` defaults.
4. Scan runner decides whether a scan is due.
5. Scan runner launches bundled `bumblebee` with `Process`.
6. Raw NDJSON stdout is written to a temporary file, then atomically renamed to
   `runs/<run_id>.ndjson`.
7. stderr diagnostics are persisted separately, still raw, for example
   `runs/<run_id>.stderr.ndjson`.
8. GUI reads persisted runs; it does not invoke scheduled scans.

Process details:

- Use `Process.executableURL`, explicit arguments, explicit environment, and
  file/pipe handles for stdout/stderr.
- Avoid pipe deadlocks by continuously draining stderr or writing it directly to
  a file.
- Use Bumblebee stdout/file output as the canonical NDJSON source. Upstream
  records are one NDJSON object per line, diagnostics go to stderr, and each run
  ends with `scan_summary`.
- On timeout, send SIGTERM first. After a grace period, escalate to SIGKILL.
- The scan runner should handle its own SIGTERM from launchd and terminate the
  child process cleanly.

Sandbox implications:

- v1 should be unsandboxed, Developer ID signed, and notarized.
- TCC-protected locations may still fail without user or MDM-granted access.
  Those failures should remain visible as Bumblebee diagnostics and MenuBee
  recovery UI.
- If a future Mac App Store build is ever explored, it should be treated as a
  separate product constraint, not a toggle.

## 4. Build and Vendoring Strategy

Recommendation: vendor upstream as a git subtree and build Bumblebee from source
in MenuBee CI.

Repository layout invariant:

- Upstream: `vendor/bumblebee/`
- Wrapper: `MenuBee/`

Bumblebee facts verified during kickoff:

- Upstream is Apache 2.0.
- Current latest GitHub release at planning time was `v0.1.1`, published
  May 22, 2026.
- It is Go-only, Go 1.25+, zero non-stdlib dependencies.
- It emits NDJSON and is a one-shot scanner; cadence is runner-owned.

Primary build path:

- CI builds Bumblebee from the vendored subtree, not from upstream release
  assets.
- Build darwin/arm64 and darwin/amd64 with version stamping, then combine into
  one universal `bumblebee` binary.
- Run upstream `go test ./...` and `bumblebee selftest` in CI.
- Embed the resulting binary in the app bundle and sign it as nested code.
- Include upstream `LICENSE` and attribution in the app's license surface.

Why not consume prebuilt upstream release binaries:

- Release assets are arch-specific.
- Building from the subtree ties the shipped binary to audited source in the
  repo.
- It gives reproducible version stamping and consistent signing.

Subtree maintenance:

- Document a sync recipe in repo docs during Phase 1.
- Treat local patches to `vendor/bumblebee` as exceptional and documented.
- Prefer upstream PRs for scanner changes; wrapper behavior belongs in
  `MenuBee/`.

## 5. Code Signing and Notarization Plan

Recommendation: Developer ID Application signing, hardened runtime, notarized
DMG or ZIP, Sparkle archive signing.

Apple notarization requirements include Developer ID signing, hardened runtime,
secure timestamping, valid signatures for all executables, no
`get-task-allow`, and `notarytool` rather than deprecated `altool`.

Signing order:

1. Sign `bumblebee` universal binary.
2. Sign scan runner/helper executables.
3. Sign Sparkle framework and nested XPC/helper tools through Xcode
   archive/export when possible.
4. Sign the main app bundle last.
5. Notarize final distributable.
6. Staple ticket.
7. Validate with Gatekeeper tooling before release.

Entitlements:

| Target | Entitlements |
| --- | --- |
| Main app | Hardened runtime. No App Sandbox for v1. No runtime exceptions by default. |
| Scan runner | Hardened runtime. No sandbox. No network entitlement. |
| Bumblebee binary | Hardened runtime code signature. No entitlements unless upstream requires none. |
| Sparkle | Use Sparkle's recommended signing/export path. Debug-only library-validation workaround only if local development requires it. |

## 6. Sparkle Setup

Recommendation: Sparkle 2 via Swift Package Manager, standard updater
controller, signed appcast, stable channel only for v1.

Setup:

- Add Sparkle package.
- Use `SPUStandardUpdaterController` programmatically from SwiftUI.
- Add a "Check for Updates..." action in the app/menu bar menu.
- Use `SUFeedURL` and `SUPublicEDKey` in `Info.plist`.
- Generate EdDSA key once with Sparkle tooling; keep private key in release
  signing keychain or offline release secrets, never on the appcast host.
- Generate appcast with Sparkle `generate_appcast`.
- Host appcast over HTTPS.

Hosting recommendation:

- Appcast: GitHub Pages or a custom static HTTPS domain.
- Archives: GitHub Releases, referenced by the appcast.
- Enable signed feed once Sparkle version is pinned to a release supporting the
  desired signed-feed behavior.

Update policy:

- Automatic checks on, using Sparkle defaults.
- Manual check available.
- No anonymous stats.
- No custom updater UI in v1.
- App updates are the catalog update mechanism for bundled Bumblebee threat
  intel.

## 7. Persistence Shape

Recommendation: append-only raw run storage plus rebuildable derived indexes.
Never rewrite Bumblebee NDJSON.

Base directory:

`~/Library/Application Support/MenuBee/`

Shape:

| Path | Purpose | Canonical? |
| --- | --- | --- |
| `runs/<run_id>.ndjson` | Raw Bumblebee stdout/file output, byte-preserved. | Yes |
| `runs/<run_id>.stderr.ndjson` | Raw stderr diagnostics, if any. | Evidence, not primary scan output |
| `runs/<run_id>.meta.json` | Wrapper-created sidecar: start/end time, exit status, timeout flag, binary version, byte counts. | Rebuildable |
| `state/last-run.json` | Pointer to last attempted and last complete run. | Rebuildable |
| `cache/index.sqlite` or `cache/index.json` | Derived summary/findings index for UI speed. | Rebuildable |
| `locks/scan.lock` | Prevent overlapping scans. | Ephemeral |

Invariant:

- `runs/<run_id>.ndjson` is the source of truth.
- The view layer parses raw NDJSON and may use a rebuildable cache.
- No transformed "MenuBee finding format" becomes canonical.
- Deleting `cache/` must not lose user evidence.

Retention:

- Default: keep 30 days or 60 runs, whichever retains more recent useful
  history.
- Always retain the latest complete run and latest failed run even if older than
  the limit.
- Delete whole run file groups only; never compact or rewrite an NDJSON file.
- Retention is managed through defaults and can be forced by MDM.

## 8. Managed Configuration Schema Sketch

Domain: `com.moonsout.menubee`

All settings are read through a configuration layer, not directly from SwiftUI
views. The layer must detect forced values using
`UserDefaults.objectIsForced(forKey:)`, validate them, and expose disabled UI
state for managed keys.

| Key | Type | Default | Validation |
| --- | --- | --- | --- |
| `scan.enabled` | Bool | `true` | Boolean only |
| `scan.schedule.hour` | Int | `9` | `0...23` |
| `scan.schedule.minute` | Int | `0` | `0...59` |
| `scan.schedule.jitterMinutes` | Int | `15` | `0...360` |
| `scan.profiles` | Array[String] | `["baseline"]` | `baseline`, `project`, `deep` only |
| `scan.projectRoots` | Array[String] | `[]` | Absolute or `~` paths; no bare home for baseline/project |
| `scan.deepRoots` | Array[String] | `[]` | Required if `deep` selected |
| `scan.ecosystems` | Array[String] | `[]` | Empty means all; otherwise known Bumblebee ecosystems |
| `scan.maxDurationSeconds` | Int | `600` | `60...86400` |
| `scan.findingsOnly` | Bool | `false` | Requires an exposure catalog |
| `catalog.mode` | String | `bundled` | `bundled`, `custom`, `none` |
| `catalog.customPath` | String | `""` | Required when mode is `custom`; file or directory |
| `retention.days` | Int | `30` | `1...3650` |
| `retention.maxRuns` | Int | `60` | `1...10000` |
| `launchAgent.enabled` | Bool | `true` | Boolean only |
| `ui.showNotifications` | Bool | `true` | Boolean only |
| `ui.showPackageInventory` | Bool | `false` | Boolean only |

Reserved future uploader fields, default inert:

| Key | Type | Default | v1 behavior |
| --- | --- | --- | --- |
| `upload.enabled` | Bool | `false` | Ignored except validation |
| `upload.endpointURL` | String | `""` | Reserved, no requests made |
| `upload.authMode` | String | `none` | Reserved |
| `upload.authTokenKeychainService` | String | `""` | Reserved |
| `upload.httpGzip` | Bool | `true` | Reserved |
| `upload.batchSize` | Int | `500` | Reserved |

Scan and upload remain separate concerns. The scan runner writes local NDJSON. No
v1 code uploads or authenticates.

## 9. Open Questions Requiring Prototype or Approval

1. `SMAppService` schedule precision: confirm whether fixed-cadence LaunchAgent
   plus due-checking is acceptable, or whether exact wall-clock launch requires
   generated manual plists.
2. Menu bar icon state: verify `MenuBarExtra` updates reliably for scanning,
   findings, clean, and error states without AppKit fallback.
3. Settings activation: verify `Settings` scene opens predictably from a
   menu-bar-only `LSUIElement` app.
4. TCC behavior: test clean macOS accounts to see which useful Bumblebee roots
   fail without Full Disk Access.
5. Run filename invariant: define fallback naming for runs that fail before
   emitting any parseable `run_id`.
6. Catalog default: confirm bundled upstream `threat_intel` as the default
   exposure catalog, updated by app releases.
7. Sparkle hosting: choose final appcast URL and key custody process.
8. Multi-user Macs: v1 should be per-user LaunchAgent only; all-users/root
   scanning would be a separate privileged-helper design.
9. Findings UI scope: decide whether v1 shows only findings by default or also
   package inventory behind an advanced setting.

