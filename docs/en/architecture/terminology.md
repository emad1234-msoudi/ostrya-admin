# Terminology and Status Model {#terminology-status}

This document establishes the vocabulary used throughout the architecture. Terms
are intentionally defined narrowly so that storage objects, runtime states, and
management operations are not conflated.

## Core terms

**Physical Storage**

The filesystem-backed storage area that contains the installation's management
data, including the `state/`, `boot/`, and `ostrya/repo/` areas in the current
conceptual layout. It is distinct from the final Composefs-based runtime root.

**Sysroot**

The management context representing an installed system's physical storage,
deployment records, and related administrative state. The runtime path
`/sysroot` is a mount/access convention and must not be confused with a claim
that a literal directory named `sysroot` exists at the top level of the
powered-off storage layout.

**State**

An independent operating-system installation context. A State owns its
Deployment collection, one persistent `var/`, one persistent `etc/` OverlayFS
upper shared by those Deployments, one `.etc-work/` directory for its active
`/etc` OverlayFS mount, and a `deployments.toml` registry.

**Deployment**

An independently identified installation record belonging to one State,
referring to an Ostrya Commit, and carrying deployment-specific metadata and
boot-resource associations. Mutable `/etc` configuration belongs to its State.
Multiple Deployments may refer to the same Commit.

**Commit**

An immutable repository-level object managed by Ostrya. A Deployment refers to a
Commit; it is not itself a repository commit.

**Composefs image**

The image content used to assemble the deployment's immutable root. The
relationship between a commit and its Composefs image must be resolved using the
supported Ostrya representation and APIs, not by assuming an unverified fixed
path or attachment layout.

**Booted Deployment**

The deployment that actually backs the currently running system. It is a runtime
fact and must not be inferred solely from which deployment is configured as the
default for a future boot.

**Default Deployment**

The deployment currently selected by the boot-entry selection mechanism for a
normal subsequent boot. The exact selection contract is a separate specification
and must not be assumed to be universally defined by BLS.

**Prepared Deployment**

A Deployment whose required metadata and resources have reached the preparation
contract's completion point. Preparation alone does not imply selection for the
next boot.

**Pending Deployment**

A Deployment designated by a pending or test-activation policy. It is not
synonymous with every Prepared Deployment or with the Deployment currently
backing the running system. The exact relationship between Pending and
Default/next-boot selection, its persistence, boot-attempt handling, success and
failure behavior, fallback, and retention remains unresolved. Do not infer those
semantics; see the activation-policy question in the [Open Questions
Register](../validation/open-questions.md).

**Activation**

An explicit operation that makes a prepared deployment the intended target for a
subsequent boot, using the supported boot-entry selection integration.

**Rollback**

A management operation that selects an earlier retained deployment for a
subsequent boot. It does not perform an in-place replacement of the currently
running root. The detailed lifecycle and retention behavior will be specified
with reference to libostree's established administrative model where
appropriate.

**Upgrade**

A higher-level administrative workflow that obtains or resolves a newer commit
through Ostrya's repository APIs and prepares a deployment from it. Upgrade
orchestration belongs to Ostrya-admin; repository transfer and object semantics
belong to Ostrya.

**Boot artifact**

A deployment-associated artifact required by the boot architecture, such as a
Kernel Artifact or an Initramfs Artifact. Artifacts may be shared by multiple
deployments when their identity and compatibility rules permit it.

**Boot entry**

A boot-loader entry managed by Ostrya-admin according to the applicable UAPI
Boot Loader Specification. The entry refers to the boot artifacts and
deployment-selection information required by the architecture.

**ESP**

The EFI System Partition, a separate UEFI boot filesystem. It is not synonymous
with the `boot/` directory in the Physical Storage layout.

**GC (Garbage Collection)**

A coordinated operation that removes resources proven to be unreachable and
unprotected under the architecture's reference and retention rules. GC must not
remove resources required by the booted deployment or other protected
deployments and operations.

## Decision, evidence, and implementation status

These are separate dimensions. A decision can be accepted while its
implementation remains incomplete or its runtime behavior remains untested.

### Decision lifecycle

| Status         | Meaning                                                         |
| -------------- | --------------------------------------------------------------- |
| **Proposed**   | Awaiting owner approval.                                        |
| **Accepted**   | Explicitly approved by the project owner.                       |
| **Superseded** | Replaced by a later accepted decision; its history is retained. |
| **Deprecated** | No longer recommended or supported, with the reason recorded.   |

### Evidence status

| Status              | Meaning                                                            |
| ------------------- | ------------------------------------------------------------------ |
| **Unverified**      | Not checked against the required source or test.                   |
| **Source-verified** | Checked against the cited primary source at the stated version.    |
| **Test-verified**   | Demonstrated by an identified test with recorded scope and result. |

### Implementation status

Use **Not implemented** or **Implemented** only when useful. An Implemented
claim must identify the relevant implementation revision or other concrete
evidence. Implementation does not imply test verification.

### Content authority labels

Use these labels when the authority of a statement needs to be explicit:

- **Confirmed decision**
- **Normative project requirement**
- **Upstream requirement/behavior**
- **Proposed design**
- **Open question**
- **TBD**

These labels describe the authority or maturity of content, not the decision
lifecycle or implementation state. Validation coverage labels such as **Open**,
**Partial**, and **Covered** are a separate measure of documentation coverage,
not implementation status.

## Naming conventions

The component names are written as **Ostrya-admin** and **Ostrya-bootup**. The
repository/content library is written as **Ostrya**.

Use **external UEFI Boot Manager** for the software that consumes the project's
boot entries and loads the required boot artifacts. A specific implementation
may describe itself as a bootloader. Ostrya-admin manages project BLS entries
and associated artifacts; it does not install, build, configure, or modify the
Boot Manager or its private configuration.
