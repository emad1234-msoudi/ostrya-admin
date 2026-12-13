# Boot Flow and Root Assembly {#boot-flow}

## Purpose

Ostrya-bootup performs the project-controlled boot-time procedure for the
Deployment selected by the external UEFI boot chain. It does not decide
whether that Deployment is an upgrade, rollback, or initial installation.

## Preconditions

Before Ostrya-bootup begins root assembly:

- UEFI firmware and an external bootloader have loaded the selected kernel
  and Initramfs PE Addon.
- The kernel has entered the initramfs environment.
- The kernel command line contains the selected Deployment ID.
- Required storage and filesystem drivers are available.

The current command-line example is
`rd.ostrya.deployment=<id>`; the final key remains unresolved.

## High-level sequence

```mermaid
flowchart TD
    A["UEFI firmware"] --> B["External bootloader"]
    B --> C["UAPI Type #1 entry"]
    C --> D["Kernel UKI + PE Addon"]
    D --> E["Initramfs"]
    E --> F["Read Deployment ID"]
    F --> G["Discover and mount Physical Storage"]
    G --> H["Open Sysroot and Ostrya repository"]
    H --> I["Validate deploy.toml and State"]
    I --> J["Resolve Commit and Composefs image"]
    J --> K["Mount Composefs root"]
    K --> L["Attach State var"]
    L --> M["Assemble OverlayFS /etc"]
    M --> N["Prepare root mount tree"]
    N --> O["switch_root"]
    O --> P["Runtime system"]
```

The exact ordering may be refined to meet kernel and initramfs constraints,
but the ownership and validation requirements remain.

## Resolve the Deployment

Ostrya-bootup reads the Deployment ID from the agreed command-line
parameter. It must not infer the target from directory order, newest Commit,
or an unrelated administrative default.

It validates that the Deployment exists, its `deploy.toml` schema is
supported, its State exists, its Commit reference is valid, and the required
Composefs image can be resolved and verified.

Booted status must not be trusted from a persisted mutable flag.

## Discover Physical Storage

The initramfs discovers and mounts the installation's Physical Storage using
a mechanism defined by the storage contract. Discovery must be robust against
device renaming and must verify that the mounted filesystem belongs to the
expected installation.

The exact UUID, label, partition identifier, or other discovery mechanism
remains unresolved. Mount permissions must support the operations required
for boot; the final runtime write policy is a separate decision.

## Resolve and mount Composefs

Ostrya-bootup uses supported Ostrya APIs to resolve the Deployment's Commit
and the Composefs image associated with it. It must follow the actual
representation of the pinned Ostrya version and must not assume a fixed
`root.cfs` path or that the image is always a regular file in the Commit
tree.

The image reference and required integrity/verification properties must be
validated before mounting. Exact API calls, object lifetimes, file-descriptor
handling, mount options, and integrity policy require implementation-level
specification.

## Attach State /var

The State's persistent `var/` is attached to the final root's `/var`.
Deployments in one State share it; Deployments in different States do not.
Ownership, mount flags, and mapping of paths such as `/home` and
`/root` require the filesystem hierarchy and OS integration policy.

## Assemble /etc

The selected Deployment's `etc/` upper is combined with `/usr/etc` from its
Composefs image to construct the `/etc` OverlayFS view. The owning State's
persistent `.etc-work/` directory is the workdir for that State's active
`/etc` overlay. It is Physical Storage management data, not runtime storage.

Ostrya-admin prepares the Deployment-specific upper when creating the
Deployment; Ostrya-bootup mounts the prepared view and does not copy or merge
configuration during boot. The complete placement, filesystem, concurrency,
lifecycle, and recovery requirements are defined in
[etc and var Preparation](../ostrya-bootup/etc-and-var.md), the canonical
reference for this behavior.

## Root transition

Before root transition, all required mounts must be present at their final
paths and the target root must be self-consistent. Ostrya-bootup performs
the initramfs-supported `switch_root` operation.

Mount namespaces may be used where needed, but do not replace the root
transition. The transition must preserve the intended Physical Storage
access at `/sysroot`.

## Success and failure

The Ostrya-bootup operation is successful only when its complete required
boot procedure and root assembly have succeeded, including root transition.
Later service and application health is outside this definition.

A success marker must not be written before that boundary. Its durable
location and protocol must allow Ostrya-admin to identify the booted
Deployment and protect its resources.

Failure classes include missing or malformed metadata, unknown Deployment
ID, invalid State, missing Commit/image, verification failure, mount failure,
OverlayFS assembly failure, and root-transition failure. The boot path must
not silently select a different Deployment unless a separately specified
fallback contract authorizes it.

## OSTree prepare-root reference

OSTree's prepare-root is a reference for early-boot deployment resolution,
mount preparation, and root transition. Ostrya adopts the general pattern
but uses a Composefs image as the runtime root and has its own Physical
Storage visibility requirements. See
[ostree-prepare-root](https://ostreedev.github.io/ostree/man/ostree-prepare-root.html)
and [OSTree deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).

## Open items

- Command-line key and parsing rules.
- Physical Storage discovery and identity validation.
- Initramfs integration and service ordering.
- Ostrya API mapping and Composefs mount requirements.
- Exact runtime `/sysroot` mount topology.
- OverlayFS requirements and workdir lifecycle.
- Durable success marker, failure reporting, and recovery behavior.
