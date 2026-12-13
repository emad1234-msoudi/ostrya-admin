# Architecture Overview {#architecture-overview}

## Purpose

Ostrya System Management Architecture defines how an operating-system
installation is represented, prepared, selected for boot, entered at runtime,
maintained, and recovered.

The architecture is built around three cooperating responsibilities:

1. **Ostrya** provides repository and content-management capabilities,
   including commits, objects, and Composefs-related image data.
2. **Ostrya-admin** is a Rust library that manages the lifecycle and
   administrative state of one system installation (one Sysroot context per
   library instance).
3. **Ostrya-bootup** performs the boot-time work required to resolve the
   selected deployment, assemble its final root filesystem, and transfer
   control to that root.

The architecture deliberately separates system administration from the
mechanics of assembling and entering the booted root.

## High-level model

An installation has a physical storage area containing management state,
deployment state, and an Ostrya repository. The system's final runtime root is
not a conventional mutable directory tree checked out from the repository:
it is assembled from a Composefs image associated with the selected
deployment's commit.

At a conceptual level, the physical storage contains:

```text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
```

The EFI System Partition (ESP) is a separate UEFI boot filesystem. It is not
the `boot/` directory and must not be conflated with the physical-storage
layout above. The exact ESP mount location, any XBOOTLDR arrangement, and the
mapping between the physical layout and the UEFI-visible boot paths require
their own detailed specification.

The system is UEFI-only in the current project scope. Legacy BIOS and CSM
boot are not supported targets.

## Deployment model

A State is an independent operating-system installation context. Each State
owns its persistent `var/` data, shared by deployments belonging to that
State and not shared with other States.

A Deployment is an independently identified installation record that refers
to an Ostrya commit. Multiple deployments may refer to the same commit while
retaining distinct deployment identities and per-deployment state such as
their `/etc` upper layer.

The selected deployment is entered only during a subsequent boot. Creating a
deployment and selecting it for the next boot are separate management
operations. A deployment can therefore be prepared without immediately
changing the deployment selected for the next boot.

## Runtime root

During boot, Ostrya-bootup resolves the selected deployment and its commit,
locates the associated Composefs image through Ostrya, prepares the
deployment-specific configuration view and State-level persistent data, and
performs the root transition.

The intended configuration model gives each deployment its own `/etc`
upper directory. The lower configuration source is `/usr/etc` in the
Composefs image, and the OverlayFS work directory is created under
`/run/etc-work` during boot. A new deployment initially receives a copy of
the preceding deployment's `/etc` upper state; exact copy semantics and
crash-safety requirements are specified separately.

## Lifecycle

Ostrya-admin must support both offline administration and administration of
the currently running installation. Its public interface is a library API,
not a command-line interface. A CLI may be built separately by a consumer of
the library, but it is not the library's identity or architectural boundary.

Administrative operations include initialization, State and Deployment
management, upgrades using Ostrya's repository APIs, activation for a future
boot, runtime inspection, locking, boot-entry and artifact management, and
garbage collection.

Switching to another deployment requires a reboot and selection of the
intended boot entry. Ostrya-bootup does not implement upgrade or rollback
policy; it boots the deployment selected for that boot.

## Architectural status

This overview records the agreed high-level model. It does not define every
on-disk path, metadata field, transaction protocol, boot-entry selection
mechanism, or public Rust API. Those details must be specified and validated
before implementation is treated as conforming to this architecture.
