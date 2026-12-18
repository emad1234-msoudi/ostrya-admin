# Physical Storage and Sysroot Model {#physical-storage-sysroot}

## Purpose

Physical Storage is the persistent filesystem managed by one Ostrya-admin
Sysroot. It contains State and Deployment data and the local Ostrya repository.
It is distinct from the final Composefs root assembled during boot.

The physical `boot/` directory is the required mount point for the installation's
XBOOTLDR filesystem; it is not the ESP and is not a substitute boot store when
XBOOTLDR is detached.

## Canonical top-level layout

~~~text
Physical Storage/
├── boot/                         # required XBOOTLDR mount point
├── tmp/                          # persistent Sysroot-backed /tmp target
├── state/
│   └── <state-id>/
│       ├── deployments.toml      # State deployment outcome registry
│       ├── etc/                  # State-wide OverlayFS upper for /etc
│       ├── var/                  # State-wide persistent /var
│       ├── .etc-work/             # active /etc OverlayFS work directory
│       └── deployments/
│           └── <deployment-id>/
│               └── deploy.toml
└── ostrya/
    ├── repo/                     # Ostrya-owned repository
    └── boot-staging/             # Admin-owned temporary build/cache data
~~~

The exact identifier path grammar is governed by the identity specification.
Ownership is fixed:

- Ostrya owns repository internals below `ostrya/repo/`.
- Ostrya-admin owns State/Deployment metadata, State `etc/`, `var/`,
  `.etc-work/`, and `ostrya/boot-staging/`.
- A State owns exactly one `etc/`, one `var/`, one `.etc-work/`, and its
  Deployment collection.
- A Deployment owns its `deploy.toml` and immutable-content/boot associations;
  it does not own mutable `etc/` or `var/`.
- `boot/` is the mount point for the assigned XBOOTLDR.

## Sysroot identity

Each Sysroot has a human-readable Sysroot ID and a stable Sysroot UUID. The
UUID identifies its private namespace on a shared XBOOTLDR and remains stable
for the lifetime of that Sysroot. It is not derived from a Deployment ID or
Commit checksum.

An independent clone receives a new Sysroot UUID. A snapshot restore that
restores the same logical Sysroot preserves its UUID. Physical filesystem UUID,
GPT PARTUUID, and optional Btrfs subvolume locator identify storage location;
they are not replacements for the logical Sysroot UUID.

## Relationship to ESP, XBOOTLDR, and $BOOT

Ostrya supports UEFI only and requires XBOOTLDR for every supported
installation. On GPT, UAPI.1 defines `$BOOT` as XBOOTLDR when present;
therefore Ostrya's `$BOOT` is always the assigned XBOOTLDR. The ESP remains
separate and contains the external Boot Manager and its required files.

The actual XBOOTLDR filesystem is mounted at Physical Storage `boot/`, visible
as `/sysroot/boot` during early boot and as final `/boot` after root
transition. The ESP is separately mounted at `/efi`.

UAPI defines shared ESP/XBOOTLDR partitions per GPT disk. Ostrya follows this
shared partition model; each Sysroot owns a UUID-scoped namespace within the
shared XBOOTLDR.

## Repository placement and filesystem profile

The primary Ostrya repository remains at Physical Storage `ostrya/repo/`.
XBOOTLDR contains BLS entries, conventional Kernel/Initramfs artifacts, and
small Ostrya boot metadata; it is not the primary repository.

The initial XBOOTLDR interoperability profile is VFAT. Do not assume POSIX
ownership, permissions, symlinks, case sensitivity, hardlinks, repository
locking, or native repository semantics on it.

Physical Storage targets ext4 and Btrfs without requiring Btrfs-only
correctness features.

## Runtime visibility

During early boot, Physical Storage is mounted at `/sysroot` and XBOOTLDR at
`/sysroot/boot`. The final Composefs root preserves Physical Storage as
runtime `/sysroot` and exposes the same XBOOTLDR as `/boot`. The ESP remains
separate at `/efi`.

The persistent Physical Storage layout exists before boot; `/sysroot` is its
runtime access path, not a temporary presentation of an unrelated filesystem.

## Offline preparation

Physical Storage `boot/` must exist as a mount-point directory even when
XBOOTLDR is not mounted. Offline preparation must not write into the unmounted
`boot/` directory. Boot artifacts may be staged under
`ostrya/boot-staging/` until the actual XBOOTLDR is mounted and validated.
