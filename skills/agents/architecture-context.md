# Ostrya Project Architecture Context

This file preserves owner-confirmed project context for AI agents. It is an
orientation source, not a substitute for the detailed ADS, an ADR, a normative
specification, or verification against upstream sources.

## 1. Project purpose

Ostrya is an immutable Linux operating-system architecture built around the
Ostrya repository library and Composefs images. This repository documents two
components:

- **Ostrya-admin** — a Rust library for managing an installed system and its
  lifecycle through a Sysroot.
- **Ostrya-bootup** — the boot-time component that resolves the selected
  Deployment and assembles the final Composefs root, from initramfs through the
  root transition.

Documentation is developed before implementation. Never imply that a described
feature is implemented without evidence.

## 2. Component boundaries

### Ostrya repository library

Ostrya owns repository commits, objects, repository operations, Composefs image
objects or attachments, repository verification, and repository-level GC.
Ostrya-admin must use Ostrya APIs rather than manipulate repository internals.

The owner's API research baseline is Ostrya 0.20.0 at commit
[`43fe5f7960e47e66d665738fbd5e8c69dc701d0e`](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e).
Verify exact APIs against that revision before documenting them.

### Ostrya-admin

Ostrya-admin is a Rust library, not a CLI or a permanently running daemon. One
OstryaAdmin instance manages one Sysroot. Its responsibilities include Sysroot,
State, and Deployment lifecycle; upgrade preparation through Ostrya APIs;
explicit next-boot activation and rollback; runtime identity and protection;
locking and transactions; BLS Type #1 entry and boot-artifact lifecycle; and
system-level GC.

Preparing a Deployment does not implicitly activate it. Switching Deployments
requires a reboot; the running root is not replaced in place.

### Ostrya-bootup

Ostrya-bootup owns early boot and final root assembly. It resolves the selected
Deployment, validates required metadata and resources, resolves the Composefs
image through Ostrya, prepares the root, attaches State-persistent data,
constructs the Deployment-specific `/etc` view, and performs the root
transition.

It does not create or delete Deployments, fetch normal upgrades, choose Default
or Pending policy, perform rollback, manage BLS entries, or run GC.

Boot success means the required boot procedure and root assembly completed,
including transition to the final root. Later userspace service health is
outside this success boundary unless the owner changes the decision.

### External UEFI Boot Manager

The current support scope is UEFI-only. Installing, building, internally
configuring, updating, or modifying the external Boot Manager itself is outside
both Ostrya-admin and Ostrya-bootup.

Ostrya-admin manages project BLS Type #1 entries and associated UKI/PE Addon
artifacts. Do not confuse managing entries and artifacts with managing the Boot
Manager. The accepted minimal artifact profile is: Kernel UKI payload section
`.linux` only; Initramfs PE Addon resource section `.initrd` only. Neither file
includes `.osrel`, `.uname`, or `.cmdline`. The BLS entry carries target
`architecture` and per-Deployment kernel parameters through `options`.
Ostrya-admin signs both finalized PE artifacts before publication. The UAPI BLS
`extra` key references the `.addon.efi` PE Addon; actual Boot Manager and EFI
stub interoperability still requires testing. Visor is a proposed external
option, not a proven-compatible target until tested.

## 3. Physical Storage and root model

The powered-off storage model has these principal areas:

```text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
```

This is a conceptual top-level layout, not a finalized partition or mount map.
The physical `boot/` directory is not itself the ESP. Exact ESP/XBOOTLDR
relationships, UAPI `$BOOT`, mount points, and artifact placement remain subject
to the storage and boot specifications.

The final root is assembled from a Composefs image, not an OSTree checkout.
Runtime `/sysroot` visibility and mount topology must follow the physical-root
model and the relevant specifications; do not invent a separate on-disk
`sysroot/` directory.

The design targets ext4 and Btrfs and must not require Btrfs-only semantics.

## 4. State and Deployment model

A State is an independent OS installation context containing Deployments and
State-owned persistent data.

- Each State owns exactly one independent `var/`.
- Deployments within that State share its `var/`.
- Different States do not share `var/`.
- `var/` is not per-Deployment.
- A State may exist with no Deployments.

A Deployment has an identity independent of its Commit. Multiple Deployments may
reference the same Ostrya Commit. Do not impose a one-Deployment-per-Commit
rule. Each Deployment has `deploy.toml`; its final schema, path grammar, and
integrity model remain to be specified.

Each Deployment owns private `etc/` upper data. The image's `/usr/etc` is the
lower view. A new Deployment receives a copy of the selected source Deployment's
`etc/` upper during creation, not during boot. The project does not adopt
OSTree's three-way `/etc` merge.

**Confirmed workdir decision:** each State contains one persistent `.etc-work/`
directory for its active OverlayFS `/etc` workdir. It is Physical Storage
management data, not runtime storage. The State's `.etc-work/` and the selected
Deployment's `etc/` upper must be on the same filesystem. A workdir must not be
used by concurrent overlay mounts. Detailed lifecycle and recovery rules belong
in the canonical Bootup and storage documents.

Exact persistent mount handling for paths such as `/home`, `/root`, and `/opt`
must be specified rather than guessed.

## 5. Deployment lifecycle and protection

Ostrya-admin manages offline and online lifecycle operations, including
creation, preparation, upgrade, activation for a later boot, rollback selection,
retention, pinning, and GC, subject to safety rules.

GC must protect the booted and next-boot Deployments, retained or pinned
rollback Deployments, active transactions and recovery resources, and all
referenced Commits, Composefs images, configuration data, BLS entries, UKIs, and
Addons. Repository-object deletion remains Ostrya's responsibility.

Do not reduce lifecycle or protection to a single ambiguous Deployment status.
Use the canonical terminology and GC specification; do not infer unresolved
Default/Pending semantics.

## 6. Boot artifacts and external contracts

The baseline boot-artifact model separates:

1. independently stored Kernel UKI artifacts;
2. independently stored Initramfs PE Addon artifacts;
3. a Deployment BLS Type #1 entry referencing its selected artifacts.

Multiple Deployments may share Kernel and/or Initramfs artifacts. Artifact
identity, external compatibility evidence, signature trust/key lifecycle, BLS
profile, and artifact GC belong in the relevant component and specification
documents. UAPI requirements, Boot Manager implementation behavior, and stricter
Ostrya project policy must remain distinct.

## 7. Architectural principles

- Composefs-native final root; no OSTree checkout model.
- Ostrya owns repository internals; Admin uses its public APIs.
- Keep repository, administration, bootup, and Boot Manager boundaries explicit.
- Separate Deployment preparation from next-boot activation.
- Switching Deployments requires reboot.
- Support offline and online administration under one coherent safety model.
- Protect live and retained resources through explicit references and
  transactions.
- Target ext4 and Btrfs without mandatory Btrfs-only features.
- Record unknowns instead of inventing implementation details.

## 8. Primary reference starting points

- Ostrya repository: https://github.com/growler/ostrya
- Ostrya 0.20.0 baseline:
  https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e
- Ostrya documentation: https://growler.github.io/ostrya/
- libostree: https://github.com/ostreedev/ostree and
  https://ostreedev.github.io/ostree/
- UAPI Linux File System Hierarchy:
  https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/
- UAPI Boot Loader Specification:
  https://uapi-group.org/specifications/specs/boot_loader_specification/
- UAPI Unified Kernel Image:
  https://uapi-group.org/specifications/specs/unified_kernel_image/
- Linux OverlayFS: https://docs.kernel.org/filesystems/overlayfs.html

These are starting points, not proof that a specific claim has been verified.
