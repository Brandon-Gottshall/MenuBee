# Bumblebee Vendoring Notes

MenuBee uses a patch-wrapper layout:

- Upstream Bumblebee lives under `vendor/bumblebee/`.
- MenuBee wrapper code lives under `MenuBee/`.
- The upstream tree is a git subtree, not a fork.

## Initial Add

The initial subtree add should be performed during the implementation phase:

```bash
git subtree add --prefix vendor/bumblebee https://github.com/perplexityai/bumblebee.git main --squash
```

If the project chooses to preserve full upstream commit history instead of a
squashed subtree, omit `--squash` deliberately and document the reason in the
commit message.

## Upstream Sync

Future syncs should use:

```bash
git subtree pull --prefix vendor/bumblebee https://github.com/perplexityai/bumblebee.git main --squash
```

After each sync:

1. Run upstream Go tests from `vendor/bumblebee`.
2. Run `bumblebee selftest` against the built binary.
3. Run MenuBee's subprocess integration smoke test.
4. Confirm raw NDJSON output remains round-trippable through MenuBee's parser.
5. Record upstream version and commit in the release notes.

## Local Patch Policy

Local patches inside `vendor/bumblebee/` should be exceptional. Prefer upstream
pull requests for scanner behavior. Wrapper behavior belongs under `MenuBee/`.

If a local vendor patch is unavoidable:

- Keep the patch as small as possible.
- Document why it cannot live in the wrapper.
- Re-check the patch after every subtree pull.
- Do not transform Bumblebee's wire format in the wrapper to compensate for a
  scanner patch.

