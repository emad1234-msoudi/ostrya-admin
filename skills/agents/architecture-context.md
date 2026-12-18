# Ostrya Project Architecture Context

This file preserves owner-confirmed project context for AI agents. It is an
orientation source, not a substitute for detailed specifications, accepted
ADRs, or verification against upstream sources.

## 1. Project purpose

Ostrya is an immutable Linux operating-system architecture built around the
Ostrya repository library and Composefs images. This repository documents:

- **Ostrya-admin** — a Rust library managing one installed Sysroot and its
  State/Deployment lifecycle, activation, boot resources, transactions, and GC.
- **Ostrya-bootup** — the early-boot component resolving a Deployment and
  assembling the final Composefs root through root transition.

The ADS is documentation-first. Never imply implementation without evidence.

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

The project is UEFI-only. Ostrya-admin and Bootup must not install, build,
internally configure, update, replace, or maintain the external Boot Manager;
they do not manage firmware NVRAM BootOrder. Visor is a possible future
candidate, not a current dependency or proven-compatible target.

## 3. Physical Storage and mandatory XBOOTLDR

Each Sysroot has its own Physical Storage filesystem:

~~~text
Physical Storage/
├── boot/                         # required XBOOTLDR mount point
├── tmp/                          # transient /tmp backing, outside State var
├── state/
│   └── <state-id>/
│       ├── var/
│       ├── etc/                     # State-scoped OverlayFS upper
│       ├── .etc-work/
│       ├── deployments.toml         # State Deployment registry/outcomes
│       └── deployments/
│           └── <deployment-id>/
│               └── deploy.toml
└── ostrya/
    ├── repo/                     # Ostrya-owned repository
    └── boot-staging/             # Admin-owned build/cache/transaction area
~~~

Physical Storage `boot/` is a real directory and the required mount point for
the assigned XBOOTLDR. It is not the ESP and is not a fallback boot store while
unmounted. At runtime, Physical Storage is mounted at `/sysroot` and XBOOTLDR
at `/sysroot/boot`; the same XBOOTLDR remains visible as final `/boot`. The
ESP is separate at `/efi`.

Ostrya requires XBOOTLDR for every supported installation. UAPI.1 makes it
optional generally, but defines ESP/XBOOTLDR as shared by all OS installations
on the same GPT disk, with at most one partition of each type per disk.
Ostrya follows the shared-per-disk model. Two Ostrya installations on one disk
share its ESP/XBOOTLDR but retain independent Physical Storage, State data, and
repository.

Each Sysroot has both a human-readable Sysroot ID and a stable Sysroot UUID.
The UUID selects its namespace under
`$BOOT/ostrya/<sysroot-uuid>/`; it is not the filesystem UUID, PARTUUID, State
ID, Deployment ID, or Commit checksum. Filesystem UUID, PARTUUID, and optional
Btrfs subvolume locator identify physical storage location. An independent
clone receives a new Sysroot UUID; a snapshot restore of the same logical
Sysroot preserves its UUID.

The shared XBOOTLDR contains:
- the standard shared `loader/entries/` directory;
- one `ostrya/<sysroot-uuid>/deployment.toml` authoritative boot inventory per
  Sysroot;
- that Sysroot's conventional Kernel and Initramfs artifacts.

The primary Ostrya repository remains on Physical Storage under
`ostrya/repo/`; it is never placed on XBOOTLDR. The initial XBOOTLDR profile
is VFAT and must not be assumed to provide POSIX repository semantics.

## 4. Boot inventory and runtime status

The XBOOTLDR per-Sysroot `deployment.toml` maps Deployment IDs to exact BLS
entry filenames and Kernel Artifact/Initramfs Artifact identities and paths. It is
the primary boot-resource reference source for GC. GC validates listed BLS
entries but does not scan BLS to discover authoritative Deployments. Unknown
or foreign entries are preserved.

Current Booted identity is not written as `booted = true` in the inventory,
State registry, or Deployment metadata. Bootup publishes current runtime
identity under `/run/ostrya/` only after successful root transition. Durable
per-Deployment outcomes belong to the owning State's `deployments.toml`; the
exact schema, reader/validation semantics, writer, and Admin/Bootup handoff remain open under OQ-035. There is
no separate XBOOTLDR `boot-success.toml` record in the current model.

## 5. State and Deployment model

A State owns exactly one independent `var/` and one persistent `etc/` upper,
shared by its Deployments. Different States share neither. Each State also owns
one `.etc-work/` for the active OverlayFS workdir and one `deployments.toml`
registry. Deployments own
`deploy.toml` metadata but no private `etc/` upper. The image's `/usr/etc` is
the lower view. Deployment creation does not copy or fork configuration. A
Deployment switch or Rollback changes Root/Commit while preserving State `etc/`
and `var/`. The State upper and workdir must be on the same filesystem and
cannot be shared by concurrent overlays.

The supported profile's persistent FHS links are `/home` -> `/var/home`,
`/root` -> `/var/roothome`, `/opt` -> `/var/opt`, `/srv` -> `/var/srv`,
`/usr/local` -> `/var/usrlocal`, and `/mnt` -> `/var/mnt`. `/tmp` ->
`/sysroot/tmp` is transient and outside State `var/`. Commit `/var` is empty;
target directories are created in the owning State's `var/` during boot.
`/var/home` is a real State-local directory, not a symlink to global
`/sysroot/home`.

A Deployment identity is independent of its Commit. Multiple Deployments may
reference the same Ostrya Commit.

## 6. Boot artifacts and transactions

The current baseline has three layers:
- conventional EFI PE Kernel Artifact referenced through BLS `linux`;
- separate conventional Initramfs Artifact referenced through BLS `initrd`;
- Deployment-specific BLS Type #1 entry with `architecture` and `options`.

The UEFI kernel is an EFI PE image but is not a project-specific UKI; the
initramfs remains a separate artifact.

Kernel and Initramfs artifacts have independent identities and may be shared
independently by Deployments in the same Sysroot when byte identity and
compatibility permit. Their authentication before execution is an unresolved
security requirement; raw files do not inherit UKI/PE Addon signature coverage.

The former Kernel UKI + PE Addon design is retained in
`docs/en/proposals/uki-addon-boot-architecture.md` as a deferred historical
proposal, not part of the current baseline.

Offline preparation may build/cache artifacts under Physical Storage
`ostrya/boot-staging/`. It must not write into the unmounted `boot/`
directory. Publication requires the real XBOOTLDR mounted and identity
validated. The publication order is artifacts, per-Sysroot inventory, and BLS
entry last.

The Sysroot lock protects installation metadata; a BootStore-scoped host
runtime lock coordinates multiple Sysroots mutating their shared XBOOTLDR.
Never assume lock-file semantics on VFAT. Ostrya repository locking remains
owned by Ostrya.

For multi-disk roots bootable from more than one disk, all required
ESP/XBOOTLDR copies form a BootStore set. Publication synchronizes the set and
GC computes the union of references. If a required store cannot be inspected,
GC fails closed for affected resources.

## 7. Architectural principles

- Composefs-native final root; no OSTree checkout model.
- Ostrya owns repository internals; Admin uses its public APIs.
- Keep repository, Admin, Bootup, and Boot Manager responsibilities distinct.
- Separate Deployment preparation from next-boot activation.
- Preserve Physical Storage as runtime `/sysroot` and XBOOTLDR as `/boot`.
- Use shared per-disk XBOOTLDR with per-Sysroot UUID ownership namespaces.
- Keep the main repository on Physical Storage, not VFAT XBOOTLDR.
- Make BLS the final publication step and GC inventory/reference-aware.
- Support offline preparation without using an unmounted mount point as storage.
- Protect live, next-boot, retained, pinned, and recoverable resources.
- Target ext4 and Btrfs without mandatory Btrfs-only correctness dependencies.
- Record unknowns instead of inventing implementation details.

## 8. Primary references

- [Ostrya 0.20.0 baseline](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e)
- [UAPI.1 Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
- [UAPI.2 Discoverable Partitions](https://uapi-group.org/specifications/specs/discoverable_partitions_specification/)
- [UAPI.5 Unified Kernel Images](https://uapi-group.org/specifications/specs/unified_kernel_image/)
- [bootc PR #2573](https://github.com/bootc-dev/bootc/pull/2573)
- [bootc issue #2653](https://github.com/bootc-dev/bootc/issues/2653)
- [libostree Sysroot source](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)

These references support specific claims; they do not prove Ostrya
implementation or Boot Manager conformance.
