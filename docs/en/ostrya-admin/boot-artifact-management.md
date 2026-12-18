# Boot Artifact Management {#boot-artifact-management}

## Purpose

Ostrya-admin manages the lifecycle, validation, publication, references, and
collection of the boot artifacts required by Deployments. The baseline
architecture separates Kernel Artifacts, Initramfs Artifacts, and Deployment BLS
entries.

## Artifact layers and placement

The three layers are:

1. **Kernel Artifact:** a UKI containing the kernel payload.
2. **Initramfs Artifact:** a PE Addon containing the initramfs payload.
3. **Deployment Boot Association:** a BLS Type #1 entry associating one
   Deployment with its selected Kernel Artifact and Initramfs Addon.

Published artifacts are stored on XBOOTLDR under the owning Sysroot UUID
namespace:

~~~text
$BOOT/ostrya/<sysroot-uuid>/artifacts/
├── kernels/
└── initrds/
~~~

The per-Sysroot `deployment.toml` inventory maps Deployments to exact artifact
identities and BLS entries. The primary Ostrya repository remains on Physical
Storage; artifact files are not repository objects.

## Project artifact profile

The Ostrya profile is intentionally narrower than UAPI.5:

- Kernel Artifact contains exactly `.linux`;
- Kernel Artifact omits `.osrel`, `.uname`, `.initrd`, and `.cmdline`;
- Initramfs Artifact contains exactly `.initrd`;
- Addon omits `.linux`, `.uname`, `.cmdline`, and other optional sections;
- BLS carries target `architecture` and per-Deployment kernel parameters through
  `options`;
- Admin signs both finalized PE artifacts before publication.

These are Ostrya project choices, not universal UKI/PE Addon requirements.

## Artifact identity and reuse

Artifact identity must distinguish payload bytes from complete signed PE bytes.
The record must account for payload digest, final-file digest, architecture,
kernel/initramfs compatibility evidence, section profile, and signing identity
or policy. A matching kernel release string or payload digest alone does not
prove two signed PE files are interchangeable.

Within one Sysroot, multiple Deployments may share a Kernel Artifact or Addon when
artifact byte identity and compatibility checks match. Initial policy does not
share artifacts across Sysroot UUID namespaces. Cross-Sysroot deduplication
would require a global reference protocol and is outside this baseline.

Exact canonical artifact IDs, filename grammar, digest algorithms, and
sidecar/manifest representation remain to be specified.

## Build, cache, validation, and publication

When XBOOTLDR is detached, Admin may build or reuse kernel/initramfs inputs and
generate/sign/cache artifacts under Physical Storage `ostrya/boot-staging/`.
This is a staging/cache area, not a boot filesystem. When XBOOTLDR is attached,
Admin validates its identity, copies staged files to temporary files on
XBOOTLDR, verifies the copied bytes, publishes final artifact names, updates the
per-Sysroot inventory, and publishes BLS last.

Before publication, validation covers PE/COFF structure, UEFI application
subsystem, exact section profile, target architecture, compatibility evidence,
payload and final-file digests, signature verification, and readability by the
supported boot chain.

Admin owns artifact lifecycle and publication, not necessarily the low-level
kernel or initramfs build tool invocation. The build-tool interface remains TBD.

A cross-filesystem rename is not assumed atomic. Target-filesystem temporary
files, synchronization, read-back verification, and final publication must be
used according to the tested XBOOTLDR durability profile.

## Sharing and garbage collection

A Deployment references one Kernel Artifact and one Initramfs Addon; either artifact
may be referenced by multiple Deployments in the same Sysroot. Removing one
Deployment releases only its own references. Artifacts remain protected while
referenced by any inventory record, transaction/recovery record, runtime
protection, or required BootStore.

GC uses the per-Sysroot `deployment.toml` inventory as its primary reference
source. BLS files are validated against that inventory but are not scanned to
discover live Deployment references. Unknown BLS entries and foreign namespaces
are preserved.

## Secure Boot

Admin signs and verifies both finalized PE artifacts under the configured policy
before they can be published. PE signatures do not authenticate the mutable BLS
entry or its `options`. Trust roots, key custody, rotation, revocation, SBAT,
PCR policy, reproducible builds, and development signing remain separate
security decisions.

## References

- [UAPI.5 Unified Kernel
  Images](https://uapi-group.org/specifications/specs/unified_kernel_image/)
- [UAPI.1 Boot Loader
  Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
- [Boot Storage Layout](../specifications/storage-layout.md)
- [Boot Artifact Format](../specifications/boot-artifact-format.md)
