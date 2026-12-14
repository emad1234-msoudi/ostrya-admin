# Boot Artifact Management {#boot-artifact-management}

## Purpose

Ostrya-admin manages the lifecycle and references of the boot artifacts required
by Deployments. The baseline architecture separates Kernel UKIs, Initramfs PE
Addons, and Deployment BLS entries.

The library manages these project-owned files and their metadata. It does not
build, install, or modify the external bootloader.

## Artifact layers

The architecture has three layers:

1. **Kernel Artifact Layer:** independently stored UKI files carrying the kernel
   payload.
2. **Initramfs Artifact Layer:** independently stored PE Addon files carrying
   the initramfs payload.
3. **Deployment Boot Layer:** BLS Type #1 entries associating one Deployment
   with one Kernel artifact and one Initramfs artifact.

Each Deployment selects exactly one Kernel UKI and one Initramfs PE Addon in the
baseline policy. Multiple Deployments may share an artifact when identity,
architecture, compatibility, metadata, and signature requirements all permit
reuse.

## Project profile

The accepted Ostrya artifact profile is deliberately minimal:

- the Kernel UKI contains exactly `.linux`;
- the Kernel UKI omits `.osrel`, `.uname`, `.initrd`, and `.cmdline`;
- the Initramfs PE Addon contains exactly `.initrd`;
- the Addon omits `.linux`, `.uname`, `.cmdline`, and other optional sections;
- BLS carries the target `architecture` and per-Deployment kernel command line
  through `options`;
- Ostrya-admin signs both finalized PE artifacts before publication.

These are project profile choices, not universal requirements of every UKI or PE
file. UAPI supports a broader set of sections; Ostrya intentionally uses only
the sections needed by its current boot contract.

## Artifact identity

The artifact model must distinguish at least:

- hash of the kernel payload section;
- hash of the initramfs payload section;
- hash of the complete UKI PE file;
- hash of the complete Addon PE file;
- metadata identity, including `.osrel`, `.uname`, and relevant sections;
- signature identity and signing policy.

A payload hash alone is insufficient to prove that two complete PE files are
interchangeable. Reuse decisions must account for architecture, metadata,
section layout, compatibility, and signature policy.

The final identity scheme must also decide whether a UKI is reusable when its
`.linux` payload is identical but OS metadata or signatures differ. Similarly,
matching `.uname` strings alone must not be treated as proof that an Addon is
compatible with every Kernel carrying that release string.

## Creation and validation

For a new or changed Kernel payload, Admin must determine whether a compatible,
valid UKI already exists. If not, the project build pipeline must produce the
required UKI and validate its PE structure and required sections.

For a new or changed Initramfs payload, Admin must determine whether a
compatible, valid Addon already exists. If not, the build pipeline must produce
the PE Addon and validate its PE structure and required sections.

Before associating artifacts with a Deployment, validation must cover the
applicable architecture, payload and file hashes, section presence/absence,
metadata, kernel/initramfs compatibility, signing state, and storage readability
by the supported boot chain.

The exact build toolchain and whether Admin invokes a separate artifact-builder
interface remain open. Admin owns lifecycle and publication, not necessarily the
low-level kernel or initramfs build process.

## Atomic publication

Artifacts must be written to temporary names or a staging area, validated,
synchronized according to the filesystem durability contract, and only then
published under their final content identity.

A BLS entry must not refer to an artifact before that artifact is fully
published. A failed build or signature operation must not leave a valid-looking
artifact record pointing to incomplete bytes.

## Sharing and references

An artifact may be shared by several Deployments. The reference model must
therefore be many-to-many:

- one Deployment references one Kernel UKI;
- one Deployment references one Initramfs Addon;
- one artifact may be referenced by multiple Deployments.

Removing one Deployment releases only its references. The artifact may be
removed only when no protected Deployment, BLS entry, in-progress transaction,
or recovery record requires it.

## Secure Boot and signatures

UKI and Addon signature policy must be defined for the supported Secure Boot
configurations. The design must distinguish the signature on each PE file from
the integrity of BLS entries and the trustworthiness of Deployment selection
options.

The selected systemd-stub or alternative consumer's actual PE Addon validation
behavior must be verified by version and test. UAPI's definition of the BLS
`extra` key does not, by itself, prove how every bootloader and stub loads or
validates a referenced Addon.

## libostree comparison

libostree groups kernel and initramfs data using boot checksums and creates
bootloader entries as part of Deployment management. Its current deployment
model also includes boot artifact handling and bootloader integration.

Ostrya adopts artifact sharing and the principle that boot artifacts have
independent references from Deployments. It replaces OSTree's kernel/initramfs
boot-checksum and deployment layout with the project's separate UKI and PE Addon
layers. The exact UKI/Addon identity and validation rules are project-specific.

Primary references:
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)
- [UAPI Unified Kernel
  Image](https://uapi-group.org/specifications/specs/unified_kernel_image/)
- [UAPI Boot Loader
  Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)

## Open questions

- What exact PE sections and metadata are required or forbidden in each
  artifact?
- What is the canonical identity key and filename for each artifact type?
- How are signing keys, signatures, and key rotation represented?
- What compatibility evidence beyond `.uname` is required?
- Which tool or API builds the UKI and Addon, and which component owns that tool
  invocation?
- Which bootloader/stub versions are supported and tested?
