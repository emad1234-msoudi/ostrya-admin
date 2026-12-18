# Terminology and Status Model {#terminology-status}

This document defines shared vocabulary. It distinguishes durable Deployment
outcomes, runtime identity, and next-boot selection so that they are not
mistaken for one mutable status field.

## Core terms

**Physical Storage**

The persistent filesystem containing the Sysroot's `state/`, `boot/`, `tmp/`,
and `ostrya/repo/` areas. It is distinct from the final Composefs root.

**Sysroot**

The management context representing one installed system's Physical Storage and
administrative state. One Ostrya-admin instance manages one Sysroot.

**State**

An independent OS installation context. It owns exactly one persistent `etc/`
upper, one `var/`, one `.etc-work/`, one `deployments.toml` registry, and its
Deployment collection.

**Deployment**

An independently identified prepared system instance belonging to one State and
referring to an Ostrya Commit. Multiple Deployments may refer to one Commit. A
Deployment does not own `etc/` or `var/`.

**Commit**

An immutable repository object managed by Ostrya. A Deployment refers to a
Commit; it is not itself a repository commit.

**Composefs image**

The image content used to assemble the Deployment's immutable root. Resolve it
through supported Ostrya APIs rather than assuming an unverified path.

**Prepared Deployment**

A Deployment whose required metadata, Commit/image relationship, and boot
resources have been prepared and validated. It may be available without being
selected for next boot.

**Durable Deployment outcome**

The State registry's record that a Deployment is ready but has not yet booted
successfully, has completed a successful boot, or has an incomplete/failed boot
attempt. These are durable management outcomes, not an internal transition
machine.

**Booted Deployment**

The Deployment currently backing the running system. This is a runtime fact
published by Bootup under `/run/ostrya/` after successful root transition.
Persistent metadata and historical success records do not replace this evidence.

**Next-boot Deployment**

The Deployment that the external Boot Manager integration is configured to
select on a subsequent boot. Its selection is distinct from preparation and from
current runtime identity.

**Retained Deployment**

A Deployment preserved for rollback or policy reasons. Retention is a protection
fact and may coexist with other Deployment outcomes.

**Pinned Deployment**

A Deployment explicitly protected from ordinary garbage collection.

**Activation**

An explicit operation that makes a prepared Deployment the intended target for a
subsequent boot.

**Rollback**

An operation that selects an earlier retained Deployment for a subsequent boot.
It changes the immutable Root/Commit, not the State-owned `etc/` or `var/`.

**Boot artifact**

A conventional Kernel or Initramfs artifact required by the current boot
architecture. Kernel and Initramfs are independent artifact types.

**Boot entry**

A BLS Type #1 entry managed by Ostrya-admin. Admin does not install, internally
configure, update, or maintain the external Boot Manager.

**ESP / XBOOTLDR**

The EFI System Partition and Extended Boot Loader Partition are separate UEFI
partitions. Ostrya requires XBOOTLDR; Physical Storage `boot/` is its mount
point and is not the ESP.

**GC**

Coordinated collection of resources proven to be unreferenced and unprotected.
GC preserves runtime, next-boot, retained, pinned, and recoverable resources.

## Decision, evidence, and implementation status

Decision lifecycle, evidence maturity, implementation status, and content
authority are separate dimensions.

### Decision lifecycle

| Status         | Meaning                                                     |
| -------------- | ----------------------------------------------------------- |
| **Proposed**   | Awaiting owner approval.                                    |
| **Accepted**   | Explicitly approved by the owner.                           |
| **Superseded** | Replaced by a later accepted decision; history is retained. |
| **Deprecated** | No longer recommended or supported, with reason recorded.   |

### Evidence status

| Status              | Meaning                                                         |
| ------------------- | --------------------------------------------------------------- |
| **Unverified**      | Not checked against the required source or test.                |
| **Source-verified** | Checked against the cited primary source at the stated version. |
| **Test-verified**   | Demonstrated by an identified test with recorded scope/result.  |

### Implementation status

Use **Not implemented** or **Implemented** only when useful. An Implemented
claim must identify concrete implementation evidence. Implementation does not
imply test verification.

### Content authority

Use **Confirmed decision**, **Normative project requirement**, **Upstream
requirement/behavior**, **Proposed design**, **Open question**, and **TBD** when
needed to make authority explicit. These labels do not imply that software has
been implemented.

## Naming conventions

Write **Ostrya-admin** and **Ostrya-bootup** for the components and **Ostrya**
for the repository/content library. Use **external UEFI Boot Manager** for the
software consuming the project's boot entries. Ostrya-admin manages BLS entries
and artifacts only; it does not manage Boot Manager internals or firmware NVRAM
BootOrder.
