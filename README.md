# bloodstack-deploy

Preview deploy tooling in **pure Blood Lang**: preview environment
naming, Dockerfile and OCI image-config generation, healthchecks,
rollback plans, and deploy manifest validation. No FFI and no
dependencies.

Everything is a pure function from values to text or validation
issues. This package does **not** build images, push to a registry,
or talk to an orchestrator — the caller owns those steps and feeds
this package the facts (image references, layer digests, domains).

## Install

Vendor the package and add it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_deploy", source: .Path("../bloodstack-deploy") }
```

Tested with Blood toolchain 0.0.28.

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

Run the bundled demo with `blood run` in this directory: it names a
preview environment, validates a production manifest, and prints the
Dockerfile, OCI config, and a canary rollback plan.

## Preview environment naming

`preview_env(app, branch, pr, domain)` returns a `Preview`:

| Field | Example |
|---|---|
| `env_name` / `namespace_name` | `preview-shop-api-pr-42-feat-user-profile` |
| `hostname` | `preview-shop-api-pr-42-feat-user-profile.preview.example.com` |
| `url` | `https://…preview.example.com` |
| `image_tag` | `preview-shop-api-pr-42-feat-user-profile-54e83c97` |

- Branch names are slugified (lowercase, dashes, no leading/trailing
  dash). A pull-request number, when given, is embedded as `pr-<n>`.
- `env_name` is capped at the 63-byte DNS label limit. When a name
  must be cut, the tail is replaced with a hash of the full name, so
  two long branches sharing a prefix still get different
  environments. The hash is FNV-1a — deterministic name
  disambiguation, not a security digest.
- `image_tag` always carries that hash, so a rebuilt preview never
  silently reuses another branch's tag.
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
`.dockerignore` that keeps `.env*`, `.git`, logs, and WAL files out.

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
title always, plus version, revision, source, and created when set,
merged over any custom `labels`.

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
- Env names are valid; secret-looking variables
  (`*_PASSWORD`, `*_SECRET`, `*_TOKEN`, `*_API_KEY`, `*_PRIVATE_KEY`)
  holding literal values are errors — use `secret_refs`
  (`"name"` or `"name:key"`, duplicates refused).
- Domain is a hostname; preview TTL is at most 720h (warning past
  168h, and when a preview has no TTL at all).
- Healthcheck validity and port agreement, non-root user (error in
  production), absolute `binary_path`, non-empty entrypoint, label
  keys, `diff_ids` digests, known architecture/OS.

Manifests round-trip through JSON: `manifest_to_json(m)` and
`parse_manifest_json(text)`. The parser is strict — duplicate keys,
unknown fields, wrong types, fractional or negative numbers for
integer fields, and trailing content are errors, never silent
defaults. See [examples/manifest.json](examples/manifest.json).

## Rollback plans

`rollback_plan(manifest, current_image, previous_image, strategy)`
with strategy `canary`, `blue-green`, or `recreate` returns ordered
`RollbackStep`s (title, command, verify note, timeout);
`render_rollback_plan(plan)` renders Markdown.

- The previous image **must be digest-pinned**: rolling back to a
  mutable tag can land on bits that never ran before. Identical
  current/previous images and unknown strategies are refused.
- Every plan freezes deploys, snapshots the current deployment,
  health-gates the previous version, and unfreezes while recording
  what was rolled back from.
- Commands assume `kubectl`, a deployment and service named after
  `app`, and a container named `app`. `blue-green` additionally
  assumes a `<app>-green` deployment and a `version` service selector
  label. Adapt the commands to your platform before running them;
  this package generates the plan, it does not execute it.

## API summary

| Area | Calls |
|---|---|
| Naming | `slugify`, `short_hash`, `preview_env`, `image_tag_for`, `is_preview_expired`, `is_dns_label`, `is_hostname`, `is_env_name` |
| Image refs | `is_image_ref`, `is_digest`, `is_pinned_image`, `image_tag`, `image_digest` |
| Generation | `dockerfile`, `dockerignore`, `oci_config_json`, `oci_labels`, `oci_annotations`, `json_escape` |
| Health | `Healthcheck.http`, `Healthcheck.exec`, `validate_healthcheck`, `healthcheck_command`, `dockerfile_healthcheck`, `compose_healthcheck`, `k8s_probes` |
| Manifest | `Manifest.new`, `validate_manifest`, `has_errors`, `format_issues`, `parse_manifest_json`, `manifest_to_json` |
| Rollback | `rollback_plan`, `render_rollback_plan` |

## Tests

```bash
blood test
```

35 tests cover naming and truncation collisions, image-reference
parsing, healthcheck validation and all three renderers, Dockerfile
escaping/injection refusal, OCI config, production vs preview
validation rules, secret handling, all rollback strategies and their
refusals, and strict manifest JSON parsing including Unicode escapes.

## License

MIT. See [LICENSE](LICENSE).
