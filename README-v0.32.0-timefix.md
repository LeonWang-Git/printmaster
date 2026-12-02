# PrintMaster v0.32.0 - SQLite Time Format Fix

## 1. Project Overview

This is a custom maintenance build based on the official PrintMaster Server v0.32.0 source code.

The purpose of this modification is to address a SQLite timestamp compatibility issue that caused HTTP 500 errors when viewing printer/device information.

This is an independent community modification. It is not an official release from PrintMaster-Org.

| Item | Value |
|---|---|
| Upstream project | [Printmaster-Org/printmaster](https://github.com/Printmaster-Org/printmaster) |
| Base version | Server v0.32.0 |
| Base commit | `27bbb310ce6efc4b06bc3dc8661c1410d2624e4b` |
| Custom branch | `fix/v0.32.0-sqlite-time` |
| Local build image | `printmaster-server:0.32.0-timefix` |
| GitHub Fork | https://github.com/LeonWang-Git/printmaster |
| Published image | `ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.1` |
| GHCR visibility | Public |
| Image digest | `sha256:08d6bac895f4036cd1730c695c9489881f92aa721ce9781c5b27d01a9aab58ec` |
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

Only one application source file was modified:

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

## 5. Build Instructions

Build the custom Docker image from the repository root:

```bash
sudo docker build \
  -f server/Dockerfile \
  -t printmaster-server:0.32.0-timefix \
  --build-arg VERSION=0.32.0 \
  --build-arg BUILD_TYPE=custom \
  --build-arg GIT_COMMIT=27bbb310ce6efc4b06bc3dc8661c1410d2624e4b \
  .
```

The resulting image can be used in Docker Compose:

```yaml
services:
  printmaster-server:
    image: printmaster-server:0.32.0-timefix
```

Keep the original official image available as a separate image tag if rollback is required.

## 5.1 Published Docker Image

A public Docker image is available from GitHub Container Registry (GHCR).

**Image:**

`ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.1`

**Pull command:**

    docker pull ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.1

**Docker Compose example:**

    services:
      printmaster-server:
        image: ghcr.io/leonwang-git/printmaster-server:v0.32.0-timefix.1

**Image digest:**

`sha256:08d6bac895f4036cd1730c695c9489881f92aa721ce9781c5b27d01a9aab58ec`

The image is publicly accessible and does not require GHCR authentication to pull.

This is a community-maintained build based on upstream PrintMaster Server v0.32.0.
It is not an official PrintMaster-Org image.

---

## 6. Verification Results

### Confirmed

- The custom server image builds successfully.
- The server starts successfully.
- Printer agents can connect and report device information.
- Device records are successfully stored.
- The device information page no longer produces the original HTTP 500 error.
- Device information can be displayed normally.

### Known Issue Requiring Further Investigation

A separate metrics timestamp parsing warning was observed:

```text
Failed to get metrics bounds
error=parse minimum metric timestamp:
invalid metric timestamp "2026-11-28 08:52:23.2574249+00:00"
```

This indicates that another part of the application may not accept the timestamp representation returned by SQLite.

This issue did not reproduce the original device information HTTP 500 error, but metrics timestamp compatibility requires additional investigation.

Therefore, this release should be considered a targeted fix for the device timestamp scanning issue, not a complete resolution of every timestamp-related issue.

## 7. Version Management

This custom modification is maintained separately from the upstream development branch.

| Branch / Tag | Purpose |
|---|---|
| `main` | Tracks the upstream latest development version |
| `fix/v0.32.0-sqlite-time` | Custom fixes based on v0.32.0 |
| `v0.32.0-timefix.1` | First published custom fix release |

The original upstream v0.32.0 source remains identifiable through commit:

```text
27bbb310ce6efc4b06bc3dc8661c1410d2624e4b
```

Future fixes should be committed separately so that changes can be reviewed, tracked, and reproduced.

## 8. Disclaimer

This repository contains independent modifications to the PrintMaster project.

It is not an official PrintMaster-Org release. The modifications are provided for testing and maintenance purposes.

Always maintain appropriate backups before applying custom builds to production environments.
