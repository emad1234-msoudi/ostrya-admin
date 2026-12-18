# Ostrya-admin and Ostrya-bootup Contract {#admin-bootup-contract-specification}

## Status and scope

**Status: Draft specification.** This document defines the cross-component
contract between Ostrya-admin, Ostrya-bootup, Ostrya, and the external UEFI Boot
Manager. It specifies responsibilities and observable data flow, not final Rust
trait or function signatures.

## Ownership boundaries

### Ostrya

Ostrya owns repository operations, Commit/object identity, repository formats,
Composefs image commit relationships, and repository-level verification.
Ostrya-admin and Ostrya-bootup must use supported Ostrya interfaces rather than
independently parsing repository internals.

At the owner's reference revision `43fe5f7960e47e66d665738fbd5e8c69dc701d0e`
(Ostrya 0.20.0), the source documents `Repo::open_composefs_image` as resolving
and opening the image commit named by a Commit. The implementation defines
`COMPOSEFS_RELATION` as `composefs` and represents the image commit's root image
file as `/root.cfs`. The method returns an opened file, image size, source kind,
and image Commit checksum. The exact public API compatibility must be rechecked
against the Ostrya version actually linked by an implementation.

References: [Ostrya image_commit.rs at the pinned
revision](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/image_commit.rs),
[Ostrya composefs.rs at the pinned
revision](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/composefs.rs).

### Ostrya-admin

Ostrya-admin owns one Sysroot per library instance and administrative lifecycle
operations: State/Deployment creation and removal, metadata publication, upgrade
orchestration, staging, activation, rollback selection, boot-entry and artifact
management (including validation and publication of conventional Kernel and Initramfs artifacts), runtime detection, locking, transactions, and GC coordination.

It prepares persistent inputs required by bootup. Creating or preparing a
Deployment does not itself change next-boot selection.

Ostrya-admin does not install, build, configure internally, update, or modify
the external Boot Manager itself.

### Ostrya-bootup

Ostrya-bootup owns early boot resolution and root assembly. It reads the
selected Deployment identity, validates metadata, resolves the Commit and
Composefs image through Ostrya, attaches the owning State's `var/`, mounts the
Deployment's `etc/` upper using the State's `.etc-work/`, prepares runtime
mounts, preserves Physical Storage through the specified `/sysroot` arrangement,
and completes the root transition.

Bootup does not create Deployments, fetch remote updates, select Default/Pending
policy, perform rollback, modify BLS entries, or run GC.

### External UEFI Boot Manager

The external Boot Manager selects a BLS Type #1 entry and loads the conventional Kernel and Initramfs artifacts through the `linux` and `initrd` fields according to its verified implementation and applicable UAPI contracts. It
supplies the effective kernel command line used by bootup.

Its installation, internal configuration, firmware NVRAM management, and updates
are outside Ostrya-admin and Ostrya-bootup.

## Administrative-to-bootup handoff

The handoff consists of:

1. a selected Deployment ID carried by the boot chain;
2. a validated `deploy.toml` file;
3. the owning State identity and State data locations;
4. the referenced Ostrya Commit;
5. the local repository and the Commit's associated Composefs image;
6. the Deployment's etc upper and the State's `.etc-work/`;
7. a valid BLS entry and its Kernel/Initramfs references;
8. a supported Physical Storage locator and mount arrangement.

The illustrative BLS entry carries the target EFI architecture and command line:

~~~ini
architecture <efi-architecture>
options rd.ostrya.deployment=<deployment-id>
~~~

The final parameter grammar, source of the parameter, escaping, duplicate
behavior, and storage locator are TBD. The effective command line must contain
exactly one unambiguous Deployment selector.

## Preparation and publication contract

Before marking a Deployment Prepared, Ostrya-admin must ensure that all
resources required by the selected preparation profile exist and validate. This
includes metadata, Commit/image availability, Deployment etc upper, selected
boot artifacts, and a BLS entry if the approved Prepared definition requires it.

Preparation and activation are separate operations. A prepared Deployment must
not become the next-boot target unless an explicit activation operation requests
it.

The exact point at which a BLS entry is created, whether entry creation is part
of Prepared, and whether a prepared-but-unselected Deployment gets a boot entry
are open policy decisions.

## Boot-time read contract

Bootup must:

- resolve exactly the selected Deployment ID;
- validate the Deployment and State relationship;
- read, not rewrite, `deploy.toml`;
- resolve the Commit and image through Ostrya APIs;
- operate from locally available content during baseline boot;
- reject missing or invalid required data;
- never select a different Deployment or Commit as implicit fallback;
- avoid changing persistent administrative selection or BLS state.

Bootup may create runtime mount state and diagnostics required by the boot
process. Persistent boot-success evidence, if required, must have a separately
defined writer, format, and consumer.

## Success and runtime detection

Bootup success occurs after root assembly and successful transition to the
selected Composefs root. It does not require all userspace services to become
healthy.

The State's `deployments.toml` records the durable outcome of each Deployment:
ready but not yet successfully booted, successfully booted/used, or incomplete
after a failed or incomplete boot attempt. Current Booted identity is a runtime
fact published under `/run/ostrya/` after successful root transition; it must
not be represented by a persistent `booted=true` field. The exact registry
schema and boot-outcome writer/handoff are tracked separately.

Durable outcome, current Booted identity, and next-boot selection are distinct facts. Bootup consumes the selected
ID; Ostrya-admin owns persistent selection and lifecycle policy.

## Failure contract

Failure to resolve the selected Deployment, metadata, State, Commit, image,
backing content, required mounts, etc overlay, or final init must fail the boot
attempt. Bootup reports the phase and cause and does not silently fall back.

Retry, alternate entry selection, boot counting, and automatic rollback belong
to the external Boot Manager integration or a separately approved policy. They
are not implicit bootup behavior.

## Open items

- Kernel command-line grammar and storage locator.
- Exact metadata schema and Commit/image API version floor.
- Prepared-state definition and BLS entry creation point.
- Kernel/Initramfs command-line composition and Boot Manager behavior.
- Runtime Booted identity evidence and durable success marker.
- Final mount namespace and `/sysroot` handoff.
- Rust public API and error mapping.
