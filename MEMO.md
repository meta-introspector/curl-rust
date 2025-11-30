# Memo: Curl-Rust Submodule Build Issues

During a recent build attempt, the `curl-rust` submodule encountered compilation failures for its C dependencies (`libcurl`).

## Observed Errors:

1.  **C Type Errors (`uint32_t`, `uint64_t` undeclared):**
    *   Errors in `curl/lib/uint-bset.c`, `curl/lib/uint-hash.c`, `curl/lib/uint-spbset.c`, `curl/lib/uint-table.c`.
    *   These suggest missing `#include <stdint.h>` in the C source files being compiled by `curl-sys`.

2.  **OpenSSL Version Mismatch:**
    *   Error in `curl/lib/vtls/openssl.c`: `#error "OpenSSL 3.0.0 or later required"`.
    *   The build environment (via Nix) was providing OpenSSL 1.1.1w, which is incompatible with the `libcurl` version expected by the `curl-rust` submodule (at `feature/CRQ-016-nixify` branch). This branch seems to reference a `libcurl` version that expects OpenSSL 3.0.0 or later.

## Root Cause:

The version of `libcurl` source code included/referenced by this `curl-rust` submodule commit (`feature/CRQ-016-nixify`) has compatibility issues with the C compiler environment (specifically missing `stdint.h` includes) and the OpenSSL version (1.1.1w) available in the build system. Modern `libcurl` versions often require OpenSSL 3.0.0+.

## Resolution Attempted (and failed due to main workspace build issues):

An attempt was made to downgrade `submodules/curl-rust` to an older commit (`cd649f2`), but this led to "multiple workspace roots found" errors because the older `curl-rust` `Cargo.toml` also defined a `[workspace]` section.

## Current State:

The `curl-rust` submodule is currently checked out to the `feature/CRQ-016-nixify` branch, which is the "right version" according to user. This version exhibits the OpenSSL 3.0.0+ requirement.

## Proposed Future Actions:

1.  **Nix OpenSSL Upgrade:** The most robust solution is to update the Nix environment to provide OpenSSL 3.0.0 or later, ensuring compatibility with the current `libcurl` version used by `curl-rust`.
2.  **`curl-rust` Version Downgrade (Careful):** If OpenSSL upgrade is not feasible, a careful downgrade of the `curl-rust` submodule to a `libcurl` version known to be compatible with OpenSSL 1.1.1x could be explored. This requires identifying such a commit and ensuring its `Cargo.toml` does not introduce workspace conflicts.
3.  **Investigate `curl-sys` build flags:** There might be `curl-sys` build flags to explicitly specify OpenSSL versions or include paths, but this requires deeper investigation into `curl-sys` and `libcurl` build options.

This memo is added to document the issue for future reference and for a more holistic resolution.
