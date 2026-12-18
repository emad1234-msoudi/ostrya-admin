# Core System Architecture {#core-system-architecture}

## Purpose

Ostrya System Management Architecture defines how an installed system is
represented, prepared for a future boot, entered at runtime, maintained, and
recovered. It combines the Ostrya repository library with two distinct
system-management components and an external UEFI boot chain.

The runtime root is assembled from a Composefs image associated with an Ostrya
Commit. This architecture adopts useful immutable-system management concepts
without assuming OSTree repository, checkout, or path semantics.

## Component model

The system has four distinct responsibilities:

- **Ostrya** owns repository commits, objects, repository transactions,
  verification, image-related content, and repository-level collection.
- **Ostrya-admin** is a Rust library that manages one installation's Sysroot,
  States, Deployments, upgrade preparation, activation, runtime protection, boot
  entries and artifacts, transactions, recovery, and system-level GC.
- **Ostrya-bootup** performs the project-controlled early-boot procedure. It
  resolves the selected Deployment, assembles the Composefs root, attaches
  persistent data, and completes the root transition.
- **External UEFI Boot Manager** selects and loads the kernel and associated
  boot artifacts. Ostrya-admin manages project BLS entries and artifacts but
  does not install, build, configure, or modify the Boot Manager itself.

The component boundaries are intentional. Admin prepares and protects the
resources consumed by Bootup; Bootup does not perform administrative upgrade or
rollback policy; neither component reimplements Ostrya repository internals.

## Installation and runtime model

The installation's Physical Storage is a persistent on-disk filesystem
containing management data, State and Deployment data, boot-related resources,
and the Ostrya repository. Its top-level layout and mandatory shared XBOOTLDR
relationship are defined in [Physical Storage](physical-storage.md) and [Storage
Layout](../specifications/storage-layout.md).

A **State** is an independent installation context. It owns one persistent var
area and one persistent `etc/` upper shared by its Deployments, plus one
State-level `.etc-work/` directory for the active `/etc` OverlayFS mount.

A **Deployment** has an identity independent of its Commit. Multiple Deployments
may reference the same Commit. Each Deployment owns its `deploy.toml` metadata
and immutable-content/boot associations, but no mutable `etc/` or `var/` data.
The final runtime root is assembled from the referenced Composefs image rather
than an OSTree-style mutable checkout.

The full ownership and lifecycle rules are defined in [State and Deployment
Model](state-and-deployment-model.md) and the component documents. This overview
does not define the storage ABI or metadata schema.

## Administrative and boot lifecycle

The normal lifecycle separates preparation from activation:

1. Ostrya resolves or obtains the requested Commit and its required content.
2. Ostrya-admin prepares and validates a new Deployment and its boot resources.
3. The Deployment remains prepared but inactive unless activation is explicitly
   requested.
4. Ostrya-admin performs the supported next-boot selection operation.
5. After reboot, the external Boot Manager starts the selected boot artifacts.
6. Ostrya-bootup resolves the Deployment and Commit, assembles the Composefs
   root, attaches State data, constructs the State-scoped `/etc` view, and
   completes the root transition.
7. Ostrya-admin uses runtime evidence to identify and protect the Booted
   Deployment and resources required by the running system.

Preparation does not replace the running root. Switching Deployments requires a
reboot. Rollback selects a retained Deployment for a later boot; it does not
rewrite repository history or replace the running root in place.

See [Boot Architecture](boot-architecture.md) for the boot chain and [Boot Flow
and Root Assembly](boot-flow.md) for the ordered Bootup sequence.

## Security and reliability

The architecture must preserve the integrity and availability of the selected
Deployment, repository content, Composefs image, configuration state, and boot
artifacts. It must also protect live and next-boot resources against conflicting
administrative operations and garbage collection.

[Security Architecture](security-model.md) defines cross-component trust
boundaries and unresolved security work. [Reliability and
Recovery](reliability-and-recovery.md) defines failure handling, transaction
safety, and recovery principles.

## Document map

- [Project Scope and Goals](scope.md)
- [System Components and Responsibility Boundaries](system-boundaries.md)
- [Architecture Principles](principles.md)
- [Terminology and Status Model](terminology.md)
- [System Model](system-model.md)
- [Physical Storage and Sysroot](physical-storage.md)
- [State and Deployment Model](state-and-deployment-model.md)
- [Boot Architecture](boot-architecture.md)
- [Boot Flow and Root Assembly](boot-flow.md)
- [Security Architecture](security-model.md)
- [Reliability and Recovery Principles](reliability-and-recovery.md)

## Maturity

This is an architectural overview, not a finalized storage ABI, public API,
transaction algorithm, or implementation claim. Exact shared formats and
cross-component requirements belong to the Specifications section. Unresolved
details remain recorded in their owning documents and the Validation section.
