# Release gate — bloodstack-deploy

Status: **local gate prepared; not tagged, not published, not approved.**
Nothing in this repository has been pushed, committed, tagged, or
released by the gate work. The root package is a **library**
(`package.blood` has no `entry`, declares `caps: []`); the only
program shape is the demo under `examples/`.

Publish path (after the owner's single final approval):
**git tag → bloodbank → blood.supply**.

## Local gate (prepared, runnable now)

```bash
scripts/release-gate.sh              # verify tag/checksum/library gate
scripts/release-gate.sh v0.2.0 --with-tests
scripts/release-gate.sh --write-checksums   # regenerate SHA256SUMS locally
```

The gate fails closed on: root package gaining an `entry` or losing
`caps: []`; tag != `package.blood` version; examples version drift;
a non-empty Unreleased changelog section; top changelog release
heading != manifest version; toolchain 0.0.29 pin missing from
`workspace.blood`, CI, README, or CHANGELOG; README install pin
!= `@v<version>`; `SHA256SUMS` missing, incomplete (file-list
comparison, not just content), stale, or failing `sha256sum -c`.
With `--with-tests` it also runs `blood check`,
`blood test --release`, the `examples/` demo, and a clean consumer
that vendors this library as a workspace member. Note: a path
dependency outside the consumer checkout is refused by the
toolchain, so the true consumer install proof is the tagged
`blood pkg add` below — that is a final-gate item, not claimed here.

`SHA256SUMS` covers every file in the package except itself,
`.git/`, `.blood/` caches, and `.github/workflows/ci.yml`.
The workflow is excluded because workflow files cannot be
updated by the snapshot push path used for this repo: a sums
entry for the local (pinned) `ci.yml` could never verify
against the pushed tree, whose `ci.yml` predates the pinning.
The gate pin-checks `ci.yml` directly instead, and will fail
on the pushed tree until the pinned workflow is applied by a
push with workflow scope — that failure is honest, not waived.
Any other file change after generation must regenerate
`SHA256SUMS` or the gate (and tag CI) goes red.

## Final gate — Luna closing criteria (recorded, NOT executed here)

All of these need the owner's final approval batch first; none was
run by the local gate work:

1. Public commit with its SHA recorded.
2. Finding → hunk + named negative test mapping for every closed
   finding (the `negative: ...` tests in `tests.blood` are the
   named tests; the mapping table is produced at final review).
3. Public CI green on that exact SHA (test job + tag release-gate
   job running `scripts/release-gate.sh <tag> --with-tests`).
4. Differential review of the final diff.
5. Only then: create the `v<version>` git tag, let it flow to
   bloodbank / blood.supply, and prove a clean consumer install
   from the tag (`blood pkg add github:0xLulzSec/bloodstack-deploy@v<version>`).

## Honest remaining limits

- Symlink `COPY` sources are not detectable here: the library
  declares `caps: []` and cannot `lstat` the build context, and
  `.dockerignore` patterns match names, not file types. The
  generated Dockerfile/`.dockerignore` warn the caller to verify
  with `find . -type l` and keep secrets out of the context
  entirely; that check is the caller's, not this package's.
- The credential scan is a normalization-aware heuristic
  (decoding, unwrapping, query/assignment and Basic-auth
  detection), not a proof that a value carries no secret.

- Rollback plans are generated text for `kubectl`; this package
  does not execute them, and config/secret/DB-migration rollback is
  out of scope for the plan. `rollback_plan` keeps the caller's
  current-context namespace; `rollback_plan_in_namespace` pins one.
- The local executor (`deploy_local`/`deploy_local_checked`/
  `rollback_local`) executes a local filesystem deploy only:
  staged immutable releases, atomic `CURRENT` switch, optional
  real loopback HTTP health gate. It does not build/push images,
  start processes, or talk to an orchestrator/registry; see the
  README Limits section for the full boundary list.
- Preview name disambiguation uses FNV-1a over the original
  app/branch/pr identity: collision-resistant for naming, not a
  security digest.
- CI supply chain is pinned: `actions/checkout` by full commit SHA
  (v4.4.0), the Blood installer downloaded to a file and verified
  against a pinned SHA-256 (`BLOOD_INSTALLER_SHA256`, fetched
  2026-12-31) before it runs, runner `ubuntu-24.04`, `clang-18`.
  The gate fails on a mutable action tag, a missing installer
  checksum, curl-pipe-to-shell, or `ubuntu-latest`. Updating a pin is a
  deliberate, reviewed change; apt package revisions within
  `clang-18` still float with the Ubuntu archive.
- No GitHub Release job exists yet; creating one is part of the
  approved publish step, not this local gate.
