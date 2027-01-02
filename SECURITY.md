# Security Policy

`bloodstack-deploy` (`bloodstack_deploy`) — Preview deploy tooling in pure Blood: Dockerfile/OCI config generation, preview environment naming, healthchecks, rollback plans, and deploy manifest validation.

This package follows the
[Bloodstack umbrella security policy](https://github.com/0xLulzSec/bloodstack/blob/main/SECURITY.md).
Where this file is stricter, this file wins for this package.

Blood is early pre-alpha, and this package inherits that reality.
This package uses no cryptography or TLS; nothing here is audited
or certified. It validates the shape of `sha256:` digest strings; it
does not hash artifacts or verify signatures.
Do not treat a green test or lint result from this package as a
security audit of your own code.

## Reporting a vulnerability

> Private security contact: anonymous@rebirth666.com

**Do not open a public issue for a security vulnerability.**

Report it privately through GitHub private vulnerability reporting
for this repository:
<https://github.com/0xLulzSec/bloodstack-deploy/security/advisories/new>

A useful report includes:

- the package name and exact version, and the Blood toolchain version
  (`blood --version`);
- the affected component and the security property that fails;
- a minimal reproduction: code, configuration, and steps;
- the impact you observed, and the conditions needed to trigger it.

Please do not include real credentials, tokens, or private data from
third parties. Redact secrets and use synthetic values.

## Responsible disclosure

- Coordinated-disclosure window: **90 days** from the private report,
  or until a fix is released, whichever comes first. If a fix needs
  longer, maintainers will say so in the private thread and agree a
  new date with the reporter.
- Do not access, modify, or exfiltrate data that is not yours while
  testing. Test against your own installation and your own data.
- Do not run denial-of-service tests against infrastructure you do
  not own.
- Good-faith reporters are credited in the advisory and changelog,
  unless they ask not to be named.
- There is currently **no paid bug-bounty program**.

## What to expect from maintainers

Targets for an independently maintained project, not an SLA:

| Step | Target |
|---|---|
| Acknowledge a private report | within 7 days |
| Confirm or dispute the issue, with reasoning | within 14 days |
| Fix released, or a dated plan shared with the reporter | within 90 days |
| Public advisory with the fix | together with the fixed release |

## Supported versions

| Scope | Supported |
|---|---|
| This package | The **latest released version**, on the Blood toolchain version stated in its release notes. |
| Older releases | **Not supported.** Security fixes land in a new release; upgrade to the latest. |
| Unreleased branches and forks | Not supported. |
| Before the first tag | Only the current `main`; no version is labeled shipped. |
| Blood itself | Upstream — report toolchain vulnerabilities to the Blood project. |

## Declared surface

- Capabilities (`caps`): none declared (`caps: []`); the pure renderers need none, and the local executor runs only with caller-granted `[.Fs, .Net, .Clock]` (Net is used solely for the 127.0.0.1 health probe). `test_caps` additionally covers its own tests
- FFI / native bridges: none
- Dependencies: none (`deps: []`)
- External services / data leaving the machine: none. The local
  executor writes only under a caller-chosen local root and its
  health probe dials 127.0.0.1 only; it does not build images,
  push to a registry, or talk to an orchestrator — the caller
  owns those steps

Generated Dockerfiles, OCI configs, names, and rollback plans are
text for the caller to review and execute elsewhere; the local
executor deploys those artifacts to a local root as documented
in the README (including its Limits section). A manifest this
package validates is only as trustworthy as the facts the caller fed
it (image references, layer digests, domains); validation here is not
proof an image is safe to deploy, and secrets must never be baked
into generated config or preview names.

Anything beyond this declared surface is a defect; report it as above.

## Scope

In scope: this package's code and its published release artifacts.
Out of scope: the Blood toolchain itself (report upstream),
third-party services this package merely connects to, and
vulnerabilities that require an attacker to already control the
machine, the deployment environment, or the application's own
secrets. When in doubt, report privately and let maintainers triage.
