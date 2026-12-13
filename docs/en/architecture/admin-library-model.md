# Ostrya-admin Library Model {#admin-library-model}

## Identity and purpose

Ostrya-admin is a reusable Rust library for managing an installed Ostrya-based
system. It is not a CLI, daemon, bootloader installer, or repository
implementation. A CLI, installer, or graphical tool may consume the library.

One logical library context manages one Sysroot. The target must be explicit;
mutating APIs must never silently operate on the host installation.

## Operating modes

**Offline mode** manages a target Sysroot that is not the current running
system and may be mounted at an arbitrary host path. Host `/etc`, `/run`,
`/boot`, and repository paths must not be mistaken for target data.

**Online mode** manages the Physical Storage backing the currently running
system. It can use runtime evidence to identify the booted Deployment and
protect its resources. Online mode does not permit replacing the running root
in place.

The mode is a validated property of the opened context, not an unchecked
caller-supplied label. If evidence is insufficient, the library reports
unknown or unavailable status rather than guessing.

## API domains

The library's public API is organized around these domains:

- Sysroot open, inspect, validate, initialize, lock, recover, and close.
- State enumeration, creation, inspection, and removal.
- Deployment enumeration, creation, preparation, activation, pinning,
  retention, inspection, and removal.
- Upgrade and rollback orchestration.
- Runtime status and booted Deployment detection.
- UAPI BLS entry and deployment-associated UKI/PE Addon management.
- Reference-aware Deployment, artifact, and repository GC coordination.
- Validation, reconciliation, and recovery of incomplete operations.

These are responsibility domains, not finalized Rust function names or
module boundaries.

## API principles

Every mutation is scoped to an explicit Sysroot. Prefer intent-oriented
operations over exposing low-level filesystem edits. Provide read-only
inspection and plans before destructive operations. Represent State IDs,
Deployment IDs, Commit checksums, and artifact identities as distinct
conceptual types.

A successful preparation result must not imply activation. API results should
state what was created, reused, retained, selected, or left pending.

Internal Ostrya object paths and bootloader-private configuration are not
stable public API contracts.

## Integration with Ostrya

Ostrya-admin orchestrates repository work through Ostrya's supported APIs.
Remote transfer, object storage, Commit handling, verification, and
Composefs-related content access remain Ostrya responsibilities. Exact API
calls must be checked against the pinned Ostrya revision; no fixed image path
or unverified API name may be assumed.

## Integration with Ostrya-bootup

Ostrya-admin prepares persistent metadata and boot artifacts. Ostrya-bootup
resolves the Deployment selected by the boot chain, assembles its root, and
performs the root transition. The components need a versioned shared contract
for identifiers, metadata, storage discovery, and boot-success evidence.

## Errors and concurrency

Errors must distinguish invalid Sysroot, unavailable runtime evidence,
unsupported metadata, missing objects, invalid lifecycle transitions,
repository failures, lock contention, transaction interruption, boot-entry
integration failure, protected-resource refusal, and filesystem/durability
failure.

Thread-safety, Send/Sync guarantees, and async boundaries must be documented.
In-process synchronization alone is insufficient for mutations; cross-process
coordination is required.

## Reference

The Sysroot-scoped library concept is informed by
[OstreeSysroot](https://ostreedev.github.io/ostree/ostree-OstreeSysroot.html)
and its [implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c).
Ostrya-admin defines its own storage and API contracts.

## Open decisions

- Public Rust types, function names, and module boundaries.
- Sync/async policy and Send/Sync guarantees.
- Error taxonomy and stable error codes.
- Privilege/capability model for privileged operations.
