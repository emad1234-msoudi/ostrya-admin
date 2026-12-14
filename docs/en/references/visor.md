# Visor Boot Manager Reference {#visor-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** upstream snapshot
  `2b03e996a10ff9e82cd58feb094fa1b1376d3679` (2026-12-10). See the [pinned
  README](https://github.com/IO-ZetZor/Visor-BootManager/blob/2b03e996a10ff9e82cd58feb094fa1b1376d3679/README.md)
  and [pinned
  boot.conf.example](https://github.com/IO-ZetZor/Visor-BootManager/blob/2b03e996a10ff9e82cd58feb094fa1b1376d3679/boot.conf.example).
- **Exact source locations:** README boot-method comparison and BLS field
  summary; `boot.conf.example` BLS deployment-browsing comments and the Linux
  entry example (kernel/initrd/cmdline fields).
- **Claim boundary:** documented capability descriptions are preliminary
  upstream evidence. The direct-UKI test is owner-reported, but its Visor
  revision, test environment, and reproducible test record are not captured in
  this reference. Support for Type #1 `uki` plus `extra` PE Addon is not
  established.

## Source and scope

Candidate project: [Visor Boot
Manager](https://github.com/IO-ZetZor/Visor-BootManager). The public README and
boot.conf example are mutable upstream sources. A supported integration must pin
a release or commit and test its parser.

## Publicly described capabilities

The README describes Visor as a UEFI Boot Manager that can launch EFI-stub
kernels and UKIs, chainload EFI applications, and discover BLS/OSTree
deployments. This establishes broad candidate relevance, not conformance to
every optional UAPI BLS field.

The public boot.conf example describes BLS fields it supports, including title,
version, linux, efi, initrd, options, program, machine-id, architecture, and
sort-key. That example does not establish support for the UAPI Type #1 uki key
or extra PE Addon references.

## Ostrya compatibility assessment

The owner has reported successful direct UKI boot testing with Visor. That is
evidence that Visor can launch a UKI in the tested setup. It does not prove that
a Type #1 entry using both uki and extra .addon.efi is parsed, that the Addon is
passed to the stub, or that the resulting command line matches the Ostrya
contract.

Visor therefore remains a proposed preferred candidate, not a verified
compatible dependency. Before claiming support, inspect a pinned source revision
and test the exact Type #1 profile, Addon loading, Secure Boot, effective
command line, and persistent/one-time selection requirements.

## Boundary

Ostrya-admin may write project BLS entries and manage its own artifacts. It must
not install Visor, modify its binary, or manage its private configuration. Boot
Manager selection and installation remain external.
