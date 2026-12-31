# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## Unreleased

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.1.0] - 2026-12-31

### Added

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
