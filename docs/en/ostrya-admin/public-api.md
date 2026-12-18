# Public API Architecture {#public-api-architecture}

## Purpose

This document defines the architectural shape and constraints of the
Ostrya-admin public Rust API. It does not invent final Rust item names, method
signatures, generic parameters, or error variants. Those require a separate API
design and implementation review.

Ostrya-admin is a reusable library. Its public API must expose safe
system-management capabilities to callers without requiring callers to
manipulate internal metadata files, BLS entries, repository object paths, or
transaction records directly.

## API design principles

The public API should:

- make the target Sysroot explicit;
- represent one Sysroot per library instance;
- distinguish offline and online context;
- separate read-only inspection from mutation;
- expose explicit initialization and repair operations;
- make Deployment preparation distinct from next-boot activation;
- distinguish booted, next-boot, prepared, retained, and pinned Deployments;
- require explicit intent for destructive operations;
- provide structured results and actionable errors;
- expose progress and cancellation for long-running repository operations;
- preserve Ostrya's asynchronous API model where repository operations require
  it;
- avoid exposing unstable on-disk implementation details as public types;
- prevent callers from bypassing locking, transaction, and GC protections.

## Conceptual API domains

The public API is expected to be organized around the following conceptual
domains. These are architectural groupings, not approved Rust module or type
names.

### Sysroot context

Operations to open, initialize, inspect, validate, reload, and close a Sysroot
context.

### State management

Operations to create, enumerate, inspect, transfer where supported, and remove
States.

### Deployment management

Operations to create and prepare a Deployment, inspect its identity and
lifecycle state, enumerate Deployments, pin or retain them, and remove them
safely.

### Upgrade orchestration

Operations to resolve an update target, acquire and verify repository content
through Ostrya, and prepare a new Deployment.

### Activation and rollback

Operations to select a prepared or retained Deployment for a subsequent boot,
inspect the next-boot selection, and return to a prior Deployment by selecting
it for reboot.

### Runtime status

Operations to identify the booted Deployment, inspect Bootup's root-assembly
result, and report live resource protections.

### Boot integration

Operations to manage project BLS entries and conventional Kernel/Initramfs artifacts without
exposing bootloader-private configuration management.

### Maintenance and recovery

Operations to inspect and recover interrupted transactions, plan garbage
collection, and perform safe collection.

## Type and ownership model

The API should use explicit handle types for Sysroot-scoped state and immutable
identity types for State, Deployment, Commit, and boot-artifact references.

A caller must not be able to forge a valid Deployment handle merely by supplying
an arbitrary path. Handles should be resolved through a validated Sysroot
context or carry enough provenance to be checked before mutation.

Resource handles should make ownership and lifetime clear. A Sysroot handle owns
or coordinates its lock and cached inventory state. A transaction handle must
release transient locks and references safely when dropped, but dropping a
handle must not be assumed to undo already published persistent state.

The exact choice between borrowed views, owned snapshots, and typed identifiers
remains open.

## Error model

The API must distinguish at least:

- invalid caller input;
- missing State, Deployment, Commit, or artifact;
- unsupported metadata schema;
- invalid or inconsistent Sysroot;
- booted-resource protection violation;
- next-boot protection violation;
- lock contention or lock acquisition failure;
- repository transfer or verification failure;
- Composefs image resolution failure;
- artifact validation or integrity-verification failure;
- BLS parsing or publication failure;
- interrupted transaction requiring recovery;
- unsupported bootloader integration capability;
- permission or mount-policy failure;
- I/O and durability failure.

The final Rust error hierarchy may group these cases, but callers must be able
to make safe decisions without parsing human-readable error strings.

## Async operations and runtime integration

The identified Ostrya 0.20.0 crate is an asynchronous Rust library and supports
runtime backends through features. Ostrya-admin must select and document its own
runtime compatibility strategy.

The API must not assume that a caller is using a specific executor unless the
dependency contract explicitly requires it. Long-running operations should
expose cancellation and progress in a way compatible with the selected runtime
model.

Synchronous filesystem and mount operations may need blocking execution
boundaries. The final API design must avoid blocking an async executor with
unbounded disk, network, or subprocess work.

## Privilege and caller responsibility

The library must document which operations require elevated privileges or Linux
capabilities, which operations are read-only, and which operations can mutate
boot-critical resources.

A frontend is responsible for presenting user confirmation and policy choices.
The library remains responsible for enforcing invariants even if a frontend
omits a warning or calls an operation directly.

The library must not assume that being invoked as root makes an unsafe operation
valid.

## Stability and versioning

The public API must distinguish stable concepts from implementation details.
Persistent metadata formats and public Rust API versions have separate
compatibility concerns.

The API should provide explicit schema/version errors and avoid exposing raw
`deploy.toml` parsing as the only supported caller interface. Breaking changes
to public types and persistent formats must be documented independently.

## libostree comparison

libostree exposes a public C API centered on objects such as `OstreeSysroot`,
`OstreeDeployment`, and `OstreeSysrootUpgrader`. It also exposes locking,
deployment writing, pinning, cleanup, and status-related operations.

Ostrya-admin adopts the library-first approach and the separation of Sysroot,
Deployment, upgrade, and maintenance domains. Its API should be idiomatic Rust
and should integrate with Ostrya's async repository API. It must not
mechanically mirror GLib object types or preserve OSTree's checkout-specific API
semantics.

Primary references:
- [libostree API
  reference](https://ostreedev.github.io/ostree/reference/reference.html)
- [OstreeSysroot
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [OstreeDeployment
  API](https://ostreedev.github.io/ostree/reference/ostree-ostree-deployment.html)
- [Ostrya 0.20.0 crate
  README](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/README.md)

## Open questions

- What are the final public Rust modules, types, and method signatures?
- Is the Sysroot context cloneable, or must callers share it through an explicit
  synchronized handle?
- What executor/runtime compatibility contract is required?
- How are progress events represented without coupling the library to a UI?
- Which operations require explicit confirmation tokens or capability objects?
- What is the public API stability and semver policy?
