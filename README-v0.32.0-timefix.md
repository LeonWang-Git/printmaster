# PrintMaster v0.32.0 - SQLite Timestamp Compatibility Fixes

## 1. Project Overview

This is a custom maintenance build based on the official PrintMaster Server v0.32.0 source code.

This maintenance branch contains two SQLite timestamp compatibility fixes and one Admin Web UI layout fix: the original device timestamp scanning issue, a separate metrics timestamp parsing issue, and clipped row action buttons in the Users and Tenants management tables.

This is an independent community modification. It is not an official release from PrintMaster-Org.

| Item | Value |
|---|---|
| Upstream project | [Printmaster-Org/printmaster](https://github.com/Printmaster-Org/printmaster) |
| Base version | Server v0.32.0 |
| Base commit | `27bbb310ce6efc4b06bc3dc8661c1410d2624e4b` |
| Custom branch | `fix/v0.32.0-sqlite-time` |
| Latest published image tag | `ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.3` |
| GitHub Fork | https://github.com/LeonWang-Git/printmaster |
| GHCR visibility | Public |
| Image digest | `sha256:82f52de8cfde87b52c695a3746e93f96f5f3ac58bf6a70eae185c579d5838f35` |
| SQLite driver | `modernc.org/sqlite v1.61.0` |

## 2. Original Problem

After printer agents reported device information, opening a printer/device details page resulted in an HTTP 500 error.

The server log reported an SQLite timestamp scanning error:

```text
sql: Scan error on column index 13, name "first_seen":
unsupported Scan, storing driver.Value type string into type *time.Time
```

Investigation showed that some timestamp values were stored in SQLite using strings such as:

```text
2026-11-28 03:52:23.2979367 -0500 -0500
```

This timestamp representation was not successfully parsed by the SQLite driver when the application attempted to scan the value into Go's `time.Time` type.

The issue affected device timestamp fields including:

- `first_seen`
- `created_at`
- `last_seen`

Repairing existing database records alone was not a permanent solution because newly reported or updated device records could introduce the problematic timestamp representation again.

## 3. Root Cause Investigation

The investigation identified a timestamp format compatibility issue between:

- PrintMaster's Go application code
- The `modernc.org/sqlite` driver
- Timestamp values stored in SQLite

The original SQLite connection string did not explicitly configure the driver's time format or timezone.

This custom modification adds explicit SQLite time-format and UTC timezone parameters to the database connection string.

## 4. Code Changes

For release `.1`, one application source file was modified:

```text
server/storage/sqlite.go
```

### Original connection string

For file-based databases:

```go
connStr += fmt.Sprintf("?_busy_timeout=%d&_journal_mode=WAL&_synchronous=NORMAL&_cache_size=-64000&_foreign_keys=ON&_txlock=immediate", busyTimeoutMS)
```

For in-memory databases:

```go
connStr += fmt.Sprintf("?_busy_timeout=%d&_foreign_keys=ON", busyTimeoutMS)
```

### Modified connection string

For file-based databases:

```go
connStr += fmt.Sprintf("?_busy_timeout=%d&_journal_mode=WAL&_synchronous=NORMAL&_cache_size=-64000&_foreign_keys=ON&_txlock=immediate&_time_format=sqlite&_timezone=UTC", busyTimeoutMS)
```

For in-memory databases:

```go
connStr += fmt.Sprintf("?_busy_timeout=%d&_foreign_keys=ON&_time_format=sqlite&_timezone=UTC", busyTimeoutMS)
```

### Added parameters

| Parameter | Purpose |
|---|---|
| `_time_format=sqlite` | Configures the SQLite driver's time serialization format |
| `_timezone=UTC` | Configures UTC timezone handling |

No database schema changes or printer-agent source changes were made.

### Release .2 - Metrics timestamp parser

Release `.2` addresses a separate timestamp parsing problem discovered after the `.1` fix.

SQLite aggregate and window queries can return timestamp values as strings, including:

```text
2026-11-28 08:52:23.2574249+00:00
```

The original `parseMetricTimestamp` function did not recognize this representation.

The following files were changed:

```text
server/storage/telemetry.go
server/storage/telemetry_test.go
```

The parser now supports:

- RFC3339Nano timestamps.
- SQLite timestamp strings with ISO timezone offsets.
- Legacy Go timestamp strings with timezone and offset representations.
- Timestamps without fractional seconds.

A new `TestParseMetricTimestamp` test covers supported formats and invalid input.

No database schema changes or printer-agent source changes were made.

### Admin Web UI - Users and Tenants action buttons

A separate UI layout issue affected the Admin management tables.

The Users and Tenants tables use fixed table layout. Their Actions columns
were configured with a width of `1%`, which caused the columns to become
too narrow. The action buttons extended beyond their cells and were clipped.

The following file was changed:

```text
server/web/style.css
```

The fix applies table-specific widths without changing the shared
`.simple-table` or `.actions-col` rules:

| Table | Action column width |
|---|---:|
| Admin → Users | `140px` |
| Admin → Tenants | `440px` |

No JavaScript behavior, API, database schema, or printer-agent code was
changed by this UI fix.

This UI fix was included in the formal release `v0.32.0-timefix.3`,
which has been published to GitHub Container Registry (GHCR).

## 5. Build Instructions

Build the `.2` custom Docker image from the repository root, using the
`v0.32.0-timefix.2` source tag:

```bash
git checkout v0.32.0-timefix.2

sudo docker build \
  --build-arg VERSION=0.32.0-timefix.2 \
  --build-arg BUILD_TIME="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg GIT_COMMIT=b1559598c7630a1dc440db533bcbc9188a739e2c \
  --build-arg BUILD_TYPE=release \
  -t ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.2 \
  -f server/Dockerfile \
  .
```

Docker Compose example:

```yaml
services:
  printmaster-server:
    image: ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.2
```

Keep the original official image available as a separate image tag if
rollback is required.

## 5.1 Published Docker Images

The custom images are published publicly through GitHub Container
Registry (GHCR).

### Current release: v0.32.0-timefix.3

**Image:**

```text
ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.3
```

**Pull command:**

```bash
docker pull ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.3
```

**Image digest:**

```text
sha256:82f52de8cfde87b52c695a3746e93f96f5f3ac58bf6a70eae185c579d5838f35
```

**Build information:**

| Item | Value |
|---|---|
| Git tag | `v0.32.0-timefix.3` |
| Git commit | `288726a52f033db3a10aee79c3bcac4651f46720` |
| Build type | `release` |
| Build time | `2026-12-02T07:55:35Z` |
| Go version | `go1.27.3` |
| Platform | `linux/amd64` |
| Docker image ID | `sha256:5468dc6b90c81def54b4e25749cde844da0d55f65f2d5d1d160e6727ec9e2fa5` |

### Previous release: v0.32.0-timefix.2

**Image:**

```text
ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.2
```

**Pull command:**

```bash
docker pull ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.2
```

**Image digest:**

```text
sha256:ecc9904f7378218e7177fbca85a2d520dc5fe0ba8201f9e93ec06090b7d0ef8f
```

**Build information:**

| Item | Value |
|---|---|
| Git tag | `v0.32.0-timefix.2` |
| Git commit | `b1559598c7630a1dc440db533bcbc9188a739e2c` |
| Build type | `release` |
| Go version | `go1.27.3` |
| Platform | `linux/amd64` |

### Earlier release: v0.32.0-timefix.1

```text
ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.1
```

Digest:

```text
sha256:08d6bac895f4036cd1730c695c9489881f92aa721ce9781c5b27d01a9aab58ec
```

Both images are publicly accessible and do not require GHCR authentication
to pull.

These are community-maintained builds based on upstream PrintMaster
Server v0.32.0. They are not official PrintMaster-Org images.

---

## 6. Verification Results

### Release .1 - SQLite device timestamp compatibility

Confirmed:

- The custom server image builds successfully.
- The server starts successfully.
- Printer agents can connect and report device information.
- Device records are successfully stored.
- The original device information HTTP 500 error is resolved.
- Device information can be displayed normally.

### Admin Web UI - Users and Tenants

Confirmed:

- The Users table displays all three row action buttons.
- The Tenants table displays all six row action buttons.
- Both pages were tested in a browser using a locally built test image.
- The action buttons are visible and usable.
- The existing production image and container were not replaced during testing.

### Release .3 - Admin Web UI layout fix

Confirmed:

- The Users table displays all three row action buttons.
- The Tenants table displays all six row action buttons.
- Both pages were tested successfully in a browser using the locally built
  `v0.32.0-ui-test.3` image.
- The formal `.3` image was built from the tagged source commit.
- The formal image reports the expected version, Git commit, build type,
  Go version, and platform.
- The image was pushed to GHCR and its remote manifest digest was verified.
- The Git tag `v0.32.0-timefix.3` was pushed to the GitHub Fork.

### Release .2 - Metrics timestamp compatibility

Confirmed:

- `TestParseMetricTimestamp` passes.
- The complete `server/storage` Go package test suite passes.
- The complete Server Go module test suite (`go test ./...`) passes.
- All 16 Server Go packages pass.
- The `.2` Docker image builds successfully.
- The binary reports the expected version, Git commit, build type,
  Go version, and platform.
- The image was pushed to GHCR and its remote manifest was verified.

The `.2` release resolves the metrics timestamp parsing issue documented
as a known issue in `.1`.

### Test scope and limitations

The Go Server module tests were run using Go `1.27.3`.

The repository-level JavaScript, Playwright, and other non-Go test suites
were not verified as part of this release validation. The host did not
have Node.js installed.

These results establish successful Go Server module testing; they should
not be interpreted as a claim that every project test suite was run.

## 7. Version Management

This custom modification is maintained separately from the upstream development branch.

| Branch / Tag | Purpose |
|---|---|
| `main` | Tracks the upstream latest development version |
| `fix/v0.32.0-sqlite-time` | Custom fixes based on v0.32.0 |
| `v0.32.0-timefix.1` | First custom release: SQLite device timestamp compatibility |
| `v0.32.0-timefix.2` | Second custom release: metrics timestamp parser compatibility |
| `v0.32.0-timefix.3` | Third custom release: Admin Users and Tenants action button layout fix |

The original upstream v0.32.0 source remains identifiable through commit:

```text
27bbb310ce6efc4b06bc3dc8661c1410d2624e4b
```

Future fixes should be committed separately so that changes can be reviewed, tracked, and reproduced.

## 8. Disclaimer

This repository contains independent modifications to the PrintMaster project.

It is not an official PrintMaster-Org release. The modifications are provided for testing and maintenance purposes.

Always maintain appropriate backups before applying custom builds to production environments.
