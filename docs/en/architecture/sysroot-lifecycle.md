# Sysroot Context and Lifecycle {#sysroot-lifecycle}

## Sysroot context

A Sysroot context represents one installed system's Physical Storage,
States, Deployments, repository association, boot entries, artifacts, and
administrative metadata. It is a management abstraction, not a claim that a
literal `sysroot/` directory exists at the top of the powered-off storage.

## Opening and validation

Opening a Sysroot is a validation operation, not merely opening a directory.
The library must identify the target storage, validate management metadata
and schema versions, locate the associated Ostrya repository, inspect State
and Deployment relationships, and establish the requested operating mode.

The exact identity marker and discovery algorithm remain unresolved. A
directory containing an `ostrya/` folder alone is not sufficient proof of a
valid installation.

## Read-only and mutable access

Read-only inspection must not create locks, journals, temporary directories,
or repair data as a side effect. Mutation-capable operations require the
appropriate Sysroot coordination before changing persistent state.

The API should distinguish read-only and mutation-capable contexts, whether
through separate types or explicit capabilities. Exact Rust representation
is deferred to the API specification.

## Online mode

Online mode must establish that the opened Sysroot backs the currently
running root assembly. It must not rely only on a path comparison with
`/sysroot`. The runtime identity contract must bind installation identity
and booted Deployment identity to evidence provided by Ostrya-bootup.

## Offline mode

Offline targets may be mounted at arbitrary paths. Host runtime files must
never be interpreted as target evidence. Missing or inaccessible target
components must be reported precisely. Mutations must refuse to proceed
when required storage or repository components cannot be validated.

## Conceptual lifecycle conditions

| Condition | Meaning |
| --------- | ------- |
| Unrecognized | Required installation identity or metadata is absent or invalid. |
| Recognized | The installation layout can be identified. |
| Validated | Required metadata and relationships pass validation. |
| Read-only open | Inspection is available without mutation rights. |
| Mutable open | Mutations are allowed after required locking. |
| Recovery required | An interrupted operation needs reconciliation. |
| Incomplete | Required components are missing or unavailable. |

These are descriptive conditions, not a finalized persistent enum.

## Initialization

Initialization creates Ostrya-admin management metadata and required
directories for a new installation. It must be explicit, versioned, and
recoverable. It does not install a bootloader, create an OS Commit, or by
itself make the system bootable.

Initialization should validate prerequisites, stage metadata, bind the
Sysroot to its intended Ostrya repository, and publish the initialized
layout only after validation.

## Validation and repair

Validation is read-only by default. Repair is a separate explicit operation
with a proposed-change report. Opening a Sysroot must not silently perform
broad repair. Unknown metadata versions or ambiguous states cause safe
refusal rather than best-effort destructive changes.

## Lifetime and relocation

Closing a context releases resources and locks owned by that context; it
does not remove persistent system data. Dropping a Rust handle is not proof
that an interrupted transaction completed.

Relocation requires all referenced repository objects, State data,
Deployment metadata, configuration upper directories, and required boot
artifacts to remain available. Cross-device and cross-filesystem semantics
need a separate specification.

## Filesystem compatibility

The design must not depend on Btrfs-only features. ext4 and Btrfs are explicit
targets. Atomic rename, fsync and directory durability, mount boundaries,
permissions, xattrs, ACLs, security labels, and OverlayFS constraints must
be handled explicitly. Atomicity across filesystems must never be assumed.

## Reference

The Sysroot abstraction is informed by
[OstreeSysroot API](https://ostreedev.github.io/ostree/ostree-OstreeSysroot.html)
and [ostree-sysroot.c](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c).

## Open decisions

- Installation UUID/identity marker and metadata version.
- Online identity evidence and Ostrya-bootup hand-off.
- Mount-boundary and storage-discovery policy.
- Relocation contract.
- Exact read-only/mutable capability model.
