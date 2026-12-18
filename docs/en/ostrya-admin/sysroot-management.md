# Sysroot Management {#sysroot-management}

## Purpose

The Sysroot is the administrative context representing one Ostrya-managed
installation. Ostrya-admin opens and manages this context whether the
installation is offline or is the currently booted system.

A Sysroot is not synonymous with the final Composefs root. It is the management
view of the installation's Physical Storage, including State and Deployment
metadata, the Ostrya repository, and project-managed boot resources.

## Instance ownership

One OstryaAdmin instance manages one Sysroot. This is an owner-confirmed
architectural constraint.

A library caller that needs to manage two independent installations must create
separate instances. The library must not silently switch a live instance between
unrelated Sysroots, because cached descriptors, locks, runtime identity, and
transaction state are scoped to the selected installation.

The final Rust type names and constructor signatures remain open. The conceptual
API must provide explicit construction/opening against a target and a distinct
path for opening the current installation when that operation is safe and
unambiguous.

## Sysroot lifecycle

The Sysroot lifecycle has the following conceptual stages:

1. **Locate:** identify the Physical Storage root and any required associated
   filesystems.
2. **Open:** establish a stable handle to the target root and its management
   metadata.
3. **Initialize:** create the required Ostrya-admin-managed layout when
   explicitly requested for a new installation.
4. **Load:** read and validate the installation's State and Deployment
   inventory.
5. **Classify:** determine whether the target is offline or is the currently
   booted installation.
6. **Operate:** perform read-only inspection or a permitted mutation under the
   required lock and transaction rules.
7. **Refresh:** reload or reconcile cached state after external changes or
   completed mutations.
8. **Close:** release descriptors, locks, and transient resources.

Opening an existing Sysroot must not implicitly initialize or repair it.
Initialization and repair are explicit operations with separately defined
preconditions.

## Offline management

Offline management targets a Sysroot that is not backing the current running
root. It is required for installation, recovery, image maintenance, deployment
preparation, deployment removal, and administration from a rescue environment.

Offline operations must not assume that runtime-only state such as `/run`
metadata exists. The absence of runtime boot evidence is not proof that an
arbitrary Deployment is safe to delete; the library must establish that the
target Sysroot is genuinely not the active system and apply conservative
validation.

The library must validate that supplied paths resolve to the intended Physical
Storage and must avoid following attacker-controlled symlinks outside that root.
Descriptor-relative filesystem access and no-follow semantics should be
evaluated in the implementation specification.

## Online management

Online management targets the Sysroot that backs the running system. It is a
first-class supported mode, not an exceptional workaround.

Before a destructive or boot-sensitive operation, Ostrya-admin must establish:

- which Deployment backs the running root;
- which State owns that Deployment;
- which repository Commit and Composefs image it requires;
- which configuration and persistent data remain live;
- which boot entry and boot artifacts describe the running or next-boot system;
- whether the operation would alter a resource currently required by the running
  system.

The library must not infer booted identity from a persisted `booted = true`
field in `deploy.toml`. That metadata is not authoritative runtime evidence.

Online operations may require narrowly scoped mount-namespace handling or
explicit mount-policy coordination. The exact mechanism must be designed for
Ostrya's Physical Storage model; libostree's mount-namespace helpers are
behavioral references, not an API requirement.

## Validation and health inspection

Sysroot validation should be separated from mutation. At minimum, inspection
must be able to report:

- whether the expected top-level layout is present;
- whether the Ostrya repository can be opened;
- whether State metadata is parseable and internally consistent;
- whether each Deployment metadata record has a valid identity and Commit
  reference;
- whether the owning State's `etc/` upper and `.etc-work/` exist and are valid;
- whether boot-entry references resolve to known Deployments;
- whether required Kernel and Initramfs artifacts exist and pass their
  applicable validation;
- whether runtime evidence identifies a booted Deployment;
- whether incomplete administrative transactions require recovery.

A validation report should distinguish fatal corruption, recoverable
inconsistency, missing optional resources, unsupported schema versions, and
conditions requiring operator intervention. A read-only validation operation
must not silently rewrite the installation.

## Physical Storage and associated filesystems

The agreed conceptual on-disk layout is:

```text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
```

The ESP is a separate EFI filesystem. XBOOTLDR is mandatory for every supported
Ostrya installation and is the UAPI `$BOOT` filesystem. The shared per-disk
XBOOTLDR is mounted at Physical Storage `boot/`; it contains BLS entries,
per-Sysroot boot inventory, success history, and conventional Kernel/Initramfs
artifacts. The main repository and State data remain on Physical Storage.

Each Sysroot has a human-readable Sysroot ID and stable Sysroot UUID. The UUID
selects its namespace on shared XBOOTLDR; filesystem UUID, PARTUUID, and
optional Btrfs subvolume locator identify physical storage location. Sysroot
opening must validate the actual XBOOTLDR mount source rather than trusting its
mount path alone. See [Storage Layout](../specifications/storage-layout.md).

## Filesystem compatibility

The design must not depend on Btrfs-only features; ext4 and Btrfs are explicit
compatibility targets. Atomic rename, file and directory synchronization, mount
boundaries, permissions, extended attributes, ACLs, security labels, and
OverlayFS constraints must be handled explicitly. Atomicity across different
filesystems must never be assumed.

## Reload and stale state

A Sysroot handle may cache directory descriptors and parsed metadata. It must
define when that cache becomes invalid, how an external change is detected, and
how a caller explicitly reloads state.

A library instance must not continue a mutation using stale Deployment inventory
after another process has changed the same Sysroot. The lock and transaction
contract must govern reload timing and conflict detection.

## libostree comparison

libostree's `OstreeSysroot` is an accessor for a physical root filesystem and
exposes initialization, loading, unloading, booted-state inspection, repository
access, and locking. Its documentation explicitly warns that a Sysroot object is
not inherently safe for concurrent use by threads or external processes and
provides an explicit lock API.

Ostrya-admin adopts the Sysroot-as-management-context concept and the need for
explicit concurrency control. It does not adopt the OSTree directory layout or
assume that a checkout-based deployment is present. The Composefs root and
separate Ostrya repository must be resolved according to Ostrya's own
interfaces.

Primary references:
- [OstreeSysroot
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [libostree Sysroot
  implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)

## Open questions

- What exact path and discovery rules identify Physical Storage in offline and
  online contexts?
- How is the required XBOOTLDR and its per-disk BootStore identity represented
  in the Sysroot object?
- What runtime evidence and mount namespace rules are required for online
  mutation?
- Which operations require elevated privileges, and how are capabilities
  checked?
- What is the reload and external-change detection contract?
- Which validation failures are recoverable automatically, and which require
  explicit repair?
