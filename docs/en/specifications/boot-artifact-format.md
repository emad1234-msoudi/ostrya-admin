# Boot Artifact Format Specification {#boot-artifact-format-specification}

## Status and scope

**Status: Draft specification with an owner-confirmed architectural baseline.**
This document defines the conventional Kernel and initramfs artifacts used by
the current Ostrya boot profile, their independent identities, compatibility
relationship, storage, publication, and reference lifecycle. Exact filenames,
identifiers, digest algorithms, metadata schemas, build tools, and security
policy remain TBD.

The current baseline does not package either artifact in an Ostrya-defined
Unified Kernel Image (UKI) or PE Addon. The deferred UKI design is preserved in
[Deferred UKI and PE Addon Boot
Architecture](../proposals/uki-addon-boot-architecture.md).

Ostrya-admin manages boot artifacts and their publication. It does not install,
build, configure, update, or modify the external Boot Manager.

## Artifact layers

The baseline has three independently meaningful layers:

1. **Kernel Artifact Layer** — a conventional Linux kernel image, stored as a
   regular file and referenced through the BLS Type #1 `linux` key.
2. **Initramfs Artifact Layer** — a conventional initramfs image, stored as a
   regular file and referenced through the BLS Type #1 `initrd` key.
3. **Deployment Boot Association** — a BLS Type #1 entry associating one
   Deployment with its selected Kernel and Initramfs artifacts and its effective
   command line.

Each bootable Deployment references one Kernel Artifact and one Initramfs
Artifact in the baseline profile. Multiple Deployments may share either artifact
when identity, architecture, compatibility, and policy checks permit it. The two
artifacts have independent identities and may have independent sharing sets.

## Kernel Artifact

The Kernel Artifact is the kernel image consumed through the selected Boot
Manager's BLS `linux` handling. Under the UEFI-only Ostrya profile, it must be
an EFI PE kernel image loadable by the selected Boot Manager, as required by
UAPI.1. It is **not** required to be wrapped in a project-specific Unified
Kernel Image (UKI): the conventional kernel remains a separate artifact and the
initramfs is supplied separately through `initrd`.

Admin's pre-publication validation must establish, to the extent supported by
the selected kernel format and build metadata:

- the artifact is a regular file and is safe to open without following untrusted
  path components;
- its target architecture is supported by the installation and selected boot
  path;
- its kernel release/build identity is recorded;
- its content digest matches the bytes being published;
- the associated initramfs compatibility evidence is available;
- the selected Boot Manager can load this kernel format from the configured
  XBOOTLDR filesystem.

A release string or filename alone is not proof of byte identity or complete
compatibility. The exact kernel inspection mechanism and compatibility metadata
format remain TBD.

## Initramfs Artifact

The Initramfs Artifact is a conventional initramfs image supplied through the
BLS Type #1 `initrd` key. It is not wrapped in a PE Addon in the current
baseline.

Validation must establish:

- the artifact is a regular file and is safely addressable;
- the image format and any compression layers are recognized by the supported
  boot path;
- its content digest matches the bytes being published;
- its intended kernel architecture/release or compatibility identity is
  recorded;
- the selected Boot Manager can load and pass it to the selected kernel.

The exact archive validation depth, compression profile, and compatibility
representation remain TBD. A digest establishes byte identity only when compared
against a trusted expected digest; it does not independently establish
authenticity.

## Kernel/initramfs association

A Deployment selects one Kernel Artifact and one Initramfs Artifact. Admin must
validate their declared compatibility before publishing or updating the
Deployment's boot association.

Compatibility is not inferred solely from matching filenames or release strings.
The future compatibility contract must identify the evidence used (for example,
build provenance, kernel release/configuration identity, architecture, and
initramfs build metadata) and define rejection behavior when evidence is absent
or contradictory.

The artifacts remain independently shareable. A Deployment removal releases only
its references; an artifact remains live while any Deployment, transaction,
recovery record, runtime protection, or required BootStore references it.

## BLS association

A Deployment's Type #1 entry references its Kernel Artifact through UAPI.1
`linux` and its Initramfs Artifact through UAPI.1 `initrd`. The per-Deployment
kernel command line is carried through `options` under the project profile.

The baseline uses local paths on the same XBOOTLDR filesystem as the entry. The
exact number and ordering of `initrd` keys, including whether the profile
permits multiple initramfs images, is a project-profile detail to be fixed in
the BLS specification; the initial Deployment association is one logical
initramfs artifact.

## Identity and storage

Kernel and Initramfs artifacts are independent managed resources. Their identity
must not be inferred solely from a Deployment ID because artifacts may be shared
by multiple Deployments.

Published files live under the owning Sysroot UUID namespace:

~~~text
$BOOT/ostrya/<sysroot-uuid>/artifacts/
├── kernels/
└── initrds/
~~~

The per-Sysroot `deployment.toml` inventory records the exact artifact
references. The main Ostrya repository remains on Physical Storage under
`ostrya/repo/`; XBOOTLDR artifacts are not repository objects.

The future identity contract must answer which exact bytes a Deployment
references, which architecture and kernel release they target, which
compatibility evidence was checked, which Deployments reference them, and
whether removal is safe. Canonical artifact IDs, content-addressing strategy,
digest algorithm, filename encoding, and sidecar metadata remain TBD.

## Integrity and security boundary

The current raw-artifact profile does not inherit UKI/PE Addon signature
coverage. In particular, signing or authenticating the kernel alone does not
authenticate a separately supplied initramfs. A digest stored in mutable
inventory is not an authenticity mechanism unless the inventory and expected
digest are themselves protected by a defined trust chain.

The project must separately specify:
- how the kernel is authenticated before execution;
- how the initramfs is authenticated before it is executed;
- how the expected integrity metadata is anchored in a trusted source;
- whether the selected Boot Manager or another pre-initramfs component performs
  verification;
- how the BLS entry and `options` are protected and bound to the selected
  Deployment;
- rollback/revocation policy.

Until that contract is selected and verified, the ADS must not claim that the
raw Kernel + Initramfs profile provides the same Secure Boot guarantee as a
signed UKI and PE Addon pair. Admin's structural validation and digest checking
are not substitutes for cryptographic authentication.

## Boot Manager compatibility

The architecture remains Boot Manager-agnostic. A candidate is supported only
after a version-pinned conformance test demonstrates its handling of the
project's BLS Type #1 `linux`, `initrd`, `architecture`, and `options` profile,
including the actual kernel and initramfs formats and XBOOTLDR filesystem.

The Boot Manager itself remains outside Ostrya-admin and Ostrya-bootup
installation and maintenance scope.

## Open items

- Kernel and initramfs canonical IDs, naming, and metadata representation.
- Exact kernel format/architecture validation and supported compression formats.
- Initramfs archive/compression validation profile.
- Kernel/initramfs compatibility evidence and rejection rules.
- Exact `linux`/`initrd` BLS cardinality and ordering profile.
- Secure Boot/authenticity chain for the separately stored initramfs and kernel.
- BLS text and command-line integrity.
- Version-pinned Boot Manager conformance and XBOOTLDR filesystem compatibility.
- Publication, rollback, and crash-recovery details.

References: [UAPI.1 Boot Loader
Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/),
[Linux kernel documentation](https://docs.kernel.org/).
