# Terminology and Status Model {#terminology-status}

This document establishes the vocabulary used throughout the architecture.
Terms are intentionally defined narrowly so that storage objects, runtime
states, and management operations are not conflated.

## Core terms

**Physical Storage**

The filesystem-backed storage area that contains the installation's
management data, including the `state/`, `boot/`, and `ostrya/repo/`
areas in the current conceptual layout. It is distinct from the final
Composefs-based runtime root.

**Sysroot**

The management context representing an installed system's physical storage,
deployment records, and related administrative state. The runtime path
`/sysroot` is a mount/access convention and must not be confused with a
claim that a literal directory named `sysroot` exists at the top level of
the powered-off storage layout.

**State**

An independent operating-system installation context. A State owns its
deployment collection and one persistent `var/` directory shared by all
deployments within that State.

**Deployment**

An independently identified installation record referring to an Ostrya
commit and carrying deployment-specific metadata and state. Multiple
deployments may refer to the same commit.

**Commit**

An immutable repository-level object managed by Ostrya. A Deployment refers
to a commit; it is not itself a repository commit.

**Composefs image**

The image content used to assemble the deployment's immutable root. The
relationship between a commit and its Composefs image must be resolved using
the supported Ostrya representation and APIs, not by assuming an unverified
fixed path or attachment layout.

**Booted deployment**

The deployment that actually backs the currently running system. It is a
runtime fact and must not be inferred solely from which deployment is
configured as the default for a future boot.

**Default deployment**

The deployment currently selected by the boot-entry selection mechanism for
a normal subsequent boot. The exact selection contract is a separate
specification and must not be assumed to be universally defined by BLS.

**Prepared deployment**

A deployment whose required deployment metadata and boot artifacts have
been prepared. Preparation alone does not imply that it has been selected
for the next boot.

**Activation**

An explicit operation that makes a prepared deployment the intended target
for a subsequent boot, using the supported boot-entry selection integration.

**Rollback**

A management operation that selects an earlier retained deployment for a
subsequent boot. It does not perform an in-place replacement of the currently
running root. The detailed lifecycle and retention behavior will be specified
with reference to libostree's established administrative model where
appropriate.

**Upgrade**

A higher-level administrative workflow that obtains or resolves a newer
commit through Ostrya's repository APIs and prepares a deployment from it.
Upgrade orchestration belongs to Ostrya-admin; repository transfer and
object semantics belong to Ostrya.

**Boot artifact**

A deployment-associated artifact required by the boot architecture, such as
a Kernel UKI or an Initramfs PE Addon. Artifacts may be shared by multiple
deployments when their identity and compatibility rules permit it.

**Boot entry**

A boot-loader entry managed by Ostrya-admin according to the applicable
UAPI Boot Loader Specification. The entry refers to the boot artifacts and
deployment-selection information required by the architecture.

**ESP**

The EFI System Partition, a separate UEFI boot filesystem. It is not
synonymous with the `boot/` directory in the Physical Storage layout.

**GC (Garbage Collection)**

A coordinated operation that removes resources proven to be unreachable and
unprotected under the architecture's reference and retention rules. GC must
not remove resources required by the booted deployment or other protected
deployments and operations.

## Status labels used in this documentation

The documents use explicit status labels where a reader could otherwise
mistake a design proposal for an established fact.

| Label | Meaning |
| ----- | ------- |
| **Agreed** | Explicitly decided as part of the project's current architecture. |
| **Specified** | Defined by an external standard or project's authoritative documentation. |
| **Proposed** | A design recommendation awaiting review and acceptance. |
| **Unresolved** | A decision or technical question that remains open. |
| **Verified** | Checked against the cited source, implementation, or reproducible test. |
| **Implemented** | Present in project code; requires a code reference or test evidence. |
| **Deprecated** | Previously used or accepted, but superseded by a documented decision. |

A document may use more than one status for different aspects of a feature.
For example, the requirement may be Agreed while its exact implementation
remains Unresolved.

## Naming conventions

The component names are written as **Ostrya-admin** and **Ostrya-bootup**.
The repository/content library is written as **Ostrya**.

The term **bootloader** refers to the external software that consumes the
boot configuration and loads the required boot artifacts. Ostrya-admin
manages project boot entries; it does not own or install the bootloader.
