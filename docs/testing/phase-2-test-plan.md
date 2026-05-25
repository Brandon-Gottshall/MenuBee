# MenuBee Phase 2 - Traditional and WF Test Plan

No test code has been written. Phase 3 must create these tests first, verify
they fail for the intended reason, then add only the minimal stubs needed to
compile.

## Traditional XCTest Plan

Test targets:

- `MenuBeeTests`: pure unit tests with temp directories, fake clocks, fake
  defaults, fake services.
- `MenuBeeIntegrationTests`: macOS-only integration tests that touch `Process`,
  fixture executables, filesystem locking, and optionally a built vendored
  Bumblebee binary.

### `Configuration/MenuBeeDefaultsTests.swift`

- `testEmptyDefaultsProduceDocumentedDefaults`: asserts an empty defaults suite
  resolves every documented key to the Phase 0 default.
- `testInvalidScheduleValuesFallBackAndReportValidationIssue`: asserts invalid
  hour/minute/jitter values fall back and emit validation issues.
- `testManagedForcedKeysExposeReadOnlyState`: asserts forced keys are surfaced as
  managed/read-only config fields.
- `testReservedUploadKeysValidateButRemainInert`: asserts upload keys validate
  but do not appear in scan arguments or scan state.

Non-targets: does not install real `.mobileconfig`; does not test SwiftUI
controls.

### `Configuration/MenuBeeConfigurationTests.swift`

- `testBuildsBumblebeeArgumentsFromScanProfiles`: asserts scan profiles, roots,
  ecosystems, and catalog mode produce the expected Bumblebee arguments.
- `testCustomCatalogRequiresReadablePath`: asserts unreadable custom catalog
  config is rejected before scan start.
- `testUploadSettingsNeverAffectScanArguments`: asserts endpoint/auth fields
  have no effect on local scan invocation.
- `testProjectRootsNormalizeTildeWithoutRewritingStoredValue`: asserts runtime
  paths expand `~`, while stored defaults remain unchanged.

Non-targets: does not validate upstream scanner semantics.

### `Persistence/ApplicationSupportPathsTests.swift`

- `testCreatesExpectedDirectoryShapeUnderInjectedBaseDirectory`: asserts `runs`,
  `state`, `cache`, and `locks` are created under the injected base.
- `testRunPathsStayInsideRunsDirectory`: asserts run IDs cannot escape `runs/`.
- `testTemporaryRunFileUsesSameDirectoryForAtomicRename`: asserts temp output and
  final NDJSON path share the same parent directory.

Non-targets: does not write into real `~/Library/Application Support`.

### `Persistence/NDJSONReaderTests.swift`

- `testReadsOneJsonObjectPerLine`: asserts valid NDJSON yields one decoded
  record per line.
- `testPreservesRawLineBytesForRoundTrip`: asserts emitted raw bytes exactly
  match input line bytes.
- `testReportsMalformedLineWithLineNumber`: asserts malformed JSON returns the
  failing line number and raw text.
- `testFindsScanSummaryWithoutReorderingRecords`: asserts `scan_summary` is
  detected while original order is preserved.

Non-targets: does not transform NDJSON into a MenuBee-owned schema.

### `Persistence/RunStoreTests.swift`

- `testListsRunsFromRawFilesAndSidecars`: asserts run listing joins `.ndjson`
  files with matching sidecars.
- `testLatestCompleteRunIgnoresFailedPartialRun`: asserts latest complete
  excludes failed/partial sidecars.
- `testRetentionDeletesWholeRunGroupsOnly`: asserts retention deletes complete
  file groups, never individual raw lines.
- `testCacheCanBeRebuiltFromRawRuns`: asserts deleting cache and rebuilding
  produces equivalent summaries.
- `testRawRunBytesAreNeverModified`: asserts raw `.ndjson` bytes are identical
  before and after listing, parsing, indexing, and retention checks.

Non-targets: does not test visual ordering in the UI.

### `Services/BumblebeeBinaryLocatorTests.swift`

- `testFindsExecutableInInjectedBundlePath`: asserts an executable bundled
  scanner path is returned.
- `testMissingBinaryReturnsActionableError`: asserts missing scanner returns a
  user-actionable missing-binary error.
- `testNonExecutableBinaryIsRejected`: asserts a present but non-executable
  scanner is rejected.

Non-targets: codesign verification is release validation, not a unit assertion.

### `Services/BumblebeeProcessRunnerTests.swift`

- `testSuccessfulFixtureRunPersistsStdoutAsNdjson`: asserts fixture stdout is
  written byte-for-byte to `<run_id>.ndjson`.
- `testStderrIsCapturedSeparately`: asserts stderr is written to a separate
  diagnostic file.
- `testNonZeroExitStillPreservesRawOutput`: asserts nonzero exits preserve
  stdout and mark sidecar failure.
- `testTimeoutTerminatesChildAndMarksSidecar`: asserts timeout sends termination
  and records timeout state.
- `testLargeStdoutAndStderrDoNotDeadlock`: asserts concurrent large
  stdout/stderr streams complete without blocking.

Non-targets: default test uses a fixture executable, not real Bumblebee.

### `Services/ScanCoordinatorTests.swift`

- `testManualScanBypassesDueCheck`: asserts manual scans run even when scheduled
  scan is not due.
- `testScheduledScanSkipsWhenNotDue`: asserts scheduled scans skip without
  invoking the runner.
- `testLockPreventsOverlappingScans`: asserts a second scan attempt fails
  visibly while lock is held.
- `testFailedScanDoesNotMarkClean`: asserts failed scans never produce clean
  status.
- `testScanCoordinatorNeverReadsUploadEndpoint`: asserts scan coordination does
  not access reserved upload config.

Non-targets: does not test launchd itself.

### `Services/LaunchAgentServiceTests.swift`

- `testMapsRegisteredStatus`: asserts fake `SMAppService` status maps to
  MenuBee status.
- `testRegisterSurfacesSMAppServiceError`: asserts registration errors are
  surfaced unchanged enough for UI messaging.
- `testUnregisterSurfacesSMAppServiceError`: asserts unregister errors are
  surfaced.
- `testDisabledScheduleDoesNotRegisterAgent`: asserts disabled schedule prevents
  registration attempts.

Non-targets: uses protocol wrapper/fake `SMAppService`; no real system
registration in unit tests.

### `Services/SparkleUpdaterServiceTests.swift`

- `testManualCheckDelegatesToUpdater`: asserts manual check calls the Sparkle
  updater wrapper.
- `testCanShowAutomaticUpdatePreference`: asserts automatic-update preference is
  readable for settings UI.
- `testUpdaterUnavailableReturnsNonFatalState`: asserts missing updater state
  disables update UI without crashing.

Non-targets: does not fetch appcasts or test Sparkle internals.

### `Models/RunRecordTests.swift`

- `testStatusForCleanFindingAndErrorRuns`: asserts raw/sidecar inputs derive
  clean, findings, and error states correctly.
- `testLastScanTextUsesSidecarTimes`: asserts display time comes from sidecar
  start/end timestamps.
- `testFindingSummaryIncludesPackagePathAndRecommendationFieldsWhenPresent`:
  asserts visible summary includes compromised package, path, and next action
  when present.

Non-targets: does not assert final copywriting.

### `Support/PathDisplayTests.swift`

- `testHomeRelativeDisplayDoesNotMutateStoredPath`: asserts display can
  abbreviate home while stored path remains absolute.
- `testUnknownPathsRemainAbsolute`: asserts non-home paths are displayed as
  absolute.
- `testLongPathsAreMiddleTruncatedForMenus`: asserts long menu paths are
  truncated in the middle.

Non-targets: does not test SwiftUI line wrapping.

## Integration Boundaries

`BumblebeeProcessRunner` gets two layers:

1. Default integration fixture
   - A tiny test executable/script emits deterministic NDJSON, stderr, sleeps
     for timeout tests, and exits with controlled status.
   - This verifies MenuBee's process, streaming, timeout, and persistence
     behavior.

2. Real Bumblebee smoke integration
   - Once `vendor/bumblebee/` exists and `Scripts/build_bumblebee.sh` works, CI
     runs upstream `go test ./...`, `bumblebee selftest`, and one MenuBee
     integration test against the built binary.
   - This validates packaging compatibility but does not replace fixture tests.

`LaunchAgentService` unit tests fake `SMAppService`. A later manual/release
validation registers the real bundled LaunchAgent because XCTest should not
mutate the developer's login items by default.

## Coverage Targets

- Configuration, persistence, NDJSON parsing, and run status derivation: high
  coverage, roughly 90%+ meaningful branch coverage.
- Process runner and scan coordinator: cover success, failure, timeout, lock,
  and stderr/stdout behavior. Percentage is less important than scenario
  coverage.
- SwiftUI views, Sparkle internals, Apple `SMAppService`, code signing,
  notarization, and upstream Bumblebee scanner logic are not coverage targets.
  They are covered by WF, release validation, or upstream tests.

## WF Test Plan

WF uses the real built `.app`, native macOS UI inspection/screenshots, and
visible product behavior only. No repo context, source names, hidden scene IDs,
or implementation hints. Antechamber is not applicable because this is not an
authenticated browser-only surface.

Artifacts to create in Phase 3:

- `.wf-runs/menubee-v1/wf-spec.yaml`
- `.wf-runs/menubee-v1/persona.md`
- `.wf-runs/menubee-v1/agent-prompt.md`
- `.wf-runs/menubee-v1/fixtures/` containing a harmless test project, a valid
  exposure catalog, a malformed catalog, and an unreadable-path fixture when
  feasible.

Persona: a Mac developer/security-conscious user who installed MenuBee to check
local projects for exposed packages. They know the app name and have the
provided fixture folder, but they do not know the codebase.

### WF Checklist

| Category | Critical checklist item | Pass standard |
| --- | --- | --- |
| Entry | Launch the `.app` from a clean install and discover the menu bar item. | User can identify MenuBee from the menu bar without source hints. |
| Routing | Navigate from icon to findings, settings, update/check menu, and back out. | All primary surfaces are discoverable and have clear return/close behavior. |
| Task Progression | Configure a first scan using the provided project fixture and valid catalog, then trigger it. | User can start a scan without knowing hidden paths or command-line flags. |
| Recovery: failed scan | Cause a visible failed scan using invalid input or failed fixture. | Error is visible, specific, and offers a next action. |
| Recovery: missing binary | Launch a build with the scanner intentionally absent. | App clearly reports scanner missing and does not claim "clean." |
| Recovery: permission denial | Scan an unreadable/protected fixture path. | App distinguishes partial/permission failure from clean result. |
| Recovery: malformed catalog | Select malformed catalog fixture. | App rejects or reports malformed catalog with visible recovery. |
| State | Observe icon/status while scanning, after findings, after clean run, and after error. | Menu bar state matches actual run state without opening the window. |
| Persistence | Configure settings, run scan, quit/relaunch. | Settings, run history, last-scan time, and selected run survive relaunch. |
| Persistence: reboot | With LaunchAgent enabled, quit GUI, perform one actual macOS reboot during release-candidate WF, then verify scheduled/due scan behavior. | Scan can occur without GUI running; state is visible after relaunch. |
| Completion | Discover that today's scan produced findings. | User can find new findings from normal app entry without being told where to click. |
| Interpretation | Open one finding and explain what is compromised, where it is, and what to do next. | Finding detail is understandable from visible text alone. |

### Reboot Gate

Final release-candidate WF must include one actual macOS reboot with the GUI quit
and LaunchAgent enabled. A launchd unload/reload simulation is allowed during
development, but it does not satisfy the final WF persistence gate.

## WF Evidence Format

Each run reports:

- checklist item and outcome: `pass`, `partial`, or `fail`
- visible path taken
- exact user-facing text or state that mattered
- confusion, hesitation, or dead ends
- screenshots when state changes or ambiguity appears
- issue class: UX/discoverability, workflow logic, state/persistence,
  backend/runtime bug
- severity: `P0` workflow blocked, `P1` likely user failure, `P2` major
  recoverable friction, `P3` polish

