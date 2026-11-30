# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Fixed

- Preserve intentionally paused schedules when editing task content. Before taking a workflow offline, record which schedules are active and restore only those schedules.

### Added

- `ds_patch_task_content` (internal feature version v2.0.20): exact SQL/SHELL
  replacement with a read-only diff preview, unique-match validation,
  `expected_version` optimistic concurrency control, and post-write content verification.
- `ds_complement_data(dry_run=True)` returns planned business/schedule dates,
  candidate payload formats, and requested parallelism without submitting work.
- Backfill `worker_group` and `parallelism` parameters, strict input validation,
  and explicit `planned_*` versus `actual_parallelism="not_observed"` semantics.
- Bounded `error_only` / `grep` task-log context scans with continuation cursors.

### Changed

- `ds_modify_workflow_dag` and `ds_update_task_param` now support
  `expected_version` and `timeout_seconds`. The budget covers login, project
  resolution, reads, writes, release/schedule recovery, and verification.
- Workflow writes are read back before success is reported. Write timeouts return
  `unknown`; post-write recovery or verification failures return
  `partially_applied`, and neither is blindly retried.
- `ds_get_latest_failure_log` selects failures by end/start time rather than API
  ordering and reuses the bounded log scanner for error context.

### Verified

- Ruff lint/format, Bandit, NOTICE validation, and package build all pass.
- 40 non-E2E tests plus 6 subtests pass; wheel installation and import
  report package and metadata version `0.4.0`.
- Local Docker MCP smoke: 29/29 checks pass. MCP client `2.3.0` and legacy
  client `1.29.0` both complete `tools/list` against the same MCP 2.0 server.

---

## [0.3.1] - 2026-08-28

### Added

- **MCP Registry publishing** (#20): `server.json` manifest plus a
  `publish-registry` job in `release.yml`, gated on `needs: build-and-push` so
  publication cannot race the image push it depends on. A separate manual
  `publish-registry.yml` covers recovery, and re-checks that the versioned
  `ghcr.io` image exists and carries the
  `io.modelcontextprotocol.server.name` ownership label before publishing.
  Authentication uses GitHub OIDC (`login github-oidc`); `server.json` is
  validated against its declared schema before `publish` so a rejected
  manifest fails the build instead of leaving a tag with nothing published.
- MCP 2026-07-28 stateless protocol support through the MCP Python SDK 2.x
  (#22).
- CI compatibility coverage for both an MCP 1.29 legacy client and an MCP 2.0
  client against the same HTTP server (#22).
- **E2E integration tests** driven by docker-compose against a real
  DolphinScheduler standalone server (#15), with read-only module coverage and
  a forced-404 unit test pinning the monitor endpoint fallback order.
- **Community case-study gallery** under `cases/` (#24), with six accepted
  studies: release-gate recovery (#38), safe weekday schedule change (#39),
  human-gated project cleanup (#41), request-scoped team isolation (#46), and
  nightly-ETL / incident firefighting (#40).
- DeepWiki badge in the README (#18).

### Changed

- Replaced the private FastMCP/session-manager integration with the public
  `MCPServer.streamable_http_app()` API (#22).
- HTTP runs statelessly. MCP 2.0 requests never receive `Mcp-Session-Id`;
  legacy clients remain supported by a per-request compatibility transport
  (#22).
- Raised the runtime dependency floor to `mcp>=2,<3`, `anyio>=4.9`,
  `uvicorn>=0.31.1`, and `pydantic>=2.13.4` (#22, #35).
- Monitor and user tools now target the current DolphinScheduler endpoints
  (`/monitor/{nodeType}`, `/users/list-all`) and fall back to the legacy
  lowercase paths on `404`, so 3.2.1 and 3.2.2+ deployments both work from one
  code base (#36).
- Expanded the README quick start and use-case sections (#37), and documented
  the DolphinScheduler compatibility target.
- CI action bumps: `actions/checkout` 4 → 7 (#29),
  `actions/setup-python` 5 → 7 (#48), `actions/upload-artifact` 4 → 7 (#28),
  `docker/setup-qemu-action` 3 → 4 (#32), `docker/login-action` 3 → 4 (#31),
  `docker/setup-buildx-action` 3 → 4 (#30),
  `docker/build-push-action` 6 → 7 (#47),
  `docker/metadata-action` 5 → 6 (#49), `pytest` floor → 7.4.4 (#34).

### Fixed

- Request authentication context is now restored after every HTTP request so
  credentials cannot carry over to a later unauthenticated request (#22).
- The `io.modelcontextprotocol.server.name` label now sits on the final
  runtime stage of the Dockerfile. On the `builder` stage it was absent from
  the image actually pushed to `ghcr.io`, which is the one the registry
  inspects to verify namespace ownership (#20).
- `server.json` advertises the endpoint the container really serves,
  `http://localhost:8001/mcp/`, matching `MCP_PORT=8001`, `EXPOSE 8001`, and
  the documented trailing slash (#20).
- The `workflow_dispatch` version input is passed through `env:` and validated
  against a `MAJOR.MINOR.PATCH` pattern rather than interpolated into a shell
  script, closing a script-injection path in a job that holds
  `id-token: write` (#20).

The HTTP endpoint remains `/mcp/`, and stdio behavior is unchanged.

---

## [0.3.0] - 2026-08-10

### Added

- **Release workflow** (`.github/workflows/release.yml`): publishes multi-arch (`linux/amd64` + `linux/arm64`) images to `ghcr.io/iflytek/dolphin-mcp-pilot`
  - `push` tag `v*.*.*` → semver tags (`<version>`, `<major>.<minor>`, `<major>`) + `latest` on stable releases
  - `push` to `main` → `:<git-sha-long>` traceable pre-release builds
  - `pull_request` → build-only (catches Dockerfile breakage without publishing)
  - `workflow_dispatch` → manual runs with optional tag override
- **Docker HEALTHCHECK**: stdlib-socket probe against `127.0.0.1:8001` (30s interval, 5s timeout, 10s start period, 3 retries) — zero extra dependencies
- **OCI metadata labels**: `org.opencontainers.image.{title,description,licenses}` set in the image for catalog indexing

### Changed

- **Multi-stage Docker build**: dependencies installed into a venv in the `builder` stage and copied into the slim runtime stage — image content size drops to ~60MB
- **Non-root runtime**: container now runs as `dolphin_mcp` (UID/GID `1001:1001`) with source files `COPY --chown`-ed at build time
- **Leaner build context**: `.dockerignore` now excludes `tests/`, `docs/`, `examples/`, `scripts/`, `.github/`, `.claude/`, `.ruff_cache/`, and cache directories
- **CI bumps**: `actions/checkout` v4 → v7, `actions/setup-python` v5 → v7 (Dependabot)

### Fixed

- **Package metadata**: replaced stale `your-org` placeholder with `iflytek` in `pyproject.toml` and `README*.md` URLs
- **Setuptools deprecations**: migrated `project.license` from deprecated TOML table `{ text = "Apache-2.0" }` to SPDX string `"Apache-2.0"`; removed `License :: OSI Approved :: Apache Software License` classifier; bumped `setuptools>=68` → `setuptools>=77`

### Docker Compose upgrade (issue #11)

- **`docker-compose.yml`** rewritten as a production-ready reference:
  - Default `dolphin-mcp-pilot` service pulls from `ghcr.io/iflytek/dolphin-mcp-pilot:${IMAGE_TAG:-latest}`
  - `dolphin-mcp-pilot-dev` service under `profiles: ["dev"]` builds from local Dockerfile and mounts `./dolphin_mcp_pilot` read-only
  - Explicit `healthcheck`, `logging` (json-file, `max-size`/`max-file`), and `deploy.resources` (CPU/memory limits + reservations)
  - Shared config factored via YAML anchors (`x-common`) to keep prod and dev in sync
  - Container port fixed at 8001 (matches Dockerfile HEALTHCHECK); `MCP_PORT` only controls host-side port mapping
- **`.env.example`** extended with Compose-tunable variables: `IMAGE_TAG`, `LOG_MAX_SIZE`, `LOG_MAX_FILE`, `CPU_LIMIT`, `MEMORY_LIMIT`, `CPU_RESERVATION`, `MEMORY_RESERVATION`
- **`README.md` / `README.zh-CN.md`** Option A rewritten as a Docker Compose quickstart (prepare `.env` → `docker compose up` → verify `healthy`); dev mode documented alongside

### Documentation overhaul (issue #13)

- **`README.md`**: 384 → 93 lines — slim OSS landing-page structure (Why / Features / Quick Start / Documentation table / What's new / Contributing / License)
- **`README.zh-CN.md`**: 386 → 90 lines — full Chinese translation (was ~95% English); matches English README structure with centered badges + CI badge
- **4 new `docs/` files** (content extracted from README):
  - `docs/FEATURES.md` — feature comparison vs `ocean-zhc/dolphinscheduler-mcp` + tool categories
  - `docs/INSTALLATION.md` — install options (Docker/source/package), run modes, packaging
  - `docs/CONFIGURATION.md` — environment variables, auth options, Compose tunables
  - `docs/CLIENT_CONFIG.md` — MCP client setup (CodeBuddy, Claude Desktop, etc.), multi-tenant auth
- **`docs/DEPLOYMENT.md`** rewritten to reflect PR #12 compose setup (dev profile, resource limits, healthcheck, MCP_PORT host-only convention)
- **13 bug fixes**: 6 broken links (`DEPLOYMENT.md` → `docs/DEPLOYMENT.md`), 3 `your-org` → `iflytek` placeholders, 1 `your-registry/` → `ghcr.io/iflytek/`, 3 `DS_BASE_URL` → `DS_URL` in FAQ, 1 port `8080` → `8001` in FAQ, 14 `docker-compose` v1 CLI → `docker compose` v2
- **LICENSE**: replaced stub with full Apache-2.0 text (copyright iFlytek Co., Ltd.)
- **`docs/PROPOSAL.md`**: added "internal governance document" note

---

## [0.2.0] - 2026-07-29

### Added

- **Guided troubleshooting**: `ds_list_process_instances` now attaches a `next_action` hint to RUNNING/FAILURE instances, pointing agents to `ds_list_task_instances` for detailed node inspection (v2.0.19)
- **58 tools** covering all DolphinScheduler operations (up from 53 in v0.1.0)
- **Navigational help**: `ds_help()` tool for category-based tool discovery
- **Raw API passthrough**: 4 tools (GET/POST/PUT/DELETE) for uncovered scenarios

### Changed

- **Reliable serial backfill**: `ds_complement_data` with `RUN_MODE_SERIAL` now uses `complementStartDate`/`complementEndDate` range format to ensure day-by-day execution order (v2.0.18)
- **Flexible task updates**: `ds_update_task_param` accepts both `snake_case` and `camelCase` field names (e.g., `pre_statements` or `preStatements`) (v2.0.17)
- **Enhanced timeout control**: Added missing timeout fields (`timeout`, `timeoutFlag`, `timeoutNotifyStrategy`) to `ds_update_task_param` (v2.0.17)

### Fixed

- **Backfill ordering bug**: Serial complement data no longer generates instances in random order (v2.0.18)
- **Field compatibility**: Resolved issues with `preStatements` field name variations (v2.0.17)

### Documentation

- Migrated to standard open source project structure
- Added `CONTRIBUTING.md` with contribution guidelines
- Added `OWNERS` file for project governance
- Reorganized docs into `docs/` directory
- Enhanced README with Landscape ecosystem attribution

---

## [0.1.0] - 2025-12-xx

### Added

- Initial release with 53+ tools
- Support for stdio / SSE / HTTP transports
- Dual authentication modes (header token / username+password)
- Docker and docker-compose deployment
- Examples for Claude Desktop and CodeBuddy integration

---

## Version Numbering

- **Major version (X.0.0)**: Breaking API changes
- **Minor version (0.X.0)**: New features, backward compatible (quarterly)
- **Patch version (0.0.X)**: Bug fixes, backward compatible (monthly)
