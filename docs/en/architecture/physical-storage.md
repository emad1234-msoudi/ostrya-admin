# Physical Storage and Sysroot Model {#physical-storage-sysroot}

## Purpose

Physical Storage is the persistent filesystem managed by one Ostrya-admin
Sysroot. It contains State and Deployment data and the local Ostrya repository.
It is distinct from the final Composefs root assembled during boot.

The physical `boot/` directory is part of this layout. It is the required mount
point for the installation's XBOOTLDR filesystem; it is not the ESP and is not a
substitute boot store when XBOOTLDR is detached.

## Canonical top-level layout

~~~text
Physical Storage/
├── boot/                         # required XBOOTLDR mount point
├── state/
│   └── <state-id>/
│       ├── var/
│       ├── etc/                     # State-scoped OverlayFS upper
│       ├── .etc-work/
│       ├── deployments.toml         # State Deployment registry/outcomes
│       └── deployments/
│           └── <deployment-id>/
│               └── deploy.toml
├── tmp/                          # transient backing for /tmp; not State data
└── ostrya/
    ├── repo/                     # Ostrya-owned repository
    └── boot-staging/             # Admin-owned temporary build/cache data
~~~

The State and Deployment path grammar remains governed by the identity
specification. The top-level ownership is fixed:

- Ostrya owns repository internals below `ostrya/repo/`.
- Ostrya-admin owns State/Deployment metadata, State `var/`, State `etc/`, State
  `.etc-work/`, and `ostrya/boot-staging/`.
- Each State owns exactly one independent `var/` and one persistent `etc/`
  upper, shared by its Deployments, plus one `.etc-work/` and
  `deployments.toml`.
- Each Deployment owns only its `deploy.toml` metadata.
- `boot/` is the mount point for the assigned XBOOTLDR.

## Sysroot identity

Each Sysroot has both a human-readable Sysroot ID and a stable Sysroot UUID. The
Sysroot UUID identifies its private namespace on a shared XBOOTLDR and remains
stable for the lifetime of that Sysroot. It is not derived from a Deployment ID
or Commit checksum.

The Physical Storage filesystem UUID, GPT partition PARTUUID, and optional Btrfs
subvolume locator identify where the Sysroot is physically stored. They are
locators, not replacements for the logical Sysroot UUID. An independent clone
receives a new Sysroot UUID; a snapshot restore of the same logical Sysroot
preserves its UUID. A Btrfs subvolume may be used, but correctness must not
depend on Btrfs-only features.

## Relationship to ESP, XBOOTLDR, and $BOOT

Ostrya supports UEFI only and requires XBOOTLDR for every supported
installation. On GPT, UAPI.1 defines `$BOOT` as XBOOTLDR when present; therefore
Ostrya's `$BOOT` is always the assigned XBOOTLDR. The ESP remains a separate
partition containing the external Boot Manager and its required files.

The actual XBOOTLDR filesystem is mounted at Physical Storage `boot/`, visible
as `/sysroot/boot` during early boot and as final `/boot` after root transition.
When both partitions exist, the ESP is separately mounted at `/efi`.

UAPI defines one ESP and at most one XBOOTLDR of each type per GPT disk, shared
by all operating systems installed on that disk. Ostrya follows this shared
partition model; it does not create a private XBOOTLDR for every installation.
Each Ostrya Sysroot instead owns a UUID-scoped namespace within the shared
filesystem.

## Repository placement

The primary Ostrya repository remains at Physical Storage `ostrya/repo/`.
XBOOTLDR is a boot-resource filesystem containing BLS entries, UKI/Addon
artifacts, and small Ostrya boot metadata. It is not the primary repository.

The initial XBOOTLDR interoperability profile is VFAT. Do not assume POSIX
ownership, permissions, symlinks, case sensitivity, hardlinks, repository
locking, or native repository semantics on it.

## Runtime visibility

During early boot, Physical Storage is mounted at `/sysroot` and XBOOTLDR at
`/sysroot/boot`. The final Composefs root must preserve Physical Storage as
runtime `/sysroot` and expose the same XBOOTLDR as `/boot`. The ESP remains
separate at `/efi` when present.

This is not a temporary presentation of an unrelated filesystem: Physical
Storage is the actual persistent Sysroot layout, and `/sysroot` is its runtime
access path. Mount propagation and soft-reboot behavior must preserve the
relationship.

## Offline preparation

Physical Storage `boot/` must exist as a mount-point directory even when
XBOOTLDR is not currently mounted. A Deployment may be prepared offline and its
kernel/initramfs-derived artifacts may be built or cached under
`ostrya/boot-staging/`. Admin must never write published boot files into the
underlying unmounted `boot/` directory.

A Deployment prepared while XBOOTLDR is detached is not boot-published and
cannot be activated for boot until the actual XBOOTLDR is mounted,
identity-validated, and publication has completed. See the Storage Layout
specification for the transaction sequence.

## Filesystem compatibility

Physical Storage targets ext4 and Btrfs without requiring Btrfs-only snapshots,
subvolumes, or other Btrfs-only correctness mechanisms. XBOOTLDR has a separate
firmware/Boot Manager compatibility profile, initially VFAT. Its
case-insensitive filename behavior and restricted file types must be handled
explicitly.

## Invariants

1. Physical Storage contains `boot/`, `state/`, and `ostrya/`.
2. `boot/` always exists and is the required XBOOTLDR mount point.
3. XBOOTLDR is mandatory for supported Ostrya installations.
4. XBOOTLDR is shared by operating systems on the same GPT disk.
5. Every Sysroot has a stable UUID namespace on XBOOTLDR.
6. The primary Ostrya repository remains on Physical Storage.
7. State `var/`, State `etc/`, State `.etc-work/`, its `deployments.toml`, and
   Deployment metadata remain on Physical Storage.
8. Runtime `/sysroot`, `/sysroot/boot`, final `/boot`, and `/efi` preserve the
   defined filesystem identities.
