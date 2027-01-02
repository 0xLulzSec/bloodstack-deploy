# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

## [0.2.0] - 2027-01-01

### Added

- Real local deploy executor (`executor.blood`): `deploy_local` /
  `deploy_local_checked` validate and render first (no writes on
  failure), stage an immutable release directory under
  `<root>/<app>/releases/<id>` with CreateNew files, read every file
  back byte-for-byte, then switch `<root>/<app>/CURRENT` by atomic
  rename under an exclusive file lock, recording `PREVIOUS`;
  `rollback_local` switches back the same way and
  `current_release` reads the pointer. Symlinked root/app/releases/
  release components, differing pre-existing releases, and invalid
  manifests are refused; a failed health gate leaves `CURRENT`
  untouched. `probe_loopback_health` performs a real HTTP GET to
  127.0.0.1 only (no DNS, no other host) with bounded connect/read
  timeouts and requires a 2xx status. This executes a local
  filesystem deploy; it still does not build/push images, start
  processes, or talk to an orchestrator (see README Limits).
- UTF-8 paths: copy sources/destinations, `workdir`, and
  `binary_path` may now contain non-ASCII UTF-8 (e.g. `café/app`).
  Homoglyph/fullwidth/format-character forms are normalized before
  every denylist check, so a Cyrillic `.env`, `secret`, or `/etc`
  is still refused; spaces, controls, bidi/format characters, and
  combining-mark splices are refused.
- Credential scan strengthened: modern token prefixes (OpenAI/
  Anthropic-style `sk-`/`sk-ant-`, Google `AIza`, Hugging Face,
  npm, PyPI, DigitalOcean, xAI, Groq, Resend, SendGrid, Shopify,
  Docker Hub, Stripe webhook, Vault, age, Telegram bot, Slack/
  Discord webhooks), generic three-part JWTs, XML element
  assignments, leetspeak sensitive keys, combining-mark splicing,
  `\u{...}` escapes, and high-entropy mixed-class token runs.
  Still a heuristic, not a proof of absence (README Limits).

- Governance: `.github/CODEOWNERS` (`* @0xLulzSec`) and the
  private security contact in `SECURITY.md`; the release gate
  now requires both and `SHA256SUMS` covers every package
  file except itself, explicitly including
  `.github/workflows/ci.yml` and `.github/CODEOWNERS`
  (previously `ci.yml` was excluded from the sums).

Tested with Blood toolchain 0.0.29.

## [0.1.2] - 2027-01-01

### Changed

- Workspace toolchain pin moved from Blood 0.0.28 to Blood 0.0.29; package patch version bumped for the 0.0.29 retest. SHA256SUMS regenerated (workflow file excluded; it is landed separately).

## [0.1.1] - 2027-01-01

### Added

- NOTICE file with copyright and license attribution, added after the v0.1.0 tag; patch release so the tagged tree carries it.

Tested with Blood toolchain 0.0.28.

## [0.1.0] - 2026-12-31

### Security

- Audit 2026-12-31 fixes (DEPLOY-01..11 + CI pinning), fail-closed:
  health paths are an ASCII URL-path allowlist (no raw SVG/HTML into
  rollback Markdown) and `render_rollback_plan` escapes every field
  with a fence longer than any command backtick run; credential scan
  has no silent empty-string UTF-8 collapse, catches spaced
  assignments (`password = x`), exact `*_PUBLIC_KEY` exemption only
  (`NOTPUBLIC_KEY` stays secret), strict placeholder references only,
  encoded scan to depth 8 with no size exemption and a 64 KiB value
  cap, and a non-quadratic Basic scan; preview identity hash is
  FNV-1a 64-bit / 16 hex; COPY denylists cover `token.txt`,
  `auth.json`, `service-account.json`, `*.env` and sensitive
  destinations (`.ssh/authorized_keys`, CA stores, `/var/lib`, ...);
  source URI port/path validated, IPv6 and uppercase registry hosts
  accepted in image refs; `oci_labels` filters secret/invalid labels
  and `manifest_to_json` now returns `Result` and refuses to
  serialize credential literals. CI pins `actions/checkout` by full
  SHA, `ubuntu-24.04`, and the Blood 0.0.28 installer by
  `BLOOD_INSTALLER_SHA256` checksum. Tested with Blood toolchain
  0.0.28.

- Audit fixes: invalid UTF-8 escapes (`\uD800`, `%C0%AF`,
  `%F4%90%80%80`, `&#55296;`) no longer void the whole scanned
  value and blind the credential scanner — `cred_sanitize`
  now validates strict UTF-8 (overlong, surrogate, and
  above-U+10FFFF forms become separators); numeric uid/gid
  above the signed-safe 32-bit range (`4294967295`,
  `4294967296`, ...) are refused instead of truncating to
  root in a 32-bit `uid_t`; `SHA256SUMS` regenerated and no
  longer lists `.github/workflows/ci.yml` (see RELEASE-GATE.md).

- Differential-probe hardening, fail-closed (breaking for inputs
  that previously slipped through): Dockerfile fields rendered
  unquoted (`USER`, `WORKDIR`, `COPY` source/destination,
  `binary_path`) refuse `$` variable expansion, spaces/flags,
  traversal (`../../etc`, `/usr/../etc`), and system-directory
  destinations (`/etc/passwd`, `/bin`, `/usr/lib`, ...); copy
  sources refuse globs (`*`, `*.pem`), `.`/`./` whole-context
  copies, and secret files in any case (`.ENV`, `id_rsa`,
  `*.key`, `credentials`, ...); the generators validate workdir,
  entrypoint/cmd arguments (empty/newline refused), and the user
  spec including flag-like users and a root group (`10001:0`);
  secret literals are refused by name (`SIGNING_KEY`,
  `MY_PASSWD`, `REDIS_URL`, ...), by credential-shaped value
  (AWS keys, token prefixes, URL userinfo) in env and labels,
  and as literal `secret_refs` values; custom
  `org.opencontainers.*` labels are refused and dropped by
  `oci_labels` so they cannot spoof version/title; mutable tags
  are refused in any case (`Latest`, `LATEST`); rollback
  blue-green gates shell-quote the binary and health URL.
- Differential r2 hardening, fail-closed (breaking for inputs
  that previously slipped through): copy sources, destinations,
  `workdir`, and `binary_path` are ASCII only, so homoglyph
  `.env`/`secret`/`id_rsa`/`/etc` paths are refused; the
  credential scan normalizes before judging (percent/unicode/
  entity decoding, zero-width stripping, homoglyph folding,
  separator-split prefixes, base64/hex unwrapping, sensitive
  query/assignment pairs, `Authorization: Basic`) and now also
  covers entrypoint/cmd arguments (including `--password value`
  pairs), the healthcheck command and path, and the `source`
  query string; the scan is byte-based and no longer traps on
  non-ASCII values. Symlink `COPY` sources cannot be detected
  without filesystem access (`caps: []`): the generated
  Dockerfile and `.dockerignore` warn to verify the context
  with `find . -type l`, and `.dockerignore` gained nested
  `**/` secret patterns.

- Differential r3 hardening, fail-closed (breaking for inputs
  that previously slipped through): env/label values refuse
  unicode line/paragraph separators and NEL (U+2028/U+2029/
  U+0085) in addition to ASCII controls, and the generators now
  gate the derived OCI label fields (`app` DNS label, `version`,
  `revision`, `source`, `created`) with the same formats
  `validate_manifest` reports, so a quote/newline/separator in
  the title or version cannot reach a `LABEL` line; `source`
  refuses query/fragment raw or percent-encoded (`%23`/`%3f`).
  `scripts/release-gate.sh` takes one strict semver tag only
  (duplicate tag/flag and newline/ESC-bearing arguments are
  usage errors with sanitized echo), validates the package
  version format, uses `mktemp` instead of predictable temp
  paths, and refuses symlinks, whitespace/leading-dash
  filenames, duplicate `SHA256SUMS` entries, and a symlinked
  `SHA256SUMS`.

### Added

- Library shape for registry listing (bloodbank): the root manifest has
  no `entry`, declares `caps: []` (smallest true set), the example
  program lives in the `examples/` workspace member, and the toolchain
  is pinned in `workspace.blood`.
- Local tag+checksum release gate (`scripts/release-gate.sh`,
  `RELEASE-GATE.md`, `SHA256SUMS` with file-list completeness).
- Hardening with named negative tests: preview names hash the original
  branch identity (slug-colliding branches no longer share an
  environment), overflow-safe preview expiry, Dockerfile/OCI
  generators refuse root users, literal secrets, and unsafe copy
  sources, rollback plans validate domain/port, gate green itself
  before blue-green traffic moves, pause canary rollouts, truly
  recreate, and can pin a namespace. Manifest JSON carries
  `schema_version` (only 1), refuses leading-zero numbers, invalid
  UTF-8, and an explicitly empty entrypoint; validation covers
  copy sources, workdir, entrypoint/cmd arguments, user format,
  and strict `version`/`revision`/`source`/`created` formats;
  healthcheck renderers validate port/binary and YAML-quote the
  k8s probe path. CI pins `actions/checkout` by full SHA, the
  Blood installer by SHA-256, the runner image, and `clang-18`,
  enforced by the release gate.

- Preview environment naming: DNS-safe slugs, PR-aware environment
  and namespace names capped at 63 bytes with hash-suffix truncation,
  hostnames, URLs, collision-resistant image tags, branch/commit
  build tags, and TTL expiry checks.
- Dockerfile generation for a single prebuilt binary (non-root user,
  sorted env/labels with injection refusal, healthcheck, exec-form
  entrypoint) plus a starter `.dockerignore`.
- OCI image config JSON and `org.opencontainers.image.*`
  labels/annotations.
- Healthchecks (HTTP or exec) validated once and rendered for
  Dockerfile, Docker Compose, and Kubernetes liveness/readiness
  probes.
- Deploy manifest validation with production/preview rule sets:
  digest pinning, resource ranges, secret-literal refusal in favor of
  secret references, preview TTL limits, and more.
- Strict manifest JSON parsing (duplicate/unknown fields, wrong
  types, and trailing content are errors) and rendering, with
  round-trip support.
- Rollback plans for canary, blue-green, and recreate strategies
  that require a digest-pinned previous image, rendered as ordered
  Markdown steps with verification notes.

Tested with Blood toolchain 0.0.28.
