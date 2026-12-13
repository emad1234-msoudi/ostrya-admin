# Boot Artifact Format Specification {#boot-artifact-format-specification}

## Status and scope

**Status: Draft specification.** This document defines the project's
two-layer boot-artifact model and the UAPI.5 profile required by that
model. Exact filenames, directories, build tools, signing policy, and
artifact identity representation remain TBD.

The project manages boot artifacts but does not install, build,
configure, or modify the external Boot Manager itself.

## Artifact layers

The baseline architecture separates boot resources into:

1. **Kernel Artifact Layer** — independently stored UKI artifacts.
2. **Initramfs Artifact Layer** — independently stored PE Addon artifacts.
3. **Deployment Boot Layer** — a BLS Type #1 entry associating one
   Deployment with its selected Kernel and Initramfs artifacts.

Each Deployment selects one Kernel Artifact and one Initramfs Artifact
in the baseline design. Multiple Deployments may share either artifact.
Artifact lifecycle and GC must preserve shared references.

## Kernel Artifact: UKI profile

A UKI is a UEFI PE/COFF executable. Under UAPI.5, the `.linux`
section is required for an image to qualify as a UKI. Other sections
include optional OS release metadata, command line, initrd, microcode,
device tree, kernel release, SBAT, and TPM PCR-related metadata.

The project profile requires a valid UAPI.5 UKI for the target
architecture. At minimum, validation must establish:

- PE/COFF structure and UEFI application subsystem;
- presence of the required `.linux` section;
- target architecture compatibility;
- internally consistent kernel metadata;
- the required project integrity and signature policy, once ratified.

The presence and content of `.osrel`, `.cmdline`, `.initrd`,
`.uname`, `.sbat`, `.pcrsig`, and `.pcrpkey` are subject to
the project's eventual build and security profile. They must not be
invented from the fact that UAPI defines them.

## Initramfs Artifact: PE Addon profile

A PE Addon is a regular PE UEFI application binary used with a UKI.
UAPI.5 specifies that a PE Addon must not contain `.linux` and
must contain at least one recognized resource section, including
`.initrd`, `.cmdline`, `.dtb`, `.dtbauto`, or `.ucode`.

For the project's Initramfs Artifact role, the baseline profile requires
the PE Addon to contain an `.initrd` section. This is a project-specific
profile requirement, not a universal UAPI requirement. The section
contains cpio archive data that the UKI stub appends to the regular
initrd input as defined by UAPI.5.

If both the UKI and Addon contain `.uname`, UAPI.5 requires them to
match exactly; a mismatch causes rejection. The project should include
and validate `.uname` in both artifacts, or define an equally strong
kernel compatibility check. The final choice remains TBD.

A PE Addon may contain additional supported sections. The project's
initial profile does not require a `.cmdline` section. The source of
the per-Deployment kernel command line is defined by the
[Admin/Bootup Contract](admin-bootup-contract.md).

## BLS association

A Deployment's Type #1 entry references its UKI using the UAPI `uki`
key and references its PE Addon using one `extra` key whose path ends
in `.addon.efi`.

UAPI.1 defines `.addon.efi` as a recognized suffix for PE Addons and
states that this resource type is applicable only when `uki` or
`uki-url` is set. The project baseline uses local paths, not remote
`uki-url` references.

The project baseline associates exactly one UKI and one Initramfs
PE Addon with each Deployment entry. UAPI permits multiple `extra`
keys; the one-Addon limit is project policy for the initial profile.

## Artifact identity and storage

UKIs and PE Addons are independently managed resources. Their identity
must not be inferred solely from a Deployment ID because artifacts may
be shared by multiple Deployments.

The artifact ID format, content-addressing strategy, storage directories,
file naming, metadata sidecars, and relationship to the Ostrya repository
remain TBD. The implementation must nevertheless be able to answer:

- which exact artifact bytes a Deployment references;
- which architecture and kernel release the artifact targets;
- which integrity/signature policy was applied;
- which Deployments and BLS entries reference it;
- whether it is safe to remove.

BLS paths must resolve on the filesystem containing the entry. Artifact
publication must complete and validate before an entry referencing it
becomes visible.

## Integrity and Secure Boot

UAPI.5 defines PE/COFF structure and describes authentication of PE
Addons through normal UEFI Secure Boot logic. It does not select the
project's trust roots, signing keys, revocation policy, reproducible
build policy, or key-rotation procedure.

The project security profile must define accepted signing authorities,
key enrollment assumptions, signature verification and revocation,
whether both UKI and Addon must be signed, artifact digests, SBAT,
TPM PCR expectations, and unsigned development-artifact handling.

Until that profile is approved, no specific signing workflow is normative.

## Boot Manager compatibility

The project recommends Visor as its preferred external UEFI Boot Manager,
but the architecture remains Boot Manager-agnostic. General UKI support
does not prove support for this exact BLS Type #1 combination of `uki`
and `extra *.addon.efi`.

A compatibility test must demonstrate that the selected Boot Manager
recognizes the BLS entry, loads the referenced UKI, makes the PE Addon
available to the UKI stub according to UAPI.5, and passes the effective
kernel command line required by Ostrya-bootup.

The Boot Manager itself remains outside Ostrya-admin and Ostrya-bootup
installation and maintenance scope.

References: [UAPI.5 — UKI components and PE Addons](https://uapi-group.org/specifications/specs/unified_kernel_image/),
[UAPI.1 — Type #1 entries and extra resources](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Open items

- Artifact IDs, naming, directories, and sidecar metadata.
- UKI and Addon build pipeline and reproducibility requirements.
- Whether both artifacts carry and validate `.uname`.
- Kernel command-line source and composition.
- Signature, Secure Boot, SBAT, and PCR profile.
- Visor interoperability test for `uki` plus `.addon.efi`.
- Artifact publication and rollback protocol.
