# bloodstack-deploy

Preview deploy tooling in **pure Blood Lang**: preview environment
naming, Dockerfile and OCI image-config generation, healthchecks,
rollback plans, deploy manifest validation, and a real local
deploy executor. No FFI and no dependencies.

The renderers and validators are pure functions from values to
text or validation issues. The executor (`deploy_local`,
`deploy_local_checked`, `rollback_local`, `current_release`,
`probe_loopback_health`) actually deploys to a local filesystem
root: it stages rendered artifacts as an immutable release
directory, read-back-verifies every file, gates the switch on a
real loopback HTTP health probe when asked, and switches a
`CURRENT` pointer atomically under a lock. It still does **not**
build images, push to a registry, start processes, or talk to an
orchestrator — the caller owns those steps (see Limits).

## Install

This package is a library (no `entry`, `caps: []`); the demo program
lives in `examples/`. It is **not tagged or published yet** — the
local release gate is prepared (see [RELEASE-GATE.md](RELEASE-GATE.md))
and the publish path after final approval is git tag → bloodbank →
blood.supply. No release tag exists yet for this package (local
development version 0.2.0), so there is no pinned
`blood pkg add github:…@vX.Y.Z` install to copy today.

Vendor the package inside your checkout as a workspace member and
add it as a path dependency in `package.blood` (path dependencies
outside the checkout are refused by the toolchain):

```blood
Dep { name: "bloodstack_deploy", source: .Path { path: "vendor/bloodstack-deploy" }, caps: [] }
```

The pure renderers/validators need no capabilities. To call the
local executor, grant its capabilities in the dependency instead:
`caps: [.Fs, .Net, .Clock]` (filesystem for the release tree,
network only for the 127.0.0.1 health probe, clock for probe
timeouts), and provide the host layers at the call site.

Path dependencies must be workspace members: put a `workspace.blood`
at your checkout root, declaring both your package and the vendored
copy (a bare `vendor/bloodstack-deploy` path dependency without it is
refused by the toolchain):

```blood
Workspace {
    members: [".", "vendor/bloodstack-deploy"]
    toolchain: "0.0.29"
}
```

That is, your `package.blood` (with the `Dep` above) sits at the
checkout root, next to `vendor/bloodstack-deploy/`. If your layout
differs, adjust the member names and the `Dep` path together so both
still resolve to workspace members.

Tested with Blood toolchain 0.0.29.

## Quick start

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    // Deterministic preview name for a branch / pull request.
    let preview = bloodstack_deploy.preview_env(
        "shop-api", "feat/User Profile!", 42, "preview.example.com")
    let p = match preview { .Ok(v) => v, .Err(_) => return }
    std.sys.Stdio.write_out("${p.env_name} -> ${p.url} (${p.image_tag})\n")?

    // One manifest drives the Dockerfile, OCI config, validation,
    // and rollback plan.
    let digest = "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    let m = bloodstack_deploy.Manifest.new(
        "shop-api", "registry.example.com/shop-api@${digest}")
    m.domain = p.hostname.clone()
    m.replicas = 2
    m.env.insert("APP_ENV", "preview")
    m.secret_refs.push("shop-api-db:password")

    let issues = bloodstack_deploy.validate_manifest(m, false)
    if bloodstack_deploy.has_errors(issues) {
        std.sys.Stdio.write_out("${bloodstack_deploy.format_issues(issues)}\n")?
        return
    }
    let df = bloodstack_deploy.dockerfile(m)
    match df {
        .Ok(text) => std.sys.Stdio.write_out(text)?,
        .Err(msg) => std.sys.Stdio.write_out("dockerfile error: ${msg}\n")?,
    }
}
```

Run the bundled demo with `cd examples && blood run`: it names a
preview environment, validates a production manifest, and prints the
Dockerfile, OCI config, and a canary rollback plan.

## Preview environment naming

`preview_env(app, branch, pr, domain)` returns a `Preview`:

| Field | Example |
|---|---|
| `env_name` / `namespace_name` | `preview-shop-api-pr-42-feat-user-profile-<hash16>` |
| `hostname` | `preview-shop-api-pr-42-feat-user-profile-<hash16>.preview.example.com` |
| `url` | `https://…preview.example.com` |
| `image_tag` | `preview-shop-api-pr-42-feat-user-profile-<hash16>` |

- Branch names are slugified (lowercase, dashes, no leading/trailing
  dash). A pull-request number, when given, is embedded as `pr-<n>`.
- `env_name` is capped at the 63-byte DNS label limit. When a name
  must be cut, the tail is replaced with a hash of the full name, so
  two long branches sharing a prefix still get different
  environments. The hash is FNV-1a 64-bit (16 hex digits) — deterministic name
  disambiguation, not a security digest.
- `env_name`, `hostname`, and `image_tag` always carry a hash of the
  **original** app/branch/pr identity, so branches that slugify alike
  (`feat/user`, `feat-user`, `feat_user`, `Feat/User`) never share a
  namespace, hostname, or tag. Hostnames over 253 bytes are refused.
- `image_tag_for(branch, commit)` makes build tags such as
  `feat-login-0123456789ab`.
- `is_preview_expired(created_unix, ttl_hours, now_unix)` supports
  TTL-based cleanup sweeps; a TTL of 0 means "never expires".

## Dockerfile and OCI config

`dockerfile(manifest)` generates a single-binary runtime image:

- `FROM` the manifest's `base_image` (default `debian:bookworm-slim`),
  `COPY` the prebuilt binary from `binary_source` to `binary_path`,
  plus any `extra_copies` (`"assets:/app/assets"`).
- Sorted `ENV` and OCI `LABEL`s with values quoted and escaped;
  values containing newlines are refused, so a manifest cannot inject
  extra Dockerfile instructions.
- Non-root `USER` (default `10001:10001`), one `EXPOSE`d port, a
  `HEALTHCHECK`, and exec-form `ENTRYPOINT` / `CMD`.

It deliberately does not invent a build stage: the binary is expected
prebuilt in the build context. `dockerignore()` returns a starter
.dockerignore` that keeps `.env*`, `.git`, logs, and WAL files out
(including nested `**/.env*`, `**/*.pem`, `**/id_rsa*` forms).
**Symlinks:** this package cannot `lstat` your build context
(`caps: []`), and `.dockerignore` patterns match names, not file
types, so a `COPY` source — or a file inside a copied directory —
that is a symlink can drag its target into the image even when
the named path looks safe. The generated Dockerfile and
`.dockerignore` both carry this warning; before building, verify
the context with `find . -type l` and keep secret files out of
the context entirely, not merely ignored.

`oci_config_json(manifest)` renders the OCI image-spec config blob:
architecture, OS, created timestamp, user, exposed ports, env,
entrypoint/cmd, working directory, `org.opencontainers.image.*`
labels, `rootfs.diff_ids`, and history. Two honest caveats:

- `diff_ids` (uncompressed layer digests) are supplied by the caller;
  this package does not build layers, so it cannot compute them.
- The `Healthcheck` block inside `config` is a Docker extension.
  Strict OCI consumers ignore unknown fields.

`oci_labels(manifest)` / `oci_annotations(manifest)` return the same
label map for image config and manifest annotations respectively:
title (when `app` is a DNS label), plus version, revision, source,
and created when set and well-formed, merged over any custom
`labels` that pass the same secret/control filter the generators
enforce — a direct caller cannot leak a secret label through them.

## Healthchecks

A `Healthcheck` is either HTTP (`Healthcheck.http("/healthz", 0)`,
port 0 meaning "the app port") or an exec command
(`Healthcheck.exec(cmd)`), with interval, timeout, start period, and
retries. `validate_healthcheck` rejects ambiguous or out-of-range
specs. Renderers:

| Call | Output |
|---|---|
| `dockerfile_healthcheck(h, binary, port)` | `HEALTHCHECK … CMD […]` line |
| `compose_healthcheck(h, binary, port)` | Compose `healthcheck:` block |
| `k8s_probes(h, binary, port)` | Kubernetes liveness + readiness probes |

For HTTP checks, the Dockerfile/Compose probe runs the app binary
itself as `<binary> --healthcheck http://127.0.0.1:<port><path>` —
minimal images have no `curl` or `wget`, so **your binary must
implement `--healthcheck`** (exit 0 when healthy) for those probes to
work. Kubernetes probes use `httpGet` directly and need no flag.
Readiness uses a failure threshold of 2 so traffic drains before
liveness restarts the container.

## Manifest validation

`validate_manifest(manifest, production)` returns `Vec<Issue>`
(`severity`, `code`, `field`, `message`); `has_errors` and
`format_issues` summarize them. Rules include:

- `app` is a DNS label; `image` / `base_image` are valid OCI
  references (`is_image_ref`, `is_pinned_image`, `image_tag`,
  `image_digest` are also public).
- Production images must be digest-pinned and must not use `latest`
  (previews get warnings instead); a mutable base image warns.
- Port, replicas, CPU, and memory ranges; privileged ports and
  single-replica production warn.
- Env names are valid; secret-looking variables (`*PASSWORD*`,
  `*SECRET*`, `*TOKEN*`, `*API_KEY*`, `*PRIVATE_KEY*`,
  `*ACCESS_KEY*`, `DATABASE_URL`, `*_DSN`) holding literal values
  are errors — use `secret_refs` (`"name"` or `"name:key"` with a
  strict key charset, duplicates refused).
- `binary_source` / `extra_copies` are safe relative build-context
  paths (never `.env*`, never `..`), `workdir` is absolute,
  entrypoint/cmd arguments are non-empty single-line strings, and
  `user` is `name[:group]` or `uid[:gid]`.
- `version` is a space-free label, `revision` is 7–64 hex (a commit
  id), `source` is an `https://` URI, and `created` is strict UTC
  RFC 3339 (`YYYY-MM-DDTHH:MM:SSZ`) naming a real date.
- Domain is a hostname; preview TTL is at most 720h (warning past
  168h, and when a preview has no TTL at all).
- Healthcheck validity and port agreement, non-root user (error in
  production), absolute `binary_path`, non-empty entrypoint, label
  keys, `diff_ids` digests, known architecture/OS.

Manifests round-trip through JSON: `manifest_to_json(m)` (a
`Result`: it refuses to serialize credential-shaped literals in
env/labels/entrypoint/cmd instead of emitting them raw) and
`parse_manifest_json(text)`. The parser is strict — duplicate keys,
unknown fields, wrong types, fractional, negative, or leading-zero
numbers for integer fields, invalid UTF-8, an explicitly empty
`entrypoint`, and trailing content are errors. A field that is
present is never silently replaced; a field that is absent takes
the documented `Manifest.new` default (base
`debian:bookworm-slim`, port 8080, 1 replica, 250m CPU, 256 MiB,
72h preview TTL, user `10001:10001`, workdir `/app`, entrypoint
`/usr/local/bin/app`, `amd64`/`linux`). The format carries
`schema_version` (only `1` exists; anything else is refused, absent
means 1). See [examples/manifest.json](examples/manifest.json).

## Rollback plans

`rollback_plan(manifest, current_image, previous_image, strategy)`
with strategy `canary`, `blue-green`, or `recreate` returns ordered
`RollbackStep`s (title, command, verify note, timeout);
`render_rollback_plan(plan)` renders Markdown with every plan field
HTML/Markdown-escaped and a code fence longer than any backtick run
in a step command, so a hand-built plan cannot inject raw HTML or
break out of its fence.

- The previous image **must be digest-pinned**: rolling back to a
  mutable tag can land on bits that never ran before. Identical
  current/previous images and unknown strategies are refused.
- Every plan freezes deploys, snapshots the current deployment,
  health-gates the previous version, and unfreezes while recording
  what was rolled back from.
- `blue-green` health-gates the green deployment itself (exec into
  green) **before** switching traffic — never the production domain,
  which still serves the old version. `canary` pauses the rollout
  for its health gate before resuming; `recreate` scales to zero
  first. Every gate step carries its failure branch (stop, keep the
  freeze, `rollout undo`). Domain and port are validated, so a
  manifest cannot inject shell into the plan.
- Commands assume `kubectl`, a deployment and service named after
  `app`, and a container named `app`. `blue-green` additionally
  assumes a `<app>-green` deployment and a `version` service selector
  label. `rollback_plan` uses your current kubectl namespace;
  `rollback_plan_in_namespace(..., "prod")` pins every command with
  `-n prod` and refuses an empty/invalid namespace. Adapt the
  commands to your platform before running them; this package
  generates the kubectl plan, it does not execute it. Executing a
  deploy locally is the executor below; executing it on a cluster
  remains your tooling's job.

## Local deploy executor

`deploy_local(manifest, root, production)` and
`deploy_local_checked(manifest, root, production, timeout_ms)`
perform a real deploy to a local root that must already exist as
a real (non-symlink) directory outside system directories:

1. Validate and render everything first — a validation or render
   failure writes nothing at all.
2. Stage `Dockerfile`, `.dockerignore`, `oci-config.json`,
   `manifest.json`, `compose-healthcheck.yml`, and
   `k8s-probes.yml` in a fresh staging directory with
   create-new files, fsync, and read every file back
   byte-for-byte.
3. Publish staging as `<root>/<app>/releases/<sha256-of-artifacts>`
   by rename, only into absence. A pre-existing release with the
   same id is reused only if byte-identical; a differing one is
   refused, never overwritten. Symlinked root/app/releases/release
   components are refused throughout.
4. `deploy_local_checked` then probes the manifest health path
   over real HTTP to **127.0.0.1 only** (no DNS, no other host,
   bounded connect/read timeouts, response capped) and requires
   a 2xx status. On any health failure `CURRENT` is left exactly
   as it was; the staged release stays for inspection/retry.
   `deploy_local` skips the gate for first boot, when nothing
   listens yet — prefer the checked form whenever a service
   should already answer.
5. Switch `<root>/<app>/CURRENT` by atomic rename of a synced
   temp file under an exclusive deploy lock, recording the
   displaced release in `PREVIOUS`, then read `CURRENT` back
   before claiming success.

`rollback_local(root, app)` re-derives the previous release's
artifacts from its stored manifest, verifies the release on disk
still matches them exactly and hashes to the recorded id, and
switches `CURRENT` back (recording the displaced release as the
new `PREVIOUS`, so rollback is reversible). `current_release`
reads the pointer; corrupt pointers refuse rather than guess.
`probe_loopback_health(manifest, timeout_ms)` is also public for
callers that want the gate without the deploy.

## API summary

| Area | Calls |
|---|---|
| Naming | `slugify`, `short_hash`, `preview_env`, `image_tag_for`, `is_preview_expired`, `is_dns_label`, `is_hostname`, `is_env_name` |
| Image refs | `is_image_ref`, `is_digest`, `is_pinned_image`, `image_tag`, `image_digest` |
| Generation | `dockerfile`, `dockerignore`, `oci_config_json`, `oci_labels`, `oci_annotations`, `json_escape` |
| Health | `Healthcheck.http`, `Healthcheck.exec`, `validate_healthcheck`, `healthcheck_command`, `dockerfile_healthcheck`, `compose_healthcheck`, `k8s_probes` |
| Manifest | `Manifest.new`, `validate_manifest`, `has_errors`, `format_issues`, `parse_manifest_json`, `manifest_to_json` |
| Rollback | `rollback_plan`, `rollback_plan_in_namespace`, `render_rollback_plan` |
| Executor | `deploy_local`, `deploy_local_checked`, `rollback_local`, `current_release`, `probe_loopback_health`, `LocalDeploy` |

## Fail-closed input rules (breaking)

Inputs that used to slip through are now refused by the
generators and `validate_manifest`:

- No `$` variable expansion, spaces, or flags in unquoted
  Dockerfile fields (`USER`, `WORKDIR`, `COPY` paths,
  `binary_path`); no traversal (`../../etc`, `/usr/../etc`) and
  no copy destinations in system directories (`/etc/passwd`,
  `/bin`, `/usr/lib`, ...). Install under `/usr/local`, `/opt`,
  `/srv`, or the app directory instead.
- Copy sources name specific files: no globs (`*`, `*.pem`), no
  `.`/`./` whole-context copies, and no secret files in any case
  (`.ENV`, `id_rsa`, `*.key`, `credentials`, names containing
  `secret`/`password`). Copy a named directory (`assets`) rather
  than `.` or `assets/*`. Copy sources, destinations, `workdir`,
  and `binary_path` may be **UTF-8** (`café`, `日本語`, a Cyrillic
  app directory): every denylist check runs on the normalized
  form (homoglyph/fullwidth letters folded to the Latin they
  render as), so a Cyrillic `.env`, `secret`, `id_rsa`, or `/etc`
  is still refused as the name it imitates, while a genuinely
  non-Latin name is judged on its own components. Spaces,
  controls, format/bidi/combining characters, and private-use
  code points in paths are refused.
- The user must be `name[:group]` or `uid[:gid]` with a non-root
  user **and** group (`10001:0` and flag-like users are refused);
  entrypoint/cmd arguments must be non-empty and single-line.
- Secret literals are refused by name (`SIGNING_KEY`,
  `MY_PASSWD`, `REDIS_URL`, `BASIC_AUTH`, ...), by
  credential-shaped value in env values, labels, `source`,
  entrypoint/cmd arguments, and healthcheck command/path, and as
  literal `secret_refs` values. The value scan is
  normalization-aware (breaking for values that previously
  slipped through): percent-encoding, `\uXXXX`/`\xXX`/HTML
  entity escapes, zero-width splicing, homoglyph/fullwidth
  letters, separator-split prefixes, base64/hex wrapping,
  sensitive query or assignment pairs (`?token=...`,
  `password=...`, `--password hunter2`), URL userinfo,
  `Authorization: Basic ...`, modern provider token prefixes
  (`sk-ant-`, `AIza`, `hf_`, `npm_`, webhook URLs, Telegram bot
  tokens, ...), generic three-part JWTs, XML element assignments
  (`<password>...</password>`), leetspeak keys (`p@ssw0rd=`),
  combining-mark splicing, `\u{...}` escapes, and high-entropy
  mixed-class token runs are decoded and rescanned. Use
  `secret_refs` for everything secret; labels and arguments are
  published with the image. This is a heuristic, not a proof
  that a value is safe.
- Custom `org.opencontainers.*` labels are refused (and dropped
  by `oci_labels`): version/revision/source/created/title come
  only from the manifest fields.
- Mutable image tags are refused in any case (`latest`,
  `Latest`, `LATEST`) for base images and production images.

## Tests

```bash
blood test --release
scripts/release-gate.sh --with-tests
```

76 tests cover naming and truncation collisions, image-reference
parsing, healthcheck validation and all three renderers, Dockerfile
escaping/injection refusal, OCI config, production vs preview
validation rules, secret handling, all rollback strategies and their
refusals, strict manifest JSON parsing including Unicode escapes,
UTF-8 paths with homoglyph refusal, the strengthened credential
scan, and the local executor end-to-end (deploy/switch/rollback,
tamper and symlink refusal, and the loopback health gate against
a real local listener).

## Limits

Honest boundaries of this package, as of 0.2.0:

- **Local deploy only.** The executor deploys rendered artifacts
  to a local filesystem root and switches a `CURRENT` pointer. It
  does not build or push images, pull from a registry, start,
  stop, or supervise processes, allocate ports, provision TLS or
  DNS, run migrations, or talk to Kubernetes/Compose/a cloud API.
  `rollback_plan` output is a kubectl plan for your tooling to
  execute; `rollback_local` executes only the local pointer
  switch. A process supervisor (systemd, Compose, k8s) must still
  run the binary and restart it onto the new release.
- **Health gate scope.** `probe_loopback_health` dials 127.0.0.1
  only, plain HTTP, one request, status line only. It proves
  something on loopback answered 2xx on the health path at that
  moment — not that the new release is the thing answering, and
  not readiness of dependencies. Exec healthchecks cannot be
  probed this way. `deploy_local` (unchecked) has no gate at all.
- **Filesystem trust.** The deploy root and its parents must be
  writable only by the deploying account. The executor refuses
  symlinked components and verifies readbacks, but the Fs
  capability has no dir-fd/renameat, so a parent swapped in the
  final verify-to-rename window by an attacker who can already
  write the parent is a residual (the same class as other
  Bloodstack filesystem tools). The deploy lock is advisory
  `flock`-style: it excludes cooperating deployers, not writers
  who ignore it. Old releases are never pruned automatically.
- **Secret scan is a heuristic.** It is normalization-aware and
  broad (encodings, homoglyphs, provider prefixes, JWT/entropy
  shapes), but no heuristic proves a value is safe: a novel token
  format, a low-entropy password under an innocent name, or a
  secret split across fields can pass. Keep secrets in
  `secret_refs`; treat a clean scan as "nothing recognized",
  never as a guarantee. Values over 64 KiB are refused unscanned.
- **Renderer inputs are caller facts.** Image references, layer
  `diff_ids`, domains, and timestamps are validated for shape,
  not verified against a registry or clock. The OCI `Healthcheck`
  block is a Docker extension strict OCI consumers ignore. COPY
  sources cannot be `lstat`-ed by the pure renderers, so a
  symlinked build-context source can still drag its target into
  an image — verify the context (`find . -type l`) before
  building, as the generated `.dockerignore` says.
- **Paths.** UTF-8 paths are allowed, but spaces are not (unquoted
  Dockerfile fields), health paths stay ASCII URL paths, and
  names that normalize to a refused name are refused even when
  the on-disk name is technically different.
- **Not published yet.** No release tag exists; the version above
  is a local development version and the API may still change
  before the first tag.

## License

MIT. See [LICENSE](LICENSE).
