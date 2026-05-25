# RFC 0003: Run Persistence And NDJSON Contract

Status: proposed
Date: 2026-05-25
Phase: mid-planning, blocks Phase 3
Related:
- `docs/planning/phase-0-research-and-decisions.md`
- `docs/planning/phase-1-implementation-plan.md`
- `docs/testing/phase-2-test-plan.md`
- `vendor/bumblebee/docs/transport.md`
- `vendor/bumblebee/docs/state-model.md`
- `vendor/bumblebee/cmd/bumblebee/main.go`

## Summary

MenuBee stores Bumblebee output as raw, byte-preserved NDJSON. The wrapper mints
a wrapper run ID before launching Bumblebee and uses that ID for filenames.
Upstream `run_id` values remain inside raw NDJSON and are indexed as metadata,
but filenames do not depend on discovering the upstream ID.

For v1, MenuBee invokes Bumblebee with `--output file --output-file <temp>` and
atomically moves that file into `runs/<wrapper_run_id>.ndjson` after process
completion. The derived cache is JSON, not SQLite. Locks are PID-backed and
stale locks from dead PIDs are reclaimed.

## Context

The original plan used `runs/<run_id>.ndjson` but did not define whether
`run_id` is minted by MenuBee or learned from Bumblebee. Bumblebee emits its own
`run_id` in records, so the wrapper cannot safely name the final run file from
that value until output exists. Waiting to learn it would complicate failure
handling and partial-output cases.

Bumblebee supports writing NDJSON directly to a file with `--output file` and
`--output-file`. Using that path avoids stdout pipe pressure and preserves raw
wire format with fewer moving parts.

## Decision

MenuBee defines a separate wrapper run ID:

```text
menubee-YYYYMMDDTHHMMSSZ-<short-random>
```

The wrapper run ID names all wrapper-owned files:

```text
runs/<wrapper_run_id>.ndjson
runs/<wrapper_run_id>.stderr.ndjson
runs/<wrapper_run_id>.meta.json
```

Bumblebee's upstream `run_id` remains untouched in the NDJSON records. If one or
more upstream run IDs are observed in the file, they are recorded in the sidecar
and derived cache.

## Detailed Contract

### Raw Output Path

The process runner creates temp paths in the same directory as the final file:

```text
runs/.<wrapper_run_id>.ndjson.tmp
runs/.<wrapper_run_id>.stderr.tmp
runs/.<wrapper_run_id>.meta.tmp
```

It invokes Bumblebee with:

```text
bumblebee scan --output file --output-file <tmp_ndjson> ...
```

stderr is captured separately by the wrapper. On process exit, the runner writes
the sidecar and atomically renames complete temp files into place.

If Bumblebee exits nonzero or times out, MenuBee still preserves any temp NDJSON
bytes that were produced and marks the sidecar as failed or timed out.

### Sidecar Shape

`runs/<wrapper_run_id>.meta.json` is wrapper-owned and may evolve. v1 fields:

```json
{
  "schema_version": 1,
  "wrapper_run_id": "menubee-20260525T130000Z-a1b2c3d4",
  "upstream_run_ids": ["..."],
  "profile": "baseline",
  "started_at": "2026-05-25T13:00:00Z",
  "ended_at": "2026-05-25T13:00:04Z",
  "exit_code": 0,
  "termination_reason": "exit",
  "timed_out": false,
  "status": "complete",
  "bumblebee_version": "0.1.1",
  "ndjson_bytes": 12345,
  "stderr_bytes": 0,
  "schedule_key": "manual"
}
```

The sidecar is not canonical scan data. It is operational metadata.

### Cache Format

Use JSON for v1:

```text
cache/index.json
```

Rationale: v1 retention keeps a bounded number of runs, and JSON avoids schema
migration work before it is justified. The cache is derived and may be deleted
at any time.

### Retention Semantics

Default retention keeps a run if it is either:

- one of the latest 60 run groups; or
- within the last 30 days.

Always retain:

- the latest complete run;
- the latest failed run;
- any currently in-progress run group.

Retention deletes whole run groups only. It never rewrites or compacts raw
NDJSON.

### Lock Semantics

Use `locks/scan.lock` with JSON content:

```json
{
  "pid": 12345,
  "wrapper_run_id": "menubee-...",
  "created_at": "2026-05-25T13:00:00Z",
  "process_name": "MenuBeeScanRunner"
}
```

To acquire the lock:

1. atomically create the lock file;
2. if the file already exists, read the PID;
3. if the PID is alive and appears to be MenuBee-owned, report `already_running`;
4. if the PID is dead, rename the stale lock to diagnostic evidence and acquire
   a fresh lock;
5. if PID ownership cannot be determined, fail closed with a visible
   `lock_ambiguous` error.

### SIGTERM Handling

When the scan-runner receives SIGTERM from launchd or shutdown:

- forward SIGTERM to Bumblebee if it is running;
- wait a short grace period;
- write a sidecar with `termination_reason: "signal"`;
- preserve any raw NDJSON already written.

### Cross-Process GUI Updates

The scan-runner writes or updates `state/last-run.json` after each terminal
state. The GUI observes state changes through file-system observation on
`state/last-run.json` and `runs/`.

The GUI may also refresh on:

- menu bar open;
- app foreground;
- settings close;
- manual scan completion callback.

Distributed notifications are deferred. File observation plus opportunistic
refresh is the v1 contract.

## Alternatives Considered

### Filename From Upstream `run_id`

Rejected for v1. It creates awkward partial-run and failure cases because the
wrapper does not know the upstream ID before launch.

### Peek First Stdout Record Then Rename

Rejected. It depends on stdout streaming, first-record ordering, and more
complex pipe management.

### Capture Stdout Instead Of `--output file`

Rejected for v1. It works but adds pipe backpressure risk and ignores an
upstream-supported file-output path.

### SQLite Cache

Rejected for v1. It adds schema migration and locking concerns before run volume
requires it.

## Consequences

- Wrapper filenames and upstream NDJSON `run_id` values may differ.
- Forensic correlation uses sidecar metadata and raw NDJSON, not filename
  equality.
- Process runner tests should use file-output fixtures.
- Future aggregator ingestion must use raw record `run_id` and wrapper metadata
  separately.

## Required Planning Doc Updates

- Phase 0 persistence shape must rename `<run_id>` to `<wrapper_run_id>`.
- Phase 0 must specify JSON cache, union retention, and PID-backed stale-lock
  recovery.
- Phase 1 module layout must include `StateStore` or equivalent for
  `state/last-run.json` observation.
- Phase 1 subprocess strategy must use `--output file --output-file`.

## Test Plan Updates

Add or amend tests:

- `testWrapperRunIDNamesRunGroupBeforeBumblebeeStarts`
- `testUpstreamRunIDIsRecordedInSidecarWhenPresent`
- `testSuccessfulFixtureRunPersistsOutputFileAsNdjson`
- `testNonZeroExitStillPreservesOutputFile`
- `testTimeoutPreservesPartialNdjsonAndMarksSidecar`
- `testRetentionKeepsRunsInsideDayOrCountUnion`
- `testStaleLockFromDeadPidIsReclaimed`
- `testAmbiguousLiveLockFailsClosed`
- `testTwoBackToBackManualScansSecondReportsLockHeld`
- `testScanRunnerHandlesSIGTERMFromLaunchdAndStillRecordsSidecar`
- `testRunStoreRefreshesWhenLastRunStateFileChanges`
- `testNDJSONReaderHandlesUnknownRecordTypeForwardCompatibly`
- `testDiskFullWhileWritingNdjsonProducesActionableError`

WF must verify that a scheduled run completed while the GUI was open updates
visible state without requiring app relaunch, or reports a bounded refresh
limitation if file observation is unavailable.

## Acceptance Gate

This RFC is accepted when:

- wrapper run ID naming is approved;
- `--output file --output-file` is approved as v1 subprocess strategy;
- JSON cache and retention semantics are approved;
- stale-lock and SIGTERM behavior are approved.

## Open Questions

None for v1.
