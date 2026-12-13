# Physical Storage Discovery {#ostrya-bootup-storage-discovery}

## Purpose and storage model

Storage discovery identifies the Physical Storage belonging to the
installation selected by the external boot chain. The conceptual top-level
layout is:

~~~text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
~~~

The complete hierarchy and partition/mount relationships belong to the
Storage Layout specification. Ostrya owns the internal repository format;
bootup accesses it through Ostrya APIs.

## Inputs and discovery procedure

Discovery requires the approved storage locator, selected Deployment ID,
supported device/filesystem drivers, and expected installation structure.
The locator is TBD. Filesystem UUID, PARTUUID, GPT partition type, label,
or a kernel parameter are candidates, not decisions.

Logical procedure:

1. Parse the storage locator.
2. Enumerate candidate devices and partitions.
3. Resolve the locator to exactly one candidate.
4. Verify filesystem type and expected installation structure.
5. Mount at the designated initramfs staging location.
6. Verify required top-level directories and metadata roots.
7. Confirm that the selected Deployment belongs to this installation.
8. Expose repository and State paths to later phases.

Zero matches, multiple matches, unsupported filesystems, invalid
installation structure, or I/O errors cause failure. Bootup must not guess.

## Filesystem compatibility

The architecture explicitly targets ext4 and Btrfs without requiring
Btrfs subvolumes, snapshots, or other Btrfs-only correctness dependencies.
The supported filesystem profile must define requirements for permissions,
ownership, xattrs, ACLs where needed, OverlayFS upper/work semantics,
repository reads, and durability. Exact versions/features belong in the
Storage Layout specification and validation matrix.

## Mount policy

The project has not selected whether Physical Storage is mounted read-write
from the beginning, mounted read-only and later remounted, or exposed
through a granular arrangement. No mount flags are prescribed here.

Repository resolution must not mutate repository content; deploy.toml is
not rewritten during boot; State var and .etc-work must be writable where
required; Boot Manager private configuration is never modified by bootup.

## ESP, XBOOTLDR, and boot/

Physical Storage boot/ is not automatically the ESP and does not define
the UAPI $BOOT filesystem. UAPI distinguishes the ESP and optional
XBOOTLDR. Ostrya-admin manages BLS entries and boot artifacts under the
applicable contracts. The kernel and initramfs have already been loaded
when bootup starts, so bootup does not mount or modify the ESP merely to
assemble the root unless a separately specified requirement needs it.

Reference: [UAPI Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Runtime Sysroot

Physical Storage must remain reachable after root transition through the
runtime /sysroot arrangement. /sysroot is a runtime mount location, not
a top-level on-disk directory requirement. Exact mount graph, propagation,
and write policy remain open.

## Failure conditions

Distinguish missing/malformed locator, no match, ambiguous match, device
unavailable, unsupported filesystem, mount failure, missing required
directory, invalid installation metadata, Deployment/installation mismatch,
and I/O errors. Stable identifiers belong to the Boot Error specification.

## Open questions

Final locator and cmdline representation; supported filesystem feature
matrix; staging mountpoint; mount/remount policy; multi-filesystem storage;
encrypted-storage unlock contract; and runtime /sysroot topology.
