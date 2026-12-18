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
| External UEFI Boot Manager | Select and start a kernel with its initramfs and pass the selected Deployment identity to the kernel.       |

Ostrya-bootup consumes a prepared local installation. It does not create
Deployments, fetch upgrades, select a persistent default, or perform GC.
Repository internals remain owned by Ostrya.

## External Boot Manager candidates

The architecture does not currently select a mandatory Boot Manager. Visor is a
possible future candidate, not a required dependency or a proven-compatible
target. Compatibility requires a pinned source revision and reproducible UEFI
tests for BLS parsing, conventional kernel and initrd loading, effective command
line, XBOOTLDR path resolution, and next-boot selection.

Installing, building, patching, internally configuring, updating, or modifying
the Boot Manager itself is outside Ostrya-admin and Ostrya-bootup. UKI and PE
Addon interoperability belongs to the deferred proposal, not the current
baseline.

References: [Visor reference](../references/visor.md), [UAPI Boot Loader
Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/),
[Deferred UKI architecture](../proposals/uki-addon-boot-architecture.md).

## Inputs and outputs

Inputs include the kernel command line, selected Deployment ID, a deterministic
Physical Storage locator, State and Deployment metadata, the local Ostrya
repository, the referenced Commit and Composefs image, backing content, State
`var/` and `etc/` data, the State `.etc-work/` directory and `deployments.toml`
registry, and required kernel/filesystem facilities.

Outputs include the mounted Composefs root, attached State data, merged
State-scoped `/etc`, required runtime/API mounts, runtime Physical Storage
visibility through `/sysroot`, and a completed root transition.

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
8. attaching the State's `var/` and constructing `/etc` from the selected image
   lower and State upper;
9. preparing runtime and kernel API filesystems;
10. preserving Physical Storage through the runtime /sysroot arrangement;
11. performing the root transition; and
12. reporting boot results and classified failures.

## Non-responsibilities

Ostrya-bootup does not install or modify the Boot Manager, manage UEFI NVRAM
BootOrder, create/delete/upgrade/activate/rollback Deployments, download remote
Commits during normal boot, choose Default Deployment or Pending Deployment
policy, or apply rollback policy, copy or fork State `etc/` data during
Deployment changes, perform GC, or redefine Ostrya's repository format.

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

Each State owns one persistent `var/` and one persistent `etc/` upper shared by
its Deployments. The selected image's `/usr/etc` is the lower layer; the State's
`etc/` is the upper and `.etc-work/` is the workdir. Deployment creation does
not copy or fork configuration. A Deployment switch changes Root/Commit and the
image lower while preserving State `etc/` and `var/`.

Each State contains one `.etc-work/` directory reserved for its active `/etc`
OverlayFS mount. It is State-scoped management data on Physical Storage. It must
reside on the same filesystem as the State's `etc/` upper and must not be shared
by concurrent OverlayFS mounts. The full constraints and lifecycle are defined
in [etc and var Preparation](etc-and-var.md).

## Invariants

- The final root is Composefs-based, not an OSTree mutable checkout.
- Ostrya APIs own repository operations.
- Baseline boot resolution is local-only.
- The selected Deployment ID is authoritative for this boot attempt.
- var is shared within one State, never across States or per Deployment.
- the `etc/` upper is State-scoped and shared across its Deployments.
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
/sysroot topology, durable Deployment boot-outcome registry, and exact
conventional kernel/initramfs Boot Manager compatibility remain for
specifications and validation.
