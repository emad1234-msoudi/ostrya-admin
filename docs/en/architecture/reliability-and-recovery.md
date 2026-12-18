# Reliability and Recovery Principles {#reliability-recovery}

## Reliability objective

Administrative operations must leave the installation in a state that can be
inspected and recovered after ordinary errors, process termination, power loss,
or interrupted storage operations.

The detailed algorithms are not defined by this document. Each operation that
mutates persistent state must specify its transaction boundary, publication
point, durability requirements, recovery procedure, and garbage-collection
interaction.

## Atomic publication

A Deployment must not become eligible for boot selection until its required
metadata, configuration state, repository references, boot artifacts, and BLS
entry are complete and validated according to the relevant contracts.

The implementation should construct mutable data in a staging area and publish
it through a filesystem operation whose atomicity and durability properties are
established for every supported filesystem. A rename alone must not be assumed
durable without the required synchronization protocol.

## Locking and concurrent operations

Ostrya-admin must coordinate operations that affect the same Sysroot. The lock
protocol must cover multiple threads and independent processes, including online
and offline management attempts where they can overlap.

The lock design must define lock ownership, acquisition and release, reentrancy
policy, stale-owner handling, cancellation, process death, and the interaction
with long-running repository operations.

## Garbage collection safety

GC must be based on an explicit reference and protection model. It must preserve
the booted Deployment and all resources required by the running system, the
next-boot selection, retained or pinned Deployments, active BLS entries and
their artifacts, and resources held by in-progress transactions.

A GC operation must not race with Deployment creation, activation, artifact
publication, or boot selection in a way that removes a resource after it becomes
required. The exact lock, generation, temporary-reference, or transaction
mechanism remains to be specified.

## Boot failure and recovery

Ostrya-bootup must fail explicitly when it cannot validate or assemble the
selected Deployment. It must not silently substitute a different Deployment
unless a separately accepted fallback contract authorizes that behavior.

The architecture must define where boot failure information is recorded, how the
booted Deployment is identified after successful root assembly, and how
Ostrya-admin distinguishes an incomplete boot from a successful one. The success
boundary is completion of the required boot and root assembly procedure,
including the root transition.

## Interrupted administration

Every multi-step operation must define recoverable intermediate states. At
minimum, the detailed design must consider interruption during repository fetch
or Commit resolution, Deployment staging and metadata publication, State-owned `etc/` and
`var/` initialization, State registry publication, conventional Kernel and
Initramfs artifact creation or validation, BLS entry publication and next-boot selection, Deployment or State
removal, and Deployment and artifact garbage collection.

Recovery must be idempotent or must reliably identify and reconcile incomplete
work without deleting resources that remain referenced.

## Filesystem portability

The reliability model must work on the supported filesystem set, including ext4
and Btrfs. It must state which guarantees rely on POSIX operations,
Linux-specific interfaces, filesystem-specific capabilities, or explicit
implementation constraints.

Required testing should cover crash points, concurrent operations, power-loss
assumptions, metadata preservation, and GC/reference races.
