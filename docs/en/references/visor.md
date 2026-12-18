# Visor Boot Manager Reference {#visor-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Version/revision:** upstream snapshot
  `2b03e996a10ff9e82cd58feb094fa1b1376d3679` (2026-12-10). See the [pinned
  README](https://github.com/IO-ZetZor/Visor-BootManager/blob/2b03e996a10ff9e82cd58feb094fa1b1376d3679/README.md)
  and [pinned boot.conf
  example](https://github.com/IO-ZetZor/Visor-BootManager/blob/2b03e996a10ff9e82cd58feb094fa1b1376d3679/boot.conf.example).
- **Claim boundary:** documented capabilities are preliminary upstream evidence.
  Direct-UKI testing is owner-reported; support for Ostrya's current
  conventional Type #1 `linux` + `initrd` profile and selection interface is not
  established.

## Candidate status

Visor is a possible future external UEFI Boot Manager. It is not currently a
mandatory dependency, selected implementation, or proven-compatible target. The
architecture remains Boot Manager-independent.

## Publicly described capabilities

The README describes launching Boot Manager kernels and UKIs, chainloading EFI
applications, and discovering BLS/OSTree deployments. The public
`boot.conf.example` lists fields such as title, version, linux, efi, initrd,
options, program, machine-id, architecture, and sort-key.

That example does not establish support for Ostrya's complete conventional Type
#1 `linux` + `initrd` profile, its path rules, effective command line, or
selection interface. Direct UKI launch is historical research and does not prove
compatibility with the current profile.

## Ostrya compatibility requirements

Before Visor can be called compatible, a pinned source revision and reproducible
UEFI test must demonstrate:
- parsing Type #1 `linux` and `initrd`;
- loading the conventional kernel and initramfs formats from XBOOTLDR;
- correct effective `options` command line;
- architecture filtering and path resolution on XBOOTLDR;
- the effective authentication/integrity path for the separately stored Kernel
  and Initramfs, once the project's trust policy is defined;
- required next-boot and one-time selection integration without private
  configuration changes.

Until these tests pass, Visor remains a candidate only.

## Ownership boundary

Ostrya-admin manages its BLS Type #1 entries and artifacts. It must not install
Visor, modify its binary, or manage its private configuration. Boot Manager
installation and maintenance remain external.
