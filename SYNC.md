# Personal fork sync

- Read [docs/personal-fork-changes.md](docs/personal-fork-changes.md) before syncing.
- Work on a task branch. Never reset, rebase, or develop directly on `personal`.
- Merge current `pingdotgg/t3code` main, then reconcile only the completion sound asset,
  icon-only sidebar working status, desktop identity/local signing, opt-in telemetry, and fork CI
  runners.
- Keep the rest of the sidebar upstream, including rows, thread actions, search, drafts, pinning,
  ordering, provider/model icons, shelf persistence, and PR state. Do not restore worktree grouping.
- Keep the approved opt-in telemetry exception from the inventory; other server behavior,
  wire contracts, resources, notification delivery, and settings follow upstream.
- Update the inventory when upstream replaces a customization. Do not restore retired features.
- Run `vp run check` (format, lint, and type checking) and focused sidebar, notification, and desktop identity tests.
  Run `vp run lint:mobile` if the sync changes native mobile code.
- Only `CI` and GitHub's `Dependency Graph` run on the fork; every other workflow is disabled in
  GitHub, not in files. Keep upstream workflow files unedited, except the repository-aware `runs-on` lines in `ci.yml`.
  - Disabled state belongs to the workflow file path, so upstream edits never re-enable it. A new or
    renamed upstream workflow starts enabled and may already run on the sync PR itself. After the
    sync merges, run `gh workflow list -R jln13x/t3code --all`, disable every active workflow except
    `CI` and GitHub's `Dependency Graph`, and cancel their runs still queued on the sync PR.
  - If upstream adds a `ci.yml` job on a `blacksmith-*` runner, it stays queued for 24 hours on the
    fork. Give it the same `github.repository == 'pingdotgg/t3code' && … || 'ubuntu-24.04'`
    selection (`macos-26` for macOS jobs).
- Publish or open a PR only when requested. Do not replace an installed app as part of a code sync.

## Local macOS install

Retain the existing bundle ID, data directory, and pinned signing identity so upgrading the fork
preserves local app identity and permissions. When a local build/install is requested:

```bash
vp run setup:desktop:signing # once per Mac
vp run install:desktop:arm64
```

The first replacement of an installed app requires explicit approval. Report validation, replacement,
and launch results.

### Personal-fork local signed install

The one-time setup command creates the self-signed Keychain identity
`T3 Code Fork Local Signing`. The certificate and private key remain in
the default user Keychain. Its pinned SHA-1/SHA-256 fingerprints live outside the checkout at:

```text
~/Library/Application Support/T3 Code Fork Local Signing/identity.json
```

That state file is not a credential, but it is intentionally machine-local and must not be copied
between machines. Setup is idempotent when the pinned certificate is still present. If the
certificate or private key is deleted, replaced, expired, or duplicated as a valid identity under
the same name, setup, build, and install stop with a warning. There is deliberately no automatic rotation: a new key
changes the designated requirement and causes macOS to treat the fork as a new application,
invalidating permission continuity.

After setup, `vp run install:desktop:arm64` performs this transaction:

1. Preflights the pinned Keychain certificate before doing build work.
2. Builds the production client/server/desktop app in explicit `local` signing mode and emits only
   an arm64 ZIP into a disposable directory. Release `--signed` and normal ad-hoc builds are
   unchanged.
3. Extracts the ZIP, rechecks the Keychain identity, and checks `com.t3tools.t3code.fork`, the
   complete deep signature, the leaf certificate on every Mach-O helper/framework/native binary,
   and a non-`cdhash` designated requirement constrained to the pinned certificate. macOS may emit
   that constraint as either a certificate-root clause or a hash anchor. The first valid
   requirement is pinned in the machine-local state; later builds must match it exactly.
4. Copies the validated app to a hidden transaction directory on the `/Applications` filesystem,
   validates that copy, and only then asks the running fork to quit gracefully.
5. Moves the previous app into the transaction directory, moves the new app into place, validates
   it again, and launches it. A validation or launch failure moves the new app aside, restores the
   previous app, and attempts to relaunch the previous version. If filesystem rollback itself
   fails, the transaction directory is retained and reported instead of deleting the backup.

The installer never removes signature metadata with `xattr`, never falls back to ad-hoc signing,
and never force-kills the app. A self-signed local certificate is not suitable for distribution or
Gatekeeper trust on other Macs.

To create a local-signed ZIP without installing it, run:

```bash
vp run dist:desktop:artifact --platform mac --arch arm64 --local-signed
```

Local signing accepts only the macOS ZIP target on a macOS host. `--signed` and `--local-signed`
are mutually exclusive; the environment equivalent is `T3CODE_DESKTOP_LOCAL_SIGNED=true`.

#### Permission-continuity verification

The first real `/Applications` replacement requires explicit maintainer approval. On that approved
pass:

1. Run setup, then `vp run install:desktop:arm64`, and save
   `codesign --display --requirements - "/Applications/T3 Code (Fork).app" 2>&1`.
2. Grant notification permission and exercise a protected file/folder access that appears under
   **System Settings → Privacy & Security** for `T3 Code (Fork)`.
3. Change the build input (or rebuild from a different commit), run the install command again, and
   save the designated requirement a second time.
4. Confirm the two requirements are identical and contain no `cdhash`; confirm notifications and
   the protected file/folder access still work without another prompt.
5. Use the focused tests for deletion/replacement warnings. Do not delete or replace the real
   certificate merely to test the warning, because doing so is the identity reset the workflow is
   designed to prevent.
