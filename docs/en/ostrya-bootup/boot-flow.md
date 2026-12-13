# Ostrya-bootup Boot Flow {#ostrya-bootup-boot-flow}

## Purpose and preconditions

This document defines the logical sequence from initramfs entry through root
transition. It excludes firmware BootOrder, Boot Manager menu policy, and
administrative Deployment creation/activation.

The boot chain is expected to provide a supported UEFI path, a compatible
kernel/initramfs, required device and filesystem drivers, Composefs and
OverlayFS support, a Deployment selector, and a deterministic Physical Storage
locator. The illustrative selector is rd.ostrya.deployment=<deployment-id>; its
grammar remains TBD.

## Logical sequence

Figure: Ostrya-bootup sequence {#bootup-sequence}

~~~mermaid
flowchart TD
 A["Kernel starts initramfs"] --> B["Initialize early userspace"]
 B --> C["Parse and validate boot inputs"]
 C --> D["Discover and mount Physical Storage"]
 D --> E["Resolve Deployment and State"]
 E --> F["Validate deploy.toml"]
 F --> G["Open local Ostrya repository"]
 G --> H["Resolve Commit and Composefs image"]
 H --> I["Mount and validate Composefs root"]
 I --> J["Attach State var"]
 J --> K["Mount Deployment etc overlay"]
 K --> L["Prepare runtime/API filesystems"]
 L --> M["Preserve Physical Storage as /sysroot"]
 M --> N["Switch to final root and init"]
~~~

This is a dependency diagram, not a final mount table. Independent operations
may be reordered without changing their required dependencies.

## Phases

1. **Initramfs entry.** The kernel extracts initramfs and executes its initial
   process when present. Bootup initializes only the early runtime needed for
   device discovery, metadata access, diagnostics, and mounts. The final root,
   State var, and Deployment etc must not be assumed mounted.
2. **Input parsing.** Parse the selected Deployment ID and storage locator.
   Reject missing, malformed, duplicated, or contradictory required inputs. Do
   not confuse Deployment ID with Commit checksum.
3. **Storage discovery.** Resolve exactly one Physical Storage installation.
   Ambiguous or missing matches fail; enumeration order is not a selection
   policy. See [Storage Discovery](storage-discovery.md).
4. **Deployment resolution.** Locate and validate deploy.toml, establish State
   ownership, and resolve var, .etc-work, and Deployment etc paths. See
   [Deployment Resolution](deployment-resolution.md).
5. **Repository resolution.** Open the local repository through Ostrya, resolve
   the referenced Commit and Composefs image, and verify required backing
   content. No remote fetch occurs during baseline boot. See [Commit and Image
   Resolution](commit-and-image-resolution.md).
6. **Root assembly.** Mount the Composefs image, attach State var, and assemble
   etc from image usr/etc, Deployment etc upper, and State .etc-work. See
   [Composefs Root Assembly](composefs-root-assembly.md) and [etc and var
   Preparation](etc-and-var.md).
7. **Runtime preparation.** Prepare /run, /dev, /proc, /sys, and other required
   runtime interfaces. Exact propagation and mount namespace rules remain to be
   specified.
8. **Sysroot preservation.** Keep Physical Storage reachable through the
   intended runtime /sysroot arrangement. /sysroot is a runtime mountpoint, not
   an on-disk directory requirement.
9. **Root transition.** Make the assembled Composefs root the process root and
   execute its designated init. See [Final Root Transition](switch-root.md).

## Success condition

Bootup succeeds only after the selected Deployment and content are validated,
Composefs is mounted, State and Deployment data are attached, runtime mounts are
ready, Physical Storage remains accessible as specified, and the root transition
completes.

Later failure of an ordinary userspace service is not by itself a bootup failure
under the current project definition.

## Failure behavior

A fatal failure before transition leaves control in the initramfs error path.
Bootup reports a classified failure and never silently selects another
Deployment or Commit. Retry, menu selection, and automatic rollback belong to
the external Boot Manager or a separately approved policy.

## Open questions

- Kernel command-line grammar and storage locator.
- Initramfs framework and PID 1 arrangement.
- Staging/final mount topology and Physical Storage mount policy.
- Runtime /sysroot visibility and propagation.
- Durable boot-success evidence and its writer/consumer.
