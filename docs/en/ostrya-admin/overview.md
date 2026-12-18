# Ostrya-admin Architecture {#ostrya-admin-architecture}

## Purpose and scope

Ostrya-admin is the system-management library for an Ostrya-based
operating-system installation. It provides the administrative model above the
Ostrya repository library and below user-facing tools such as an installer,
command-line frontend, graphical utility, or system integration service.

Ostrya-admin is a **Rust library**. It is not itself a CLI, and this
architecture does not require it to run as a permanently active daemon. A
frontend may expose operations to an administrator, but the lifecycle rules and
safety guarantees belong to the library.

One OstryaAdmin instance manages one Sysroot context. It does not represent a
global manager for multiple unrelated Sysroots. A caller that needs to manage
multiple installations creates and operates separate instances, subject to
process-wide and cross-process coordination where storage overlaps.

This package specifies the component architecture and behavioral
responsibilities of Ostrya-admin. It does not yet define the complete persistent
storage ABI, the final `deploy.toml` schema, the exact public Rust signatures,
or every low-level transaction algorithm. Those belong to Package 4
specifications and later implementation design.

## Architectural position

Ostrya-admin coordinates three domains:

- **Ostrya repository operations** — resolving commits, obtaining content from
  remotes, verifying repository data, and resolving Composefs image objects
  through Ostrya's supported APIs.
- **Installation administration** — Sysroot, State, Deployment, runtime
  identity, activation, retention, boot-entry and boot-artifact references,
  locking, recovery, and system-level garbage collection.
- **Boot integration** — creation and removal of the project's BLS Type #1
  entries and management of the project's Kernel and Initramfs artifacts. The
  external bootloader itself remains outside project ownership.

Ostrya-bootup is a separate component. It owns the complete project-controlled
boot-time process and Composefs root assembly from initramfs through
`switch_root`. Ostrya-admin prepares and protects the data that Bootup consumes;
it does not perform the Bootup root-assembly procedure.

## Core responsibilities

Ostrya-admin is responsible for:

1. Initializing, opening, inspecting, validating, and managing a Sysroot.
2. Supporting both offline management of an unbooted installation and online
   management of the currently booted installation.
3. Managing States and their State-scoped persistent data.
4. Creating, preparing, inspecting, retaining, and deleting Deployments.
5. Orchestrating upgrades through Ostrya repository APIs.
6. Keeping Deployment preparation separate from next-boot activation.
7. Selecting an existing retained Deployment for rollback on a subsequent
   reboot.
8. Detecting and protecting the Deployment backing the currently running system.
9. Coordinating runtime-sensitive administrative operations.
10. Managing BLS entries and deployment-associated conventional Kernel and
    Initramfs artifacts.
11. Providing Sysroot-scoped locking, transaction coordination, and interruption
    recovery.
12. Performing reference-aware Deployment and boot-artifact garbage collection.

## Non-responsibilities

Ostrya-admin does not:

- reimplement Ostrya's repository format, object storage, commit parsing, remote
  transfer, or repository verification;
- perform initramfs boot-time Deployment resolution or Composefs root assembly;
- mount the final Composefs root or perform `switch_root`;
- install, build, replace, patch, update, or internally configure an external
  UEFI bootloader;
- own bootloader-private configuration or vendor-specific configuration
  regeneration;
- replace the operating system's package manager or define how the OS image is
  built.

## Management contexts

The same library architecture must support two operating contexts:

- **Offline context:** the target installation is not the currently running
  system. The caller supplies or discovers the target Physical Storage and opens
  it as a Sysroot.
- **Online context:** the target Sysroot is the installation backing the
  currently running system. Operations must identify the booted Deployment and
  protect resources that the live system depends on.

These are contexts of one management model, not two unrelated implementations.
An operation may have different safety preconditions online, but its persistent
model and invariants must remain coherent.

## Lifecycle model

The normal lifecycle separates preparation from activation:

```text
Resolve or obtain Commit through Ostrya
                 |
                 v
       Prepare a new Deployment
                 |
                 v
       Validate and publish it
                 |
                 +----> Keep prepared but inactive
                 |
                 v
      Explicit next-boot activation
                 |
                 v
         Reboot and boot selection
                 |
                 v
       Ostrya-bootup assembles root
```

A prepared Deployment does not replace the running root. Switching to another
Deployment requires a reboot and selection by the boot chain. Rollback is the
same mechanism applied to an older retained Deployment; Bootup does not need a
special rollback path.

## Architectural invariants

- One library instance manages one Sysroot.
- A State owns one independent `var/` and one persistent `etc/` upper, both
  shared by its Deployments and not by other States.
- A Deployment has its own stable identity and may reference a Commit also
  referenced by other Deployments.
- The State owns the shared `etc/` upper; Deployments do not own separate
  uppers.
- Creating a Deployment does not implicitly activate it for the next boot.
- The booted Deployment and all resources it requires are protected from
  accidental deletion.
- The next-boot selection, retained Deployments, explicit pins, recovery
  resources, and in-progress operations participate in GC protection.
- Repository object lifetime remains coordinated with Ostrya's own repository
  semantics.
- BLS and boot-artifact management never imply ownership of the external
  bootloader.
- Online and offline management obey the same persistent invariants.
- A failure must not leave a partially published Deployment eligible for boot.

## Relationship to libostree

libostree is the principal behavioral reference for mature Sysroot and
deployment administration. Ostrya-admin should investigate its Sysroot
lifecycle, locking, deployment ordering, upgrade workflow, booted Deployment
detection, pinning, cleanup, and recovery behavior.

The mapping is selective. Ostrya uses a Composefs image as the runtime root,
independent Deployment IDs, multiple Deployments per Commit, one State-scoped
`etc/` upper shared across Deployments and preserved across Deployment changes,
separate Kernel
and Initramfs artifacts, and an independent Ostrya-bootup component. OSTree
checkout and hardlink assumptions must not be imported into this architecture.

See [the libostree reference](../references/libostree.md) and the
feature-specific comparisons in this package.

## Document map

- [Sysroot management](sysroot-management.md)
- [State management](state-management.md)
- [Deployment management](deployment-management.md)
- [Upgrade management](upgrade-management.md)
- [Activation and rollback](activation-and-rollback.md)
- [Runtime management](runtime-management.md)
- [Locking and transactions](locking-and-transactions.md)
- [Boot-entry management](boot-entry-management.md)
- [Boot-artifact management](boot-artifact-management.md)
- [Garbage collection](garbage-collection.md)
- [Recovery](recovery.md)
- [Public API architecture](public-api.md)

## Open architecture work

The package deliberately leaves exact public API names and signatures, the final
Sysroot discovery mechanism, metadata schemas, lock-file format, transaction
journal format, bootloader-independent next-boot selection contract, artifact
identity schema, and detailed GC graph encoding to later specifications. Their
existence and required behavior are architectural concerns; their exact
representation is not yet approved.
