# Boot Artifact Format Specification {#boot-artifact-format-specification}

## Status and scope

**Status: Draft specification.** This document defines the project's two-layer
boot-artifact model and the UAPI.5 profile required by that model. Exact
filenames, directories, build tools, signing trust/key policy, and artifact
identity representation remain TBD. Ostrya-admin's responsibility to sign both
finalized PE artifacts before publication is already fixed.

The project manages boot artifacts but does not install, build, configure, or
modify the external Boot Manager itself.

## Artifact layers

The baseline architecture separates boot resources into:

1. **Kernel Artifact Layer** — independently stored UKI artifacts.
2. **Initramfs Artifact Layer** — independently stored PE Addon artifacts.
3. **Deployment Boot Layer** — a BLS Type #1 entry associating one Deployment
   with its selected Kernel and Initramfs artifacts.

Each Deployment selects one Kernel Artifact and one Initramfs Artifact in the
baseline design. Multiple Deployments may share either artifact. Artifact
lifecycle and GC must preserve shared references.

## Kernel Artifact: UKI profile

A UKI is a UEFI PE/COFF executable. Under UAPI.5, the `.linux` section is
required for an image to qualify as a UKI. Other sections include optional OS
release metadata, command line, initrd, microcode, device tree, kernel release,
SBAT, and TPM PCR-related metadata.

The Ostrya Kernel UKI profile contains exactly one UAPI payload section:
`.linux`. `.osrel`, `.uname`, `.cmdline`, `.initrd`, and all other optional
sections are absent. This is intentionally narrower than UAPI.5, which requires
`.linux` but allows additional sections.

Validation must establish valid PE/COFF structure and UEFI application
subsystem, exactly one `.linux` payload section, consistency between the built
kernel and external compatibility record, and successful signature verification
after Ostrya-admin signs the finalized PE image. Target EFI architecture is
recorded and validated in the BLS `architecture` key, not duplicated in UKI
metadata.

## Initramfs Artifact: PE Addon profile

A PE Addon is a regular PE UEFI application binary used with a UKI. UAPI.5
specifies that a PE Addon must not contain `.linux` and must contain at least
one recognized resource section, including `.initrd`, `.cmdline`, `.dtb`,
`.dtbauto`, or `.ucode`.

For the project's Initramfs Artifact role, the baseline profile requires the PE
Addon to contain an `.initrd` section. This is a project-specific profile
requirement, not a universal UAPI requirement. The section contains cpio archive
data that the UKI stub appends to the regular initrd input as defined by UAPI.5.

The Ostrya profile does not include `.uname` in either artifact. Kernel and
initramfs compatibility is validated by Ostrya-admin using build inputs and an
external compatibility record before association. The UAPI conditional `.uname`
matching rule therefore does not participate in the current profile.

The Ostrya Initramfs Addon profile contains exactly one UAPI resource section:
`.initrd`. It omits `.linux`, `.uname`, `.cmdline`, and all other optional
sections. The per-Deployment kernel command line is carried only by the BLS Type
#1 `options` field, as defined by the [BLS Entry Format](bls-entry-format.md).

## BLS association

A Deployment's Type #1 entry references its UKI using the UAPI `uki` key and
references its PE Addon using one `extra` key whose path ends in `.addon.efi`.

UAPI.1 defines `.addon.efi` as a recognized suffix for PE Addons and states that
this resource type is applicable only when `uki` or `uki-url` is set. The
project baseline uses local paths, not remote `uki-url` references.

The project baseline associates exactly one UKI and one Initramfs PE Addon with
each Deployment entry. UAPI permits multiple `extra` keys; the one-Addon limit
is project policy for the initial profile.

## Artifact identity and storage

UKIs and PE Addons are independently managed resources. Their identity must not
be inferred solely from a Deployment ID because artifacts may be shared by
multiple Deployments.

The published artifact directories are fixed by the boot-storage decision:
`$BOOT/ostrya/<sysroot-uuid>/artifacts/kernels/` for Kernel UKIs and
`$BOOT/ostrya/<sysroot-uuid>/artifacts/initrds/` for Initramfs PE Addons. The
per-Sysroot `deployment.toml` inventory records the exact artifact references.
The canonical artifact ID format, content-addressing strategy, filename
encoding, digest algorithm, and sidecar metadata remain TBD. The implementation
must nevertheless be able to answer:

- which exact artifact bytes a Deployment references;
- which architecture and kernel release the artifact targets;
- which integrity/signature policy was applied;
- which Deployments and BLS entries reference it;
- whether it is safe to remove.

BLS paths must resolve on the same XBOOTLDR filesystem containing the entry.
Artifact publication must complete and validate before an entry referencing it
becomes visible. The primary Ostrya repository remains on Physical Storage under
`ostrya/repo/`; XBOOTLDR is not a repository object store.

## Integrity and Secure Boot

UAPI.5 describes PE/COFF authentication of UKIs and PE Addons through the
platform's UEFI Secure Boot trust configuration. Ostrya-admin is responsible for
signing both finalized artifacts before publication and rejecting any artifact
whose signature does not validate against the configured policy.

Trust roots, key custody, rotation and revocation, SBAT, TPM PCR expectations,
reproducible-build policy, and unsigned development-artifact handling remain
security-policy decisions. A valid PE signature does not by itself authenticate
the mutable BLS entry or its `options` field.

## Boot Manager compatibility

The architecture remains Boot Manager-agnostic and does not currently select a
mandatory Boot Manager. Visor is a possible future candidate, not a proven
compatible dependency. General UKI support does not prove support for this exact
BLS Type #1 combination of `uki` and `extra *.addon.efi`.

A compatibility test must demonstrate that the selected Boot Manager recognizes
the BLS entry, loads the referenced UKI, makes the PE Addon available to the UKI
stub according to UAPI.5, and passes the effective kernel command line required
by Ostrya-bootup.

The Boot Manager itself remains outside Ostrya-admin and Ostrya-bootup
installation and maintenance scope.

References: [UAPI.5 — UKI components and PE
Addons](https://uapi-group.org/specifications/specs/unified_kernel_image/),
[UAPI.1 — Type #1 entries and extra
resources](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Open items

- Artifact IDs, naming, directories, and sidecar metadata.
- UKI and Addon build pipeline and reproducibility requirements.
- Kernel command-line grammar and Boot Manager handling of BLS `options`.
- Signature, Secure Boot, SBAT, and PCR profile.
- Version-pinned interoperability test for each candidate Boot Manager,
  including Visor, with `uki` plus `.addon.efi`.
- Artifact publication and rollback protocol.
