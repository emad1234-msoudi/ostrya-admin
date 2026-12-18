# Runtime Management {#runtime-management}

## Purpose

Runtime management covers the administrative responsibilities that depend on the
currently running installation. It is owned by Ostrya-admin, even though the
actual boot and root assembly are performed by Ostrya-bootup.

The library must work both when the Sysroot is offline and when it is the active
system. Online operation requires a reliable distinction between the booted
Deployment and Deployments merely prepared or selected for a future boot.

## Booted Deployment identity

The booted Deployment is the Deployment whose Composefs-based root currently
backs the running system.

Ostrya-admin must not trust a mutable `booted` flag in `deploy.toml`. Such a
field can become stale after crashes, rollback, manual boot selection, or
recovery. Runtime identity must come from an explicit boot contract established
by Ostrya-bootup and preserved in a trustworthy runtime context.

The final Admin/Bootup contract must define:

- which Deployment ID was selected by the boot chain;
- which Sysroot and State it belongs to;
- the evidence that root assembly completed;
- how that evidence is exposed after `switch_root`;
- how Admin validates that runtime evidence against the physical Deployment and
  Commit;
- how the evidence is cleared or superseded on reboot.

A kernel command-line Deployment ID is an input to Bootup, not by itself proof
that root assembly succeeded. Admin must distinguish requested identity from
successfully booted identity.

## Boot success boundary

The owner's accepted success criterion is that Ostrya-bootup has completed its
required boot procedure and root assembly successfully, including the transition
to the final root.

Later userspace service health is not part of this boot-success criterion. Admin
must not redefine boot success as "all critical services are healthy" unless a
future owner-approved decision changes the boundary.

The durable and runtime representation of this success result remains part of
the shared Admin/Bootup contract and Package 3.

## Runtime protection

When the current Sysroot is booted, Ostrya-admin must protect all resources
required by the running system. At minimum, the protected set includes:

- the booted Deployment metadata and its owning State's shared `etc/` upper;
- the Commit and all repository objects required to resolve its image;
- the Composefs image and related repository attachments;
- the State's persistent `var/` and `etc/` data;
- the Kernel and Initramfs used for the boot;
- the BLS entry and any boot metadata needed to preserve the valid boot path;
- resources referenced by active transactions or recovery records.

The running Deployment remains protected even if it is not the next-boot
selection. Conversely, a Deployment selected for next boot must be protected
even if it is not currently booted.

## Status reporting and reconciliation

A structured read-only status result should report, when available, Sysroot
identity and mode, booted Deployment and evidence validity, next-boot selection
and its validation state, Deployment lifecycle and protection facts, active or
incomplete transactions, lock/recovery state, and BLS or artifact consistency
findings.

The API must distinguish a definite negative from unavailable or inconsistent
evidence. An unknown Booted Deployment is not equivalent to there being no
Booted Deployment. Reconciliation may compare runtime evidence, persistent
metadata, BLS entries, and next-boot selection, but must report disagreement
rather than silently rewriting boot selection.

For an offline Sysroot, the host process has no live Booted Deployment evidence
for that target. This does not prove that the target machine is powered off or
that another running instance is not using the mounted storage. Persistent
metadata can support planning but must not be presented as live runtime
evidence.

## Runtime operations

Ostrya-admin may expose read-only status and controlled mutation operations in
online mode. Examples include enumerating Deployments, reporting the booted and
next-boot identities, preparing a future Deployment, changing retention,
activating a Deployment for the next boot, and running safe cleanup.

Any operation that can alter or detach live resources must define an explicit
online safety policy. The library must not unmount or replace the active root,
State `var/`, or other resources required by the running system as a side effect
of Deployment administration.

## Runtime metadata and observability

The exact runtime path and format for Bootup's result are not fixed in this
document. A runtime record should be bound to the current boot instance and
should identify the Deployment and State without being confused with persistent
Deployment metadata.

Status reporting should distinguish "Bootup selected this Deployment", "root
assembly completed", and "Admin verified this as the current backing
Deployment". These are separate facts with different evidence.

## libostree comparison

libostree detects the booted Deployment using boot-time metadata and information
about the backing root, rather than trusting an arbitrary mutable field in a
Deployment's origin metadata. Its Sysroot API exposes booted-state inspection
after initialization.

Ostrya adopts the requirement for authoritative booted Deployment detection and
live-resource protection. Its evidence mechanism must be designed for a
Composefs root and the separate Ostrya-bootup component; OSTree's `ostree=...`
boot argument and backing-directory identity implementation are references, not
a drop-in contract.

Primary references:
- [OstreeSysroot
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [libostree Sysroot
  implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)

## Open questions

- What runtime record does Bootup publish, and where is it stored?
- What exact durable boot-outcome fields and update protocol are required in the
  State's `deployments.toml`, separately from current runtime Booted identity
  under `/run/ostrya/`?
- How does Admin distinguish a stale record from one belonging to the current
  boot instance?
- Which online operations are allowed without a private mount namespace?
- How are runtime protections enforced if the booted Deployment's BLS entry is
  manually altered?
