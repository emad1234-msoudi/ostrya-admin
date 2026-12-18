# Boot Flow and Root Assembly {#boot-flow}

## Purpose

This document presents the system-wide boot path and responsibility handoff
between the external UEFI Boot Manager and Ostrya-bootup. It is an architectural
overview, not the detailed Bootup procedure or final mount table.

## Boot chain

The external UEFI Boot Manager selects a BLS Type #1 entry from the shared
`$BOOT/loader/entries/` directory, loads the referenced conventional kernel and
initramfs using the entry's `linux` and `initrd` keys, and passes the effective
BLS `options` command line. The kernel enters initramfs, where Ostrya-bootup
resolves the selected Deployment and assembles its runtime root.

Ostrya-admin manages project BLS Type #1 entries and associated Kernel/Initramfs
artifacts. It does not install, configure internally, update, or maintain the
external Boot Manager.

## System sequence

~~~mermaid
flowchart TD
 A["UEFI firmware"] --> B["External UEFI Boot Manager on ESP"]
 B --> C["Shared XBOOTLDR: BLS Type #1 entry"]
 C --> D["Kernel Artifact (linux) + Initramfs Artifact (initrd)"]
 D --> E["Linux kernel and initramfs"]
 E --> F["Ostrya-bootup"]
 F --> G["Discover Physical Storage and XBOOTLDR"]
 G --> H["Mount Physical Storage at /sysroot and XBOOTLDR at /sysroot/boot"]
 H --> I["Resolve Deployment and State"]
 I --> J["Resolve Commit and Composefs image through Ostrya"]
 J --> K["Assemble Composefs root and persistent data"]
 K --> L["Preserve /sysroot and expose XBOOTLDR as /boot"]
 L --> M["Root transition"]
 M --> N["Publish current Booted identity under /run/ostrya/"]
 N --> O["Running system"]
~~~

The detailed phase ordering and failure behavior are defined by [Ostrya-bootup
Boot Flow](../ostrya-bootup/boot-flow.md).

## Storage and mount ownership

Physical Storage is a real on-disk filesystem with `boot/`, `state/`, and
`ostrya/`. The `boot/` directory is the required XBOOTLDR mount point. During
early boot, the Physical Storage filesystem is mounted at `/sysroot` and
XBOOTLDR at `/sysroot/boot`. The final Composefs root must retain Physical
Storage at `/sysroot` and expose the same XBOOTLDR at `/boot`; the ESP is
separate at `/efi`.

The same XBOOTLDR is shared by all operating systems installed on the same disk.
Ostrya isolates each installation with a Sysroot UUID namespace; it does not
create a private boot partition for every installation.

## Boot success boundary

Bootup succeeds only after the selected Deployment and required content are
validated, Composefs and persistent data are assembled, required mounts are
ready, and the root transition completes. Only then may Bootup publish the
current Booted identity under `/run/ostrya/`.

Durable Deployment outcomes belong to the owning State's `deployments.toml`. The
exact reader/validation semantics, writer, and handoff protocol remain open under OQ-035; this overview does
not assign that write to Bootup or define a second XBOOTLDR success record. A
failure to persist a durable outcome must be reported separately and must not
undo an already completed root transition.

Later health of ordinary userspace services is outside this boot-success
boundary.

## Failure behavior

If XBOOTLDR is missing, has the wrong identity, or cannot be mounted at the
required location, Bootup fails explicitly. If the selected Deployment cannot be
resolved or assembled, Bootup does not silently select another Deployment.
Retry, menu selection, and automatic rollback belong to the external Boot
Manager integration or a separately approved policy.
