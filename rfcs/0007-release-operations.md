# RFC 0007: Release Operations And Validation

Status: proposed
Date: 2026-05-25
Phase: mid-planning, blocks Phase 3
Related:
- `docs/planning/phase-0-research-and-decisions.md`
- `docs/testing/phase-2-test-plan.md`
- `docs/operations/vendor-bumblebee.md`

## Summary

MenuBee needs a release-validation document before code scaffolding starts
because Phase 2 explicitly excludes signing, notarization, Sparkle internals,
and real `SMAppService` mutation from XCTest coverage. Those areas are not
optional; they are release gates.

Sparkle EdDSA key custody, appcast generation, notarization, nested-code
validation, LaunchAgent registration, and reboot persistence must live in
`docs/operations/release-validation.md`.

## Context

The Phase 2 test plan says code signing, notarization, Sparkle, and real
`SMAppService` behavior are covered by release validation, but no release
validation artifact exists. Without that artifact, those risks become
hand-waves.

Sparkle key custody is also named but not solved. For a direct-distributed app,
the update signing key is a production trust root and needs a documented storage
and recovery path.

## Decision

Create and maintain:

```text
docs/operations/release-validation.md
```

This document is a required Phase 3 scaffold artifact and a v1 release gate.
It must include:

- build prerequisites;
- Developer ID identity requirements;
- nested code signing validation;
- hardened runtime validation;
- notarization and stapling steps;
- Gatekeeper validation;
- Sparkle EdDSA key custody;
- appcast generation and hosting;
- LaunchAgent registration smoke;
- Full Disk Access recovery check;
- actual reboot validation;
- upstream Bumblebee test and selftest evidence;
- bundle-size sanity check;
- WF and regression evidence links.

## Detailed Contract

### Sparkle Key Custody

Before first public release:

- Generate one Sparkle EdDSA private key with Sparkle tooling.
- Store the private key in an approved private store, preferably 1Password or a
  dedicated release keychain with access limited to release operators.
- Do not store the private key in git, CI logs, appcast hosting, or the app
  bundle.
- Record the public key in the app's `Info.plist`.
- Document recovery: if the private key is lost, users must manually install a
  new build signed by the new update key.

If the first distributable build cannot meet this key custody bar, it is a
developer preview and must not claim production auto-update readiness.

### Release Validation Checklist

`docs/operations/release-validation.md` must include commands or evidence slots
for:

```bash
codesign -dvvv --entitlements :- <MenuBee.app>
codesign -dvvv --entitlements :- <MenuBee.app/Contents/Library/Helpers/MenuBeeScanRunner>
codesign -dvvv --entitlements :- <MenuBee.app/Contents/Library/Helpers/bumblebee>
spctl -a -vv <MenuBee.app>
xcrun notarytool submit ...
xcrun stapler staple <MenuBee.app-or-dmg>
```

It must also validate:

- `Contents/Library/LaunchAgents/com.moonsout.menubee.scan.plist` exists;
- `Contents/Library/Helpers/MenuBeeScanRunner` exists and is executable;
- `Contents/Library/Helpers/bumblebee` exists and is executable;
- the bundled catalog resource exists;
- Sparkle feed URL and public key are present;
- appcast archive signature is valid;
- `go test ./...` passes in `vendor/bumblebee`;
- `bumblebee selftest` passes for the built scanner.

### Reboot Validation

The release-validation doc must define a before/after reboot procedure:

Before reboot:

- enable scheduled scans;
- set a due schedule close enough for validation;
- verify LaunchAgent registered;
- quit GUI;
- record state files and logs.

After reboot:

- verify launchd invoked scan-runner or records why it did not;
- verify run history and settings persist;
- relaunch GUI and confirm visible state matches persisted state.

### Bundle Size

Record uncompressed app size and packaged archive size. Sparkle delta updates are
not required for v1, but the release doc should note if archive size becomes a
distribution concern.

### Version Evidence

Each release should record:

- MenuBee app version;
- Bumblebee subtree commit;
- Bumblebee `VERSION`;
- Go version used to build Bumblebee;
- Sparkle version;
- macOS/Xcode version used for archive.

## Alternatives Considered

### Leave Release Validation To The Final Phase

Rejected. The test plan already relies on release validation for major risk
areas. The artifact must exist before Phase 3 so tests and scaffolding do not
pretend those risks are covered elsewhere.

### CI-Only Release Validation

Rejected for v1. Notarization credentials, local Full Disk Access, Login Items
UI, and reboot validation require explicit manual or semi-manual evidence.

### Sparkle Without Key Custody Documentation

Rejected. Update signing keys are a product trust boundary.

## Consequences

- Phase 3 must create the release-validation skeleton even though it does not
  implement production behavior.
- Release readiness cannot be claimed from XCTest and WF alone.
- Sparkle setup is blocked on key custody, not just package integration.

## Required Planning Doc Updates

- Phase 2 must link `docs/operations/release-validation.md` wherever it says
  "release validation".
- Phase 1 must add the release-validation document to the planned file layout.
- Phase 0 Sparkle setup must expand key custody and first-appcast policy.

## Test Plan Updates

No XCTest cases are required by this RFC. It adds operational checks.

Regression/release evidence must include:

- signed app inspection;
- notarization or explicit notarization-blocker evidence;
- Sparkle appcast/signature validation;
- LaunchAgent smoke;
- actual reboot validation;
- upstream Bumblebee tests.

## Acceptance Gate

This RFC is accepted when:

- release validation is acknowledged as a required artifact before Phase 3;
- Sparkle key custody policy is approved;
- actual reboot proof is owned by release validation;
- Phase 2's release-validation references have a concrete destination.

## Open Questions

The exact appcast host is still open. The release-validation doc must include a
placeholder decision slot, but appcast host selection does not block Phase 3.
