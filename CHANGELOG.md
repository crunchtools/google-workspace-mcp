# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [1.0.5] - 2026-11-25

### Security

- Four packages upstream v1.21.2's lock pins with critical advisories are
  forced past them: certifi 2026.10.18, authlib 1.9.0, anyio 4.14.2,
  pyjwt 2.14.0, with `pip check` in the build.
- Upstream's `.github/` and `uv.lock` no longer ship in `/app/source`. The
  former's `pypa/gh-action-pypi-publish@release/v1` (GHSA-5xjx-3w67-w9x9,
  critical) failed the grype gate; neither is read at runtime.

### Changed

- Gatehouse triage gets `review_result` from the review job, so a pull request
  whose review died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo; this
  image sets no `version` label of its own, so the check is inert here.

## [1.0.4] - 2026-11-11

### Fixed

- The image starts in OAuth 2.1 mode, as gloval runs it: `/app/.local`, where
  FastMCP's GoogleProvider keeps its client registry, is owned by the runtime
  user. The first `:main` exited at startup with `Permission denied`. The boot
  gate now runs with production's settings and the image's own HOME, and
  waits on the image's HEALTHCHECK (in OAuth 2.1 mode `/mcp` needs a real
  Google token).

### Changed

- Container builds moved to constitution v1.39.3's `container-release.yml`:
  build once per PR, boot-gate the digest, promote by `skopeo copy --all --preserve-digests`. `:latest`
  now moves only on a `v*` tag. Quay.io is the only registry; GHCR dropped.
- Containerfile installs dependencies from upstream's `uv.lock` with `--no-deps`
  (RT#1564); inherits constitution v1.39.3.
- Added the per-repo constitution as a v1.18.0 manifest (Forked MCP Server):
  upstream, deployment, packaging patches and deviations only.
- Constitution validation pinned to v1.18.0 via `constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

### Fixed

- A `.trivyignore` change now rebuilds the image; the push path filter
  skipped it, leaving main's last build red after #13 merged.

### Security

- Trivy ignores CVE-2026-97687 and CVE-2026-97689 in urllib3 2.7.0 vendored
  inside the Hummingbird base image's pip, which the image never runs; the
  venv's own urllib3 is 2.8.0.

## [1.0.3] - 2026-09-20

### Security

- Added `.trivyignore` for GHSA-6v7p-g79w-8964 (msgpack 1.1.2) and
  CVE-2025-47273 (setuptools 70.3.0). v1.0.2 removed pip from this repo's own
  venv, but the same two CVEs are also baked into the runtime base image
  itself (`quay.io/hummingbird/python:3.13`'s own vendored pip at
  `/usr/local/lib/python3.13/site-packages`), which this repo does not build
  and cannot patch -- the runtime stage is distroless with no shell to strip
  it. Confirmed unreachable: not on PATH, never invoked, no lazy install or
  package-index call anywhere in this image. Accepted by Scott (2026-09-20);
  see `.trivyignore` for the full justification. Revisit if Hummingbird ships
  a base image without the stale vendored pip.

## [1.0.2] - 2026-09-20

### Security

- v1.0.1's msgpack/setuptools bump didn't actually close the Trivy gate: the
  vulnerable versions Trivy flagged (msgpack 1.1.2, setuptools 70.3.0) were
  never the top-level packages -- they're pip's OWN internally vendored
  copies (`pip/_vendor`, pinned in `pip/_vendor/vendor.txt`), frozen inside
  pip 26.2 itself and untouched by `pip install --upgrade`. Confirmed by
  building the image locally and inspecting the venv directly. Since this
  image never runs pip at runtime (the venv is built once in the builder
  stage; the runtime stage only execs main.py), the fix is to strip pip out
  of the shipped venv entirely -- removing the vulnerable code rather than
  papering over the finding, and incidentally fixing an actual violation of
  this Containerfile's own "no build tools in the runtime image" intent.
  Verified: no `pip` package, dist-info, or `_vendor` tree remains anywhere
  in the built image; the app's own msgpack (1.2.2) and setuptools (84.0.0)
  still import cleanly; `main.py` still parses.

## [1.0.1] - 2026-09-20

### Security

- Bumped `msgpack` 1.1.2 -> 1.2.1+ (GHSA-6v7p-g79w-8964, HIGH: out-of-bounds
  read/crash on Unpacker reuse after an error) and `setuptools` 70.3.0 ->
  78.1.1+ (CVE-2025-47273, HIGH: path traversal in PackageIndex). Neither
  is a direct dependency pinned by this repo -- upstream's pyproject.toml
  only requires `setuptools>=61.0` and doesn't pin msgpack at all, so pip
  resolved older transitive versions at build time. Force-upgraded both
  post-install in the Containerfile; upstream's loose constraints don't
  fight the resolver. Verified: image builds clean, both packages report
  the new versions at runtime, and `main.py` still imports without error.

## [1.0.0] - 2026-09-20

First tagged release. This image has been running in production since
before it had version control; this release marks the current state as
the baseline going forward.
