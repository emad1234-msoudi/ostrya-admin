# Ostrya Project Architecture Context

This file preserves owner-confirmed project context for AI agents. It is an
orientation source, not a substitute for detailed specifications, accepted
ADRs, or verification against upstream sources.

## 1. Project purpose

Ostrya is an immutable Linux operating-system architecture built around the
Ostrya repository library and Composefs images. This repository documents
Ostrya-admin, the Rust library managing one Sysroot, and Ostrya-bootup, the
early-boot component resolving a Deployment and assembling the final Composefs
root. The ADS is documentation-first; never imply implementation without
evidence.

## 2. Component boundaries

Ostrya owns repository commits, objects, Composefs image objects/attachments,
repository verification, repository transactions, and repository-level GC.
Ostrya-admin uses public Ostrya APIs and never manipulates repository internals.

One OstryaAdmin instance manages one Sysroot. Admin owns State/Deployment
lifecycle, upgrade preparation, explicit next-boot activation and rollback,
runtime identity/protection, Sysroot and BootStore coordination, transactions,
BLS Type #1 entries, boot artifacts, and system-level GC.

Bootup owns early boot through final root assembly and root transition. It does
not create/delete Deployments, fetch normal upgrades, choose activation policy,
perform rollback, edit BLS entries, or run GC.

The project is UEFI-only. Admin and Bootup must not install, build, internally
configure, update, replace, or maintain the external Boot Manager; they do not
manage firmware NVRAM BootOrder. Visor is a possible future candidate, not a
current dependency or proven-compatible target.

## 3. Physical Storage and mandatory XBOOTLDR

Each Sysroot has its own Physical Storage filesystem:

~~~text
Physical Storage/
├── boot/                         # required XBOOTLDR mount point
├── tmp/                          # persistent Sysroot-backed /tmp target
├── state/
│   └── <state-id>/
│       ├── deployments.toml      # durable State deployment outcomes
│       ├── etc/                  # shared /etc OverlayFS upper
│       ├── var/                  # shared persistent /var
│       ├── .etc-work/             # active /etc OverlayFS work directory
│       └── deployments/
│           └── <deployment-id>/
│               └── deploy.toml
└── ostrya/
    ├── repo/                     # Ostrya-owned repository
    └── boot-staging/             # Admin-owned build/cache/transaction area
~~~

Physical Storage `boot/` is the required XBOOTLDR mount point, not the ESP or
a fallback store while unmounted. At runtime Physical Storage is mounted at
`/sysroot` and XBOOTLDR at `/sysroot/boot`; the same XBOOTLDR remains visible
as final `/boot`. The ESP is separate at `/efi`.

Ostrya requires XBOOTLDR for every supported installation. UAPI.1 defines
ESP/XBOOTLDR as shared by all OS installations on one GPT disk, with at most
one partition of each type per disk. Ostrya follows that shared-per-disk model.
Each Sysroot has a human-readable ID and a stable Sysroot UUID namespace under
`$BOOT/ostrya/<sysroot-uuid>/`. An independent clone receives a new Sysroot
UUID; a snapshot restore of the same logical Sysroot preserves its UUID.

The shared XBOOTLDR contains the standard shared `loader/entries/`, one
per-Sysroot boot inventory `deployment.toml`, one historical
`boot-success.toml`, and that Sysroot's conventional Kernel and Initramfs
artifacts. The primary repository remains on Physical Storage under
`ostrya/repo/`.

## 4. State and Deployment model

A State owns exactly one `etc/` upper, one `var/`, one `.etc-work/`, one
`deployments.toml` registry, and its Deployment collection. Every Deployment
in that State shares the same `etc/` and `var/`; different States share
neither.

The selected Commit's Composefs image supplies `/usr/etc` as the OverlayFS
lower. The State's `etc/` is the shared upper and its `.etc-work/` is the
workdir. Deployment creation does not copy an `etc/` upper; there is no
Deployment-specific `etc/` and no OSTree three-way merge. Rollback changes the
immutable Root/Commit but does not roll back State-owned `etc/` or `var/`.

The Commit's `/var` must be empty. Ostrya adopts the OSTree-style persistent
path mapping: `/home` → `/var/home`, `/opt` → `/var/opt`,
`/srv` → `/var/srv`, `/root` → `/var/roothome`,
`/usr/local` → `/var/usrlocal`, and `/mnt` → `/var/mnt`.
`/tmp` is the exception and maps to Physical Storage `/sysroot/tmp`.
These are Ostrya profile decisions informed by OSTree guidance, not FHS
mandates.

Each Deployment has `deploy.toml` for its identity and immutable content
reference. The owning State's `deployments.toml` records its durable outcome:
ready but not yet successfully booted, successfully booted/used, or incomplete
because its boot attempt failed or did not complete. This is not a large
internal state machine.

Current Booted identity is a runtime fact published under `/run/ostrya/` by
Bootup after successful root transition. Next-boot selection is a separate
external Boot Manager integration fact. Neither is represented by a mutable
`booted = true` field in persistent metadata.

## 5. Boot artifacts and transactions

The current baseline is conventional Kernel Artifact via BLS `linux`,
conventional Initramfs Artifact via `initrd`, and a Deployment-specific BLS
Type #1 entry with `architecture` and `options`. Kernel and Initramfs are
independent artifact types and may be shared independently when compatible.
Their pre-execution authentication remains an unresolved security requirement.

The former Kernel UKI + PE Addon design is retained in
`docs/en/proposals/uki-addon-boot-architecture.md` as a deferred proposal, not
the current baseline.

Offline preparation may stage artifacts under `ostrya/boot-staging/`; it must
not write into the unmounted `boot/` directory. Publication requires the real
XBOOTLDR mounted and validated. The publication order is artifacts,
per-Sysroot inventory, then BLS entry last.

Admin does not own the external Boot Manager. The Sysroot lock protects
installation metadata; a BootStore-scoped host runtime lock coordinates
Sysroots mutating a shared XBOOTLDR. Ostrya repository locking remains owned by
Ostrya. Multi-disk GC computes the union of references across every required
BootStore and fails closed if one cannot be inspected.

## 6. Architectural principles

- Composefs-native final root; no OSTree checkout model.
- Ostrya owns repository internals; Admin uses public APIs.
- Keep repository, Admin, Bootup, and Boot Manager responsibilities distinct.
- Separate Deployment preparation from next-boot activation.
- Preserve Physical Storage as runtime `/sysroot` and XBOOTLDR as `/boot`.
- Use shared per-disk XBOOTLDR with per-Sysroot UUID namespaces.
- Keep the main repository on Physical Storage, not VFAT XBOOTLDR.
- Make BLS the final publication step and GC inventory/reference-aware.
- Support offline preparation without using an unmounted mount point as storage.
- Protect live, next-boot, retained, pinned, and recoverable resources.
- Target ext4 and Btrfs without mandatory Btrfs-only correctness dependencies.
- Do not prescribe internal algorithms where a behavioral contract is enough.
- Record unknowns instead of inventing implementation details.

## 7. Primary references

- [Ostrya 0.20.0 baseline](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e)
- [UAPI.1 Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
- [UAPI.2 Discoverable Partitions](https://uapi-group.org/specifications/specs/discoverable_partitions_specification/)
- [UAPI.5 Unified Kernel Images](https://uapi-group.org/specifications/specs/unified_kernel_image/)
- [OSTree persistent path mapping](https://ostreedev.github.io/ostree/adapting-existing/)
- [libostree Sysroot source](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)

These references support specific claims; they do not prove Ostrya
implementation or Boot Manager conformance.
