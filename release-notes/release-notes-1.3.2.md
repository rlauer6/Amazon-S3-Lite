# Amazon::S3::Lite 1.3.2 Release Notes

**Released:** 2026-09-15

## Overview

This release introduces distributed locking support via two new
modules, adds a `last_status` accessor for inspecting HTTP response
codes, extends `put_object` and `delete_object` with custom header
support, and includes a number of code quality improvements throughout
the library.

---

## New Features

### Distributed Locking Modules

Two new modules have been added to support distributed locking
workflows against S3:

- **`Amazon::S3::Lite::Lock`** — core locking implementation
- **`Amazon::S3::Lite::Lock::Guard`** — RAII-style lock guard for automatic lock release

### `last_status` Accessor

A new `last_status` accessor has been added to `Amazon::S3::Lite`. It
returns the HTTP status code of the most recent request, making it
easier to inspect responses without catching exceptions.

```perl
$s3->get_object($bucket, $key);
print $s3->last_status;  # e.g. 200, 404
```

The status is reset to an empty string at the start of each `_request`
call and populated once a response is received.

### Custom Headers for `put_object`

`put_object` now accepts an optional `headers` key in its `%options`
argument, allowing callers to inject arbitrary HTTP headers into the
upload request.

```perl
$s3->put_object($bucket, $key, $data,
    headers => { 'x-amz-server-side-encryption' => 'AES256' },
);
```

An informative error is raised if the value is not a hash reference.

### Custom Headers for `delete_object`

`delete_object` now forwards an optional `headers` entry from
`%options` through to the underlying HTTP request.

---

## Dependency Changes

| Change | Module | Version |
|--------|--------|---------|
| Added  | `JSON` | ≥ 4.10  |
| Removed | `Carp::Always` | — |

The `Carp::Always` dependency has been removed from both `requires`
and `cpanfile`, and its `use` statement has been dropped from
`Amazon::S3::Lite`.

---

## Improvements

### Code Quality & Style

- **`_endpoint`**: inline conditionals replaced with explicit `if`
  blocks for improved readability.
- **`_encode_key`**: join separator changed to `q{/}` for consistency
  with project quoting conventions.
- **`_request`**: now explicitly clears `last_status` at the start of
  each call and sets it from the response.
- **`head_object`**: validation blocks reformatted for consistency.
- **`_extract_object_metadata`**: ETag stripping logic moved into an
  explicit `if` block.
- **`get_object`**: validation and header-assignment blocks
  reformatted; `$!` replaced with `$OS_ERROR` (English pragma) in the
  file-open error message.
- **`delete_object`**: validation blocks reformatted.
- **`create_bucket`**: ACL header assignment moved into an explicit `if` block.
- **`put_object`**:
  - Validation blocks reformatted.
  - `fileno` call changed to `return fileno $data` form.
  - `stat` result guarded with an explicit `if` block.
  - `read` call reformatted to indirect-object style.
  - ETag stripping guarded with an explicit `if` block.
- **`_croak_on_error`**: early `return` reformatted to two-line style for clarity.

---

## Build System Updates

- **`.includes/bootstrap.mk`**: added by `CPAN::Maker::Bootstrapper`.
- **`.includes/perl.mk`**: `LOCAL_PREREQ` variable introduced so the
  `local` prerequisite on `%.pm` and `%.pl` pattern rules is only
  applied when syntax checking is enabled (`syntax_on`), avoiding
  unnecessary `local/` directory dependencies during bootstrap builds.
- **`.includes/update.mk`**: `bootstrap.mk` added to the
  `MANAGED_FILES` list.
- **`Makefile`**:
  - `PACKAGE_VERSION` and `MODULE_NAME` exported to the environment
    for use in sub-makes and templates.
  - `PERL5LIB` now includes `local/lib/perl5` when invoking `cpan-maker`.
  - `provides` target added; `test-requires.raw` now filters out
    packages provided by this distribution (via `comm -23`) to avoid
    self-referential test dependencies.
  - `extra-files` and `extra-files.mk` targets refactored to use `cmb
    extra-files`; `extra-files.mk` is excluded during bootstrap builds
    (`BOOTSTRAP_BUILD`).
  - `$(MODULE_PATH).in` recipe: `gen-vars-file` call moved before the
    `trap` to ensure the vars file is written before `resolve-vars`
    runs.
  - `deps.mk` removed from `CLEANFILES` (it is regenerated from source
    `.in` files, not build artifacts).

---

## Files Changed

| File | Change |
|------|--------|
| `VERSION` | Bumped to `1.3.2` |
| `lib/Amazon/S3/Lite/Lock.pm.in` | New |
| `lib/Amazon/S3/Lite/Lock/Guard.pm.in` | New |
| `lib/Amazon/S3/Lite.pm.in` | Multiple enhancements (see above) |
| `requires` | Added `JSON 4.10`; removed `Carp::Always` |
| `cpanfile` | Likewise |
| `deps.mk` | Regenerated; added edge for `Amazon::S3::Lock` |
| `Makefile` | Build system updates (see above) |
| `.includes/perl.mk` | `LOCAL_PREREQ` conditional added |
| `.includes/update.mk` | `bootstrap.mk` added to managed files |
