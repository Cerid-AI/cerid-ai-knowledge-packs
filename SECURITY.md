# Security

This repo is the **distribution point** for Cerid AI knowledge packs: `.tar.gz`
release assets, each a `pack.json` manifest plus a `content/` tree, verified
by sha256 at install. Build recipes, source adapters, and the harness live
upstream in [`Cerid-AI/cerid-ai`](https://github.com/Cerid-AI/cerid-ai).

## How to report

Report privately via GitHub private vulnerability reporting:

<https://github.com/Cerid-AI/cerid-ai-knowledge-packs/security/advisories/new>

That is this repo's Security tab, **Report a vulnerability**. Never report a
vulnerability in a public issue, PR, or discussion.

## Where to send what

- **Release integrity, here** — a release asset whose sha256 does not match
  the published value; a tampered or malicious tarball or `pack.json` manifest
  (for example path traversal in the archive, an executable payload, or a
  manifest that misstates the license); or anything else that compromises
  release integrity.
- **Installer, build pipeline, adapters, or harness** — vulnerabilities in
  those belong upstream in
  [`Cerid-AI/cerid-ai`](https://github.com/Cerid-AI/cerid-ai). Report them
  privately via that repo's own security advisory route:
  <https://github.com/Cerid-AI/cerid-ai/security/advisories/new>.
- **Licensing or content accuracy** — not a security issue. Follow
  [CONTRIBUTING.md](CONTRIBUTING.md).

## Supported versions

The latest release only.

## What to include

- Pack id
- Release tag
- The observed and expected sha256, if relevant
- Reproduction steps
