# bootc XBOOTLDR Implementation Reference {#bootc-xbootldr-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Primary implementation evidence:** [bootc PR
  #2573](https://github.com/bootc-dev/bootc/pull/2573), merged 2026-11-11.
- **Related failure analysis:** [bootc issue
  #2653](https://github.com/bootc-dev/bootc/issues/2653).
- **Current documentation:** [bootc
  Bootloaders](https://bootc.dev/bootc/bootloaders.html).
- **Claim boundary:** these sources describe bootc's Composefs backend and
  systemd-boot integration. They do not establish universal Boot Manager
  compatibility or a requirement for Ostrya to copy bootc's implementation.

## PR #2573: Composefs with XBOOTLDR

The merged change adds XBOOTLDR support to bootc's Composefs backend when using
systemd-boot. With a VFAT XBOOTLDR next to the ESP, bootc places UKIs, BLS
entries, kernels, and initramfs resources on XBOOTLDR, while the Boot Manager
and its loader configuration remain on the ESP. The PR reports install, upgrade,
rollback, and GC test coverage for this systemd-boot path.

Important limits:
- XBOOTLDR is used when present; bootc does not require it universally.
- The PR targets systemd-boot and does not prove that GRUB or another Boot
  Manager consumes the same profile.
- The installer must arrange the partition; the change does not create XBOOTLDR
  in every installation mode.
- This is evidence that a Composefs system can use a separate boot filesystem
  for kernel resources; it is not evidence that Ostrya should place its primary
  repository on VFAT.

## Issue #2653: stale boot stores and unsafe GC

The issue documents a multi-disk Composefs failure mode: when several ESPs
belong to a multi-disk root but only one is updated, the booted copy may be
newer than another copy. If GC derives liveness from only the currently used
ESP, Deployments still needed by a stale boot path may be treated as orphaned.

The architectural lesson for Ostrya is that a multi-disk Sysroot must model all
required BootStores as a set. Publication must synchronize every required store,
and GC must compute the union of references across all required stores. If any
required store cannot be inspected or synchronized, destructive GC must fail
closed for affected resources.

## Relevance to Ostrya

Ostrya adopts a stronger policy than bootc's optional XBOOTLDR behavior:
XBOOTLDR is mandatory. It also uses per-Sysroot UUID namespaces and a
per-Sysroot deployment inventory so that GC does not infer Deployment liveness
by scanning BLS files.

Ostrya remains Boot Manager-independent. The bootc PR is implementation evidence
for the systemd-boot path only; the chosen Boot Manager must pass Ostrya's own
version-pinned conformance tests.

## Related upstream note

The previously mentioned bootc issue/PR number 61 is not the XBOOTLDR
implementation. The directly relevant merged change is PR #2573; the multi-disk
GC failure analysis is issue #2653.
