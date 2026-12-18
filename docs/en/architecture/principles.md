# Architecture Principles {#architecture-principles}

The following principles guide detailed specifications. They are intended to
prevent accidental coupling and to make safety properties reviewable.

## 1. Repository and system management are separate layers

Ostrya owns repository and content primitives. Ostrya-admin owns the
operating-system installation lifecycle. Higher-level operations may coordinate
both layers, but must not duplicate repository internals.

## 2. Administration works online and offline

Ostrya-admin must be able to manage an installation that is not currently booted
and an installation that is running. The implementation must detect the relevant
context and enforce the constraints of each mode.

Online and offline operation are modes of the same management library, not
separate products with unrelated semantics.

## 3. One Sysroot context per admin instance

A single Ostrya-admin instance is scoped to one Sysroot. The architecture does
not require one instance to coordinate multiple independent Sysroots.

## 4. Deployment creation and boot selection are separate

Creating or preparing a deployment must not implicitly change which deployment
is selected for the next boot. Activation is an explicit management operation.

Changing deployments takes effect through a subsequent reboot and selection of
the intended boot entry. The architecture does not promise an in-place runtime
switch of the root filesystem.

## 5. The booted deployment is protected

The Deployment currently backing the running system, its required Commit and
repository content, its owning State's shared `etc/` and `var/`, and its boot
artifacts must be protected from accidental removal by garbage collection or
conflicting administrative operations.

The detailed protection graph, reference accounting, pinning policy, and
crash-safe GC protocol remain to be specified.

## 6. Bootup is policy-light and deployment-agnostic

Ostrya-bootup boots the deployment selected for the current boot. It does not
own upgrade, rollback, retention, or deployment creation policy. Those decisions
belong to Ostrya-admin.

## 7. External Boot Manager ownership remains outside project scope

The project does not install, build, patch, or modify the bootloader itself. It
manages standard boot entries and deployment-associated artifacts within the
project's defined scope.

## 8. Prefer standards and verified behavior

UAPI specifications and the actual behavior of referenced projects are primary
sources for externally defined behavior. A project-specific constraint must be
labeled as such. A feature must not be attributed to a standard unless the
relevant specification defines it.

## 9. Filesystem portability is a design constraint

The storage and transaction model must not rely on Btrfs-only semantics. The
design explicitly targets ext4 and Btrfs. Atomicity, durability, locking,
overlay behavior, and crash recovery must be specified against the actual
filesystem guarantees used.

## 10. Persistent state has explicit ownership

Each State owns an independent `var/` directory and one persistent `/etc` upper
shared by its Deployments. Different States share neither. The selected image
provides `/usr/etc` as lower; the State owns the OverlayFS upper and workdir.
Rollback preserves State data.

## 11. Boot success has a bounded definition

A boot is successful for Ostrya-bootup when its defined boot procedure and root
assembly complete successfully, including the root transition. This result does
not certify the health of every later userspace service.

## 12. Architecture claims must be traceable

Every important external claim should reference an authoritative specification,
project documentation, source code, or reproducible test. Unverified details
must remain explicitly unresolved.
