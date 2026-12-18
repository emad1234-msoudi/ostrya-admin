# Introducing Ostrya System Management Architecture {#introduction}

## What is this project?

Ostrya System Management Architecture is the architecture and design
specification for the system-management layer built around the [Ostrya
repository library](https://github.com/growler/ostrya). It defines how an
Ostrya-based immutable Linux system is installed, managed, upgraded, activated,
recovered, and prepared for boot.

The central component is **Ostrya-admin**, a Rust library intended to provide
the administrative capabilities for Ostrya in a way comparable in scope to the
system-management role that libostree provides for OSTree-based systems. It is
an architectural companion to Ostrya, not a replacement for the Ostrya
repository library and not a fork or reimplementation of libostree.

The architecture also defines **Ostrya-bootup**, a cooperating boot-time
component that consumes the installation prepared by Ostrya-admin and assembles
the selected system root during early boot. Together, these components define
the management and bootup architecture around Ostrya.

This repository currently contains the Architecture Design Specification (ADS),
supporting research, decisions, and validation plans. It does not yet contain an
implementation of Ostrya-admin or Ostrya-bootup. A documented API, workflow, or
feature describes intended design; it must not be interpreted as implemented or
runtime-tested behavior.

## Why does it exist?

A repository library can store and verify commits and provide access to
operating-system image content, but a complete installed system also needs a
coherent management layer. It must keep track of installations and Deployments,
prepare upgrades safely, decide what will boot next, preserve persistent data,
coordinate concurrent operations, manage boot resources, and recover from
interrupted changes.

Ostrya-admin is intended to define and eventually implement that missing
administrative layer for Ostrya. The architecture addresses several related
problems:

- **System lifecycle:** provide a consistent model for Sysroots, States, and
  Deployments instead of leaving each caller to invent its own lifecycle.
- **Safe upgrades and rollback:** separate preparing a Deployment from
  activating it for the next boot, and protect the running and retained systems.
- **Persistent and mutable data:** define how State-scoped `var/` and `etc/`
  coexist with an immutable Composefs root.
- **Boot integration:** manage the project's UAPI Boot Loader Specification
  (BLS) Type #1 entries and associated boot artifacts without taking ownership
  of the external Boot Manager.
- **Consistency and recovery:** define locking, transactions, resource
  protection, garbage collection, and recovery behavior across system changes.
- **Online and offline administration:** use one management model for the
  running installation and for an installation managed from another system.

These are architectural goals. Their exact contracts, open questions, and future
acceptance criteria are documented in the relevant ADS sections.

## How the components fit together

The design separates responsibilities rather than placing repository,
administrative, and early-boot behavior in one component.

| Component                      | Role                                                                                                                                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ostrya repository library**  | Owns repository commits, objects, repository operations, Composefs-related image data, and repository-level verification and garbage collection.                                                                    |
| **Ostrya-admin**               | A Rust library for managing one Sysroot, including States, Deployments, upgrades, activation, rollback, runtime protection, boot entries and artifacts, locking, transactions, and system-level garbage collection. |
| **Ostrya-bootup**              | Resolves the Deployment selected for the current boot and assembles its Composefs root from initramfs through the final root transition.                                                                            |
| **External UEFI Boot Manager** | Selects and starts the boot entry and passes the required boot inputs. Its installation and internal maintenance are outside this project's component responsibilities.                                             |

Ostrya-admin uses Ostrya's public repository APIs; it must not reimplement
repository internals. Ostrya-bootup consumes the prepared local installation and
performs early-boot root assembly; it is not an upgrade manager. The external
Boot Manager remains an independent system component. Ostrya-admin manages the
project's BLS entries and referenced artifacts, not the Boot Manager itself.

## Architectural approach and technologies

The architecture combines established Linux facilities with Ostrya-specific
management contracts:

- **Rust:** the planned implementation language for the administrative and
  boot-time components.
- **Ostrya repository library:** the repository API and content-management
  foundation. The current research baseline is Ostrya 0.20.0; exact API use must
  be checked against the pinned source revision recorded in the agent
  architecture context and the relevant reference document.
- **Composefs:** the immutable image model used to assemble the final system
  root. The design does not use OSTree checkout or hardlink deployment
  semantics.
- **UAPI specifications:** the Linux File System Hierarchy, Boot Loader
  Specification, and Unified Kernel Image specifications inform filesystem
  layout and boot integration.
- **Linux OverlayFS:** used as the basis for the State-scoped mutable `/etc`
  view, shared by Deployments within one State and layered over the selected
  image's `/usr/etc`.
- **Linux initramfs and root transition:** provide the early-boot environment in
  which Ostrya-bootup resolves resources and assembles the final root.
- **ext4 and Btrfs:** both are design targets; the architecture must not require
  Btrfs-only semantics.
- **libostree:** a behavioral reference for mature system administration,
  lifecycle, and recovery concepts. Ostrya adapts ideas where appropriate rather
  than copying OSTree's storage or checkout model.

These technologies do not all have the same authority. External standards define
their own requirements, upstream projects define their actual behavior, and
Ostrya-specific choices are recorded separately as project decisions,
requirements, proposals, or open questions.

## What this project is—and is not

Ostrya System Management Architecture is:

- a design specification for the management layer around Ostrya;
- the architectural home for Ostrya-admin, Ostrya-bootup, and their shared
  contracts;
- a place to compare established approaches such as libostree and document where
  the Composefs-based model differs;
- an open project that welcomes technical review, research, documentation,
  prototypes, tests, and future implementation contributions.

It is not currently a finished library, a command-line utility, a running
daemon, a replacement repository implementation, an operating-system image
builder, or a Boot Manager. It does not claim that every design question has
been resolved.

## Project maturity and authority

The ADS is developed incrementally. Read statements according to their authority
and maturity:

- **Accepted decisions** are project choices explicitly approved by the project
  owner.
- **Normative project requirements** describe behavior required by an approved
  project specification or decision.
- **External requirements** come from standards such as UAPI.
- **Upstream behavior** describes what a named upstream project or version
  actually does.
- **Proposals** are designs awaiting approval.
- **Open questions and TBDs** identify unresolved decisions or details.

Decision status, evidence status, and implementation status are independent. A
design can be accepted without being implemented, and an implementation claim
requires concrete evidence. See the [Reader Guide](reader-guide.md) before
treating any statement as authoritative.

## Where to go next

- Start with the [Reader Guide](reader-guide.md) for the document map, intended
  audience, reading paths, and status model.
- Read [Contributing](contributing.md) before proposing a change or helping with
  the project.
- Continue with [System Architecture](architecture/overview.md) for the
  system-wide model and component boundaries.
