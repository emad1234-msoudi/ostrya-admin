# Ostrya-bootup Architecture {#ostrya-bootup-overview}

## Purpose and scope

Ostrya-bootup is the boot-time Rust component responsible for resolving the
Deployment selected by the external UEFI boot chain and assembling its final
Composefs-based root. Its lifecycle begins when the Linux kernel starts the
initramfs initial process and ends after the root transition to the selected
system's init process.

These documents specify intended architecture, not implemented behavior. They
deliberately leave unverified APIs, paths, schemas, mount flags, and error
identifiers to later specifications.

## Component boundaries

| Component                  | Responsibility                                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Ostrya                     | Repository, Commit, object, and Composefs-related repository operations and data access.                    |
| Ostrya-admin               | Sysroot, State, Deployment, upgrade, activation, rollback, boot-entry/artifact, locking, and GC management. |
| Ostrya-bootup              | Resolve the selected Deployment and assemble its root during early boot.                                    |
| External UEFI Boot Manager | Select and start a kernel/UKI and pass the selected Deployment identity to the kernel.                      |

Ostrya-bootup consumes a prepared local installation. It does not create
Deployments, fetch upgrades, select a persistent default, or perform GC.
Repository internals remain owned by Ostrya.

## Proposed external Boot Manager: Visor

**Visor is the project's proposed preferred external UEFI Boot Manager.** The
project owner has tested UKI booting with Visor. Its upstream README describes
EFI-stub kernel and UKI booting, and discovery of BLS/OSTree deployments.

This recommendation does not make Visor a dependency of Ostrya-admin or
Ostrya-bootup. Installing, building, patching, internally configuring, updating,
or modifying the Boot Manager itself is outside both components'
responsibilities.

General UKI support is not proof of compatibility with the exact Ostrya BLS Type
#1 profile, including the UAPI uki and extra fields and the project's PE Addon
handoff. That integration remains unverified and requires a dedicated test.
Other UEFI Boot Managers remain possible if they satisfy the project's boot
contract.

References: [Visor upstream
README](https://github.com/IO-ZetZor/Visor-BootManager/blob/main/README.md),
[UAPI Boot Loader
Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Inputs and outputs

Inputs include the kernel command line, selected Deployment ID, a deterministic
Physical Storage locator, State and Deployment metadata, the local Ostrya
repository, the referenced Commit and Composefs image, backing content, State
var data, Deployment etc upper data, and required kernel/filesystem facilities.

Outputs include the mounted Composefs root, attached State data, merged
Deployment-specific etc, required runtime/API mounts, runtime Physical Storage
visibility through /sysroot, and a completed root transition.

The exact selector grammar, storage locator, metadata schema, and mount graph
are not finalized here.

## Responsibilities

Ostrya-bootup is responsible for:

1. initializing early userspace and parsing boot inputs;
2. discovering and mounting the correct Physical Storage;
3. resolving the selected Deployment and owning State;
4. validating deploy.toml and required references;
5. opening the local repository through Ostrya APIs;
6. resolving the Commit, Composefs image, and required backing content;
7. mounting and validating the Composefs root;
8. attaching the State's var and constructing the Deployment's etc view;
9. preparing runtime and kernel API filesystems;
10. preserving Physical Storage through the runtime /sysroot arrangement;
11. performing the root transition; and
12. reporting boot results and classified failures.

## Non-responsibilities

Ostrya-bootup does not install or modify the Boot Manager, manage UEFI NVRAM
BootOrder, create/delete/upgrade/activate/rollback Deployments, download remote
Commits during normal boot, choose Default Deployment or Pending Deployment
policy, or apply rollback policy, copy etc data between Deployments, perform GC,
or redefine Ostrya's repository format.

## Selection and identity

The external boot chain supplies the Deployment identity for this boot. The
current illustrative parameter is:

~~~text
rd.ostrya.deployment=<deployment-id>
~~~

Its final grammar belongs to the Boot Contract specification. A Deployment ID is
distinct from a Commit checksum; several Deployments may reference the same
Commit. Bootup resolves exactly the selected ID and never silently chooses a
fallback.

## State, etc, and work directory

Each State owns one persistent var area shared by its Deployments. Each
Deployment owns its own etc upper; the lower tree is usr/etc from its Composefs
image. Ostrya-admin copies etc upper data when preparing a new Deployment;
bootup only mounts the prepared data.

Each State contains one persistent `.etc-work/` directory reserved for its
active `/etc` OverlayFS mount. It is State-scoped management data on Physical
Storage. It must reside on the same filesystem as the selected Deployment's
`etc/` upper and must not be shared by concurrent OverlayFS mounts. The full
constraints and lifecycle are defined in [etc and var
Preparation](etc-and-var.md).

## Invariants

- The final root is Composefs-based, not an OSTree mutable checkout.
- Ostrya APIs own repository operations.
- Baseline boot resolution is local-only.
- The selected Deployment ID is authoritative for this boot attempt.
- var is shared within one State, never across States or per Deployment.
- etc upper data is Deployment-specific.
- .etc-work is State-scoped and reserved for the active etc overlay.
- Bootup does not alter Boot Manager configuration or choose another entry.
- Boot success occurs at successful completion of root transition.

## Document map

- [Boot Flow](boot-flow.md)
- [Storage Discovery](storage-discovery.md)
- [Deployment Resolution](deployment-resolution.md)
- [Commit and Image Resolution](commit-and-image-resolution.md)
- [Composefs Root Assembly](composefs-root-assembly.md)
- [etc and var Preparation](etc-and-var.md)
- [Final Root Transition](switch-root.md)
- [Boot Result and Errors](boot-result-and-errors.md)

## Open questions

Final command-line grammar, storage locator and mount graph, deploy.toml schema,
exact Ostrya API surface, image/backing-data contract, integrity profile,
/sysroot topology, durable boot-success evidence, and exact Visor BLS/PE Addon
compatibility remain for specifications and validation.
