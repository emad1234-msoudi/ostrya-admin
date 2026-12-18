# Boot Artifact Management {#boot-artifact-management}

## Purpose

Ostrya-admin manages the lifecycle, validation, publication, references, and
collection of the boot artifacts required by Deployments. The current baseline
separates conventional Kernel files, conventional initramfs files, and
Deployment BLS entries.

## Artifact layers and placement

The three layers are:

1. **Kernel Artifact:** a conventional Linux kernel image referenced through BLS
   `linux`.
2. **Initramfs Artifact:** a conventional initramfs image referenced through BLS
   `initrd`.
3. **Deployment Boot Association:** a BLS Type #1 entry associating one
   Deployment with its selected Kernel and Initramfs artifacts.

Published artifacts are stored on XBOOTLDR under the owning Sysroot UUID
namespace:

~~~text
$BOOT/ostrya/<sysroot-uuid>/artifacts/
├── kernels/
└── initrds/
~~~

The per-Sysroot `deployment.toml` inventory maps Deployments to exact artifact
identities and BLS entries. The primary Ostrya repository remains on Physical
Storage; boot artifact files are not repository objects.

## Current artifact profile

The current baseline uses conventional kernel and initramfs files; it does not
require UKI packaging or PE Addons.

Admin validates regular-file type, safe path resolution, supported format,
target architecture, kernel/initramfs compatibility evidence, content digests,
and readability through the selected boot path. Exact validation mechanisms and
supported formats remain TBD.

## Artifact identity and reuse

Artifact identity must identify the exact published bytes and relevant
compatibility metadata. The record should account for payload/final-file digest
as applicable, architecture, kernel release/build identity, initramfs
compatibility evidence, and integrity-policy metadata where defined. A matching
kernel release string or filename alone does not prove that two artifacts are
interchangeable.

Within one Sysroot, multiple Deployments may share a Kernel Artifact or
Initramfs Artifact independently when byte identity and compatibility checks
match. Initial policy does not share artifacts across Sysroot UUID namespaces.
Cross-Sysroot deduplication would require a global reference protocol and is
outside this baseline.

Exact canonical artifact IDs, filename grammar, digest algorithms, and
sidecar/manifest representation remain to be specified.

## Build, cache, validation, and publication

When XBOOTLDR is detached, Admin may build or reuse kernel/initramfs inputs and
cache conventional files under Physical Storage `ostrya/boot-staging/`. This is
a staging/cache area, not a boot filesystem. When XBOOTLDR is attached, Admin
validates its identity, copies staged files to temporary files on XBOOTLDR,
verifies the copied bytes, publishes final artifact names, updates the
per-Sysroot inventory, and publishes BLS last.

Before publication, validation covers regular-file type, safe paths, supported
kernel/initramfs formats, target architecture, compatibility evidence, content
digests, and readability by the supported boot chain. These checks do not, by
themselves, establish cryptographic authenticity.

Admin owns artifact lifecycle and publication, not necessarily the low-level
kernel or initramfs build-tool invocation. The build-tool interface remains TBD.

A cross-filesystem rename is not assumed atomic. Target-filesystem temporary
files, synchronization, read-back verification, and final publication must be
used according to the tested XBOOTLDR durability profile.

## Sharing and garbage collection

A Deployment references one Kernel Artifact and one logical Initramfs Artifact;
either may be referenced by multiple Deployments in the same Sysroot. Removing
one Deployment releases only its own references. Artifacts remain protected
while referenced by any inventory record, transaction/recovery record, runtime
protection, or required BootStore.

GC uses the per-Sysroot `deployment.toml` inventory as its primary reference
source. BLS files are validated against that inventory but are not scanned to
discover live Deployment references. Unknown BLS entries and foreign namespaces
are preserved.

## Integrity and Secure Boot boundary

The raw-artifact baseline does not inherit the unified PE-signature coverage of
a UKI plus PE Addon. In particular, authentication of a kernel does not
automatically authenticate a separately supplied initramfs. A digest stored in
mutable inventory is not an authenticity mechanism unless the inventory and
expected digest are anchored in a trusted source.

The project must separately decide and verify how both artifacts are
authenticated before execution, how the expected integrity metadata is
protected, and how the BLS entry and command line are bound to the selected
Deployment. Until then, the ADS must not claim equivalent Secure Boot protection
to the deferred UKI design.

The deferred UKI and PE Addon architecture, including its previous signing model
and trade-offs, is documented in [the
proposal](../proposals/uki-addon-boot-architecture.md).

## References

- [UAPI.1 Boot Loader
  Specification](../references/uapi-boot-loader-specification.md)
- [Boot Storage Layout](../specifications/storage-layout.md)
- [Boot Artifact Format](../specifications/boot-artifact-format.md)
- [Deferred UKI and PE Addon Boot
  Architecture](../proposals/uki-addon-boot-architecture.md)
