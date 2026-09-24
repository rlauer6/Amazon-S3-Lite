# Release Notes — Amazon::S3::Lite 1.3.3

**Released:** 2026-09-15

## Overview

This release focuses on correctness improvements for AWS Signature Version 4
signing of streaming uploads, a significant overhaul of the distributed locking
subsystem (`Amazon::S3::Lite::Lock` and `Amazon::S3::Lite::Lock::Guard`), and
expanded test coverage. The minimum required version of
`Amazon::Signature4::Lite` has been bumped to `1.0.6`.

---

## What's Changed

### `Amazon::S3::Lite` — Core Module

#### Streaming Upload / `put_object`

- **SHA-256 payload hash for filehandle uploads.** When `$data` is a
  filehandle, `put_object` now computes the SHA-256 digest of the content
  (from the current file position to EOF) and passes it to the request signer
  as `payload_hash`. This satisfies the AWS Signature Version 4 requirement for
  the `x-amz-content-sha256` header on streaming requests.
- **Seekable filehandle requirement.** The filehandle must be seekable. After
  hashing, the method rewinds to the original position before streaming the
  content to S3. A clear error is raised (`croaks`) if the handle cannot be
  sought.
- **Content-Length correction for file-backed handles.** The content length is
  now calculated as `file_size − current_position` rather than the total file
  size, so uploads starting from a non-zero offset are sized correctly.
- **Filehandle is not closed.** `put_object` explicitly does not close the
  caller's filehandle after the upload completes.
- Added `Digest::SHA` (`sha256_hex`) and `reftype` (from `Scalar::Util`) to
  imports.

#### `_request`

- The `payload_hash` key from the `$extra` hashref is now forwarded to the
  signer, enabling correct SigV4 signing for streaming (code-ref body) requests.

#### Documentation

- `put_object` POD updated to accurately describe the seekable filehandle
  requirement, SHA-256 pre-computation behaviour, content-length semantics for
  file-backed vs. in-memory handles, and the non-closing guarantee.

---

### `Amazon::S3::Lite::Lock` — Distributed Locking

This module received substantial correctness and observability improvements.

#### `$VERSION`

- A `$VERSION` is now declared (was previously absent).

#### `acquire`

- Return values from `_try_steal_if_stale` are now **disambiguating named
  statuses** (`'stolen'`, `'vanished'`, `'held'`) instead of bare `undef`.
  This eliminates an ambiguity where a `undef` return could not be
  distinguished between "lock vanished between head and steal" and "lock is
  still held", causing incorrect loop behaviour.
- When the lock vanishes between attempts (`'vanished'`), the loop now
  immediately retries rather than sleeping, so the next `_try_create` can
  win the race promptly.

#### `_try_create`

- Added `debug`-level logging for the acquire attempt (bucket, key, owner)
  and for the outcome (HTTP status, ETag, any error).

#### `_try_steal_if_stale`

- Returns named status strings (`'vanished'`, `'held'`, `'stolen'`) instead
  of `undef` / ETag ambiguity.
- Added `debug`-level logging at each decision point (head result, get/decode
  result, steal outcome).
- **ETag quoting fix:** The `If-Match` header value sent during the steal PUT
  is now correctly formatted as `"<etag>"` (with surrounding double-quotes),
  matching what S3 requires for conditional requests.

#### `_guard`

- `Amazon::S3::Lite::Lock::Guard` is now loaded lazily via `require` inside
  `_guard` rather than at compile time, avoiding a hard dependency at module
  load.

---

### `Amazon::S3::Lite::Lock::Guard` — Lock Guard / RAII Release

#### `release`

- **ETag quoting fix:** The `If-Match` header is now sent as `"<etag>"` (with
  surrounding double-quotes), consistent with the fix in `Lock.pm`.
- Added `debug`-level logging when the conditional DELETE fails (logs bucket,
  key, ETag, HTTP status, and error), aiding diagnosis of lock-steal races.
- The `eval` block now returns a defined value (`1`) on success so that failure
  can be detected and logged without masking exceptions.

---

## Dependency Changes

| Dependency | Previous | Now |
|---|---|---|
| `Amazon::Signature4::Lite` | `1.0.4` | **`1.0.6`** |
| `JSON` (test) | *(absent)* | **`4.10`** |

---

## Tests

- **`t/01-s3-lite.t`** — New unit tests for custom header support in
  `put_object` (verifies `If-None-Match` is passed through) and `delete_object`
  (verifies `If-Match` is passed through). Validation that a non-hashref
  `headers` argument croaks with an appropriate message.
- **`t/03-lock.t`** — New test file covering the distributed locking
  subsystem.

---

## Build System

- **`Makefile`** — `find-files` macro extended to support an optional fourth
  filename pattern; test file discovery now includes `*.pm` and `*.pl` files
  under `t/` in addition to `*.t`. Dependency scanning (`scandeps-static`)
  now sets `PERL5LIB` and emits progress messages. A temporary-file pattern
  is used for `test-requires.raw` normalisation (whitespace collapse and
  sort), improving reproducibility.
- **`.includes/perl.mk`** — Syntax, POD, tidiness, and critic check steps
  now emit inline progress messages (`Checking SYNTAX...`, `Checking POD...`,
  `Checking TIDINESS...`, `Checking PERLCRITIC...`) with `OK` confirmation,
  making build output easier to follow. `perlcritic` output is now suppressed
  from stdout during normal builds (redirected to `/dev/null`).
- **`deps.mk`** — Corrected a stale path: the lock module dependency is now
  listed under `Amazon::S3::Lite::Lock` (not the erroneous `Amazon::S3::Lock`
  path from 1.3.2).

---

## Upgrade Notes

- **Filehandle uploads now require a seekable handle.** If you pass an
  in-memory handle (e.g. `IO::Scalar`) that is not seekable, `put_object`
  will croak. Ensure such handles are seekable or use a scalar/scalar-ref
  instead.
- **`Amazon::Signature4::Lite` ≥ 1.0.6 is required.** Update this dependency
  before upgrading if you manage dependencies manually.
- No changes to the public API surface beyond the filehandle seekability
  requirement.