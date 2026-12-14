# Boot Flow and Root Assembly {#boot-flow}

## Purpose

This document presents the system-wide boot path and the responsibility handoff
between the external UEFI Boot Manager and Ostrya-bootup. It is an architectural
overview, not the detailed Bootup procedure or a mount-table specification.

## Boot chain

The external UEFI Boot Manager selects a BLS Type #1 entry, reads its
`architecture` and `options` fields, loads the referenced Kernel UKI, and makes
the referenced PE Addon available through the companion-resource mechanism
supported by that Boot Manager and EFI stub. The UKI supplies the kernel from
`.linux`; the Addon supplies the initramfs from `.initrd`. The kernel enters
the initramfs environment, where Ostrya-bootup resolves the selected Deployment
and assembles its runtime root.

The Kernel UKI is a UEFI executable and may technically be invoked directly.
However, without the companion Initramfs Addon it does not provide the complete
boot inputs required by the defined Ostrya boot contract. This is a project
contract, not a claim that a UKI without `.initrd` is universally non-executable.

Ostrya-admin manages the project's BLS Type #1 entries and associated boot
artifacts. It does not install, build, patch, configure, or modify the external
Boot Manager or its private configuration.

## System sequence

Figure: System boot and root assembly {#system-boot-sequence}

~~~mermaid
flowchart TD
    A["UEFI firmware"] --> B["External UEFI Boot Manager"]
    B --> C["BLS Type #1 entry"]
    C --> D["Kernel UKI (.linux) + PE Addon (.initrd)"]
    D --> E["Kernel and initramfs"]
    E --> F["Ostrya-bootup"]
    F --> G["Resolve selected Deployment and State"]
    G --> H["Resolve Commit and Composefs image through Ostrya"]
    H --> I["Assemble Composefs root and persistent data"]
    I --> J["Prepare runtime mounts and /sysroot"]
    J --> K["Root transition"]
    K --> L["Running system"]
~~~

The diagram shows the architectural handoff. The detailed phase ordering,
validation, dependencies, and failure behavior are defined by [Ostrya-bootup
Boot Flow](../ostrya-bootup/boot-flow.md).

## Root assembly responsibilities

Ostrya-bootup consumes the Deployment identity supplied by the boot chain. It
validates the Deployment and its owning State, resolves the referenced Commit
and Composefs image through Ostrya, and assembles the final root.

The assembled system includes the Composefs root, the owning State's persistent
data, the Deployment-specific /etc view, required runtime and kernel API
filesystems, and the intended runtime visibility of Physical Storage through
/sysroot.

The persistent-data ownership model is defined in [State and Deployment
Model](state-and-deployment-model.md). The precise /etc and /var preparation
rules, including the State-level .etc-work/ workdir, are defined in [etc and var
Preparation](../ostrya-bootup/etc-and-var.md). This document does not repeat
their storage or OverlayFS requirements.

## Success boundary

Bootup succeeds only after the required Deployment and content have been
validated, the Composefs root and required data have been assembled, runtime
mounts are ready, Physical Storage is preserved as specified, and the root
transition completes.

Successful root transition does not certify the health of every later userspace
service or application. The durable evidence and runtime identity contract are
defined separately by the Admin/Bootup specifications.

## Failure behavior

If the selected Deployment cannot be resolved or root assembly cannot be
completed, Ostrya-bootup reports a classified failure and does not silently
select another Deployment or Commit. Retry, menu selection, and any automatic
fallback policy belong to the external Boot Manager integration or a separately
approved project policy.

## Detailed documents

- [Ostrya-bootup Boot Flow](../ostrya-bootup/boot-flow.md) — ordered phases,
  inputs, dependencies, success boundary, and failure handling.
- [Deployment and State Resolution](../ostrya-bootup/deployment-resolution.md) —
  selected identity and metadata validation.
- [Commit and Image Resolution](../ostrya-bootup/commit-and-image-resolution.md)
  — repository resolution through Ostrya.
- [Composefs Root Assembly](../ostrya-bootup/composefs-root-assembly.md) — image
  mounting and runtime root construction.
- [etc and var Preparation](../ostrya-bootup/etc-and-var.md) — persistent data
  and Deployment-specific configuration.
- [Final Root Transition](../ostrya-bootup/switch-root.md) — handoff to the
  final root and init process.

## Open questions

The final Deployment selector grammar, Physical Storage locator, mount topology,
runtime /sysroot policy, and durable boot-success evidence remain open in their
owning specifications and validation records.
