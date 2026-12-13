# Core System Architecture {#core-system-architecture}

## Purpose

Ostrya System Management Architecture defines how an installation is
initialized, represented, updated, prepared for a future boot, entered at
runtime, maintained, and recovered.

The architecture is built around three distinct software responsibilities:

1. **Ostrya** provides repository and content-management capabilities,
   including commits, objects, and Composefs-related image data.
2. **Ostrya-admin** is a Rust library that manages the lifecycle and
   administrative state of an installed system and its Sysroot.
3. **Ostrya-bootup** performs the project-controlled boot-time procedure,
   resolves the selected Deployment, assembles its final root, and completes
   the transition into that root.

An external UEFI bootloader loads the boot artifacts and selects a boot
entry. Installing or modifying that bootloader is outside the ownership of
Ostrya-admin and Ostrya-bootup.

## Design goal

The goal is a robust, immutable or image-based Linux system-management model
whose runtime root is assembled from a Composefs image associated with an
Ostrya Commit.

The architecture takes useful system-administration concepts from libostree
as a behavioral reference. It does not reproduce OSTree's repository format,
mutable checkout tree, hardlink deployment layout, or APIs by assumption.
Every inherited behavior must be researched and consciously adopted, adapted,
replaced, or excluded.

## Installation at rest

The installation's Physical Storage is a real on-disk filesystem containing
the management state, State and Deployment data, and Ostrya repository. At
the top level, the agreed conceptual layout is:

```text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
```

The EFI System Partition is a separate UEFI filesystem mounted into the
running system at its designated mount point. The `boot/` directory in
Physical Storage is not itself the ESP. The final relationship between
Physical Storage, `$BOOT`, ESP, and optional XBOOTLDR must follow the UAPI
filesystem hierarchy and boot-loader specifications.

## State and Deployment

A **State** is an independent operating-system installation context. It owns
one persistent `var/` area shared by all Deployments belonging to that
State. Different States do not share that data.

A **Deployment** is an independently identified managed instance that
references an Ostrya Commit. Multiple Deployments may reference the same
Commit. A Deployment has its own metadata and its own configuration state.

Creating and preparing a Deployment is distinct from selecting it for the
next boot. A prepared Deployment may remain inactive. Switching to another
Deployment requires a reboot and selection of the intended boot entry.

## Runtime root

The final runtime root is mounted from a Composefs image; it is not an
OSTree-style writable checkout. During boot, Ostrya-bootup resolves the
selected Deployment and Commit, resolves the associated image through
Ostrya's supported interfaces, attaches the State's persistent data,
constructs the Deployment-specific `/etc` view, and performs the root
transition.

The image's `/usr/etc` is the lower source for the `/etc` OverlayFS view.
Each Deployment owns its own upper state. A new Deployment receives a copy
of the selected source Deployment's upper state during Deployment creation.
The OverlayFS work directory is a State-level `.etc-work/` directory in
Physical Storage. It is reserved for the active Deployment's `/etc` overlay
for that State and must be on the same filesystem as the Deployment's
`etc/` upper. It is not a `/run` runtime directory.
Copy fidelity and crash safety require a dedicated specification.

## Administrative lifecycle

Ostrya-admin is a library, not a CLI and not inherently a daemon. It must
support management of an unbooted installation and management of the
currently booted installation, with safety rules appropriate to each mode.

Its architectural responsibilities include Sysroot management, State and
Deployment lifecycle, upgrade orchestration through Ostrya, next-boot
activation, rollback selection, booted Deployment detection, runtime
management, locking, transactions, BLS and boot-artifact management, and
garbage collection.

Ostrya-bootup owns the complete project-controlled boot and root-assembly
procedure. It does not implement administrative upgrade, rollback policy,
Deployment creation, or Deployment garbage collection.

## Scope of this foundation

This document set establishes the system-wide model and shared vocabulary.
Detailed Admin behavior, Bootup algorithms, on-disk schemas, metadata formats,
cross-component protocols, and acceptance tests are developed in later
documentation packages.

A statement in this foundation must not be mistaken for a finalized storage
ABI, public Rust API, transaction algorithm, or implementation claim unless
the relevant specification explicitly says so.
