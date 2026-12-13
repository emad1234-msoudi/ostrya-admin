# BLS Type #1 Entry Format Specification {#bls-entry-format-specification}

## Status and scope

**Status: Draft specification.** This document defines the Ostrya
project profile for UAPI.1 Type #1 entries. UAPI requirements and
project-specific restrictions are distinguished below.

Ostrya-admin manages entry files and their referenced artifact lifecycle.
It does not install, configure internally, update, or modify the
external Boot Manager.

## Entry location and format

The project uses UAPI.1 Type #1 Boot Loader Specification entries.

The primary directory is:

~~~text
$BOOT/loader/entries/
~~~

Each menu entry is a UTF-8 UNIX-style text file with the `.conf`
suffix. UAPI requires the directory to be directly below the root of
the ESP or XBOOTLDR filesystem, not below `/EFI/`.

On GPT, UAPI defines `$BOOT` as XBOOTLDR when present, otherwise
the ESP. If both partitions exist, the ESP may also contain entries
for compatibility, but operating systems should write entries to
`$BOOT`.

Reference: [UAPI.1 — partitions and Type #1 entries](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Project entry profile

Each bootable Deployment has one active Type #1 entry in the project
profile. The entry must:

- use `uki` to reference the Deployment's selected UKI;
- use exactly one `extra` key referencing its selected PE Addon;
- include a human-readable `title`;
- identify target architecture through validated artifact metadata
  and, where used, the UAPI `architecture` key;
- provide exactly one effective Deployment selector to the kernel;
- reference only artifacts already published and validated.

The `uki` key supplies UKI semantics in a Type #1 entry. The project
profile must not also use `linux` or `initrd` to describe the same
UKI payload. The `extra` value must be a local path ending in
`.addon.efi`; UAPI identifies that suffix as a PE Addon resource
and makes it applicable only with `uki` or `uki-url`.

UAPI permits multiple `extra` keys. The single-Addon rule is a
project-specific baseline restriction.

## Recognized UAPI keys

The project may use these keys where their semantics are required
and verified:

- `title` — human-readable menu label;
- `version` — human-readable version/sort information;
- `machine-id` — UAPI machine identifier, if the project has a
  compatible machine identity;
- `sort-key` — menu sorting key;
- `architecture` — target EFI architecture;
- `uki` — local UKI path;
- `extra` — local PE Addon path(s);
- `options` — kernel parameters, subject to command-line composition.

The exact required/optional profile for `version`, `machine-id`,
`sort-key`, and `architecture` remains TBD. The project must not
invent a machine-id merely to populate the field.

The final command-line rule is in
[Admin/Bootup Contract](admin-bootup-contract.md). UAPI defines
`options` as kernel parameters to pass to the kernel and permits
multiple occurrences. With UKIs, the effective command line also
depends on the UKI stub and Secure Boot policy. The project must not
assume that arbitrary BLS `options` override an embedded UKI
`.cmdline`.

Reference: [systemd-stub — embedded command-line behavior](https://www.freedesktop.org/software/systemd/man/255/systemd-stub.html).

## Path rules

UAPI paths are interpreted relative to the root of the filesystem
containing the entry snippet. The `uki` and `extra` references
must therefore resolve against that filesystem, not the running
system's root directory.

The project profile requires:

- local, non-URL paths for the baseline deployment model;
- normalized paths with no `.` or `..` components;
- no path traversal or symlink escape during administrative validation;
- the referenced file to exist and be a regular file;
- exact filename casing to match the stored path;
- the referenced artifact to be on the same boot filesystem as the
  entry snippet.

UAPI explicitly documents normalization for several Type #1 resource
paths; the project applies the same safe-path requirement to `uki`
and `extra` references.

## Entry filenames

UAPI recommends unique entry filenames and restricts characters to
ASCII letters, digits, `+`, `-`, `_`, and `.`, with a length
between 1 and 255 characters including the suffix.

Ostrya-admin must generate a stable, collision-free filename for each
Deployment entry. The exact mapping from Deployment ID to BLS filename
is TBD and must be defined together with Deployment ID encoding.
The filename is an implementation identity, not the user-facing title.

## Lifecycle and publication

The entry must not become visible before all referenced artifacts
are published and validated. Removal must not delete a referenced
artifact while any protected entry or Deployment still needs it.

The exact write protocol, temporary filename, atomic replacement
semantics on the selected boot filesystem, and crash reconciliation
are governed by the Lock Protocol and GC Reference Model.

Ostrya-admin may manage BLS entry files and references. It must not
rewrite Boot Manager binaries, internal configuration, firmware NVRAM
BootOrder, or the Boot Manager's own installation.

## Boot Manager interoperability

The BLS specification defines the file contract; it does not guarantee
that every Boot Manager implements every optional key or the same UKI
and PE Addon behavior.

The selected Boot Manager must pass a conformance test for this profile,
including `uki`, `extra *.addon.efi`, and the effective kernel
command line. Visor is the proposed preferred Boot Manager, not a
mandatory runtime dependency. Its compatibility with this exact profile
remains unverified.

## Open items

- Exact required/optional key set.
- Effective kernel command-line source and duplicate handling.
- Deployment ID to BLS filename mapping.
- Artifact directory and filename mapping.
- Whether `machine-id` is used and its source.
- Boot filesystem discovery and publication semantics.
- Visor conformance results.
