# External References {#references-overview}

## Purpose and authority

This section records the external standards, upstream projects, and Linux
facilities that inform the Ostrya architecture. It is an evidence library, not a
source of project policy. Each reference must distinguish what the external
source actually requires or implements from the choices Ostrya makes on top of
it.

Version-sensitive behavior must identify the examined version or commit. Mutable
upstream links are useful research entry points, but claims that constrain
implementation should use a versioned specification, manual, source file, or
test where available.

## Document map

- [libostree](libostree.md) — behavioral comparison for immutable-system
  administration, Sysroot lifecycle, Deployments, activation, runtime status,
  retention, and early boot.
- [Ostrya Repository Library](ostrya-library.md) — repository ownership and API
  research for the pinned Ostrya baseline.
- [UAPI Linux File System Hierarchy](uapi-filesystem-hierarchy.md) — standard
  filesystem hierarchy requirements relevant to Physical Storage and runtime.
- [UAPI Boot Loader Specification](uapi-boot-loader-specification.md) —
  boot-entry format and interoperability requirements.
- [UAPI Unified Kernel Image](uapi-uki.md) — UKI structure and boot-artifact
  considerations.
- [Composefs](composefs.md) — image and filesystem behavior relevant to the
  immutable runtime root.
- [Linux OverlayFS](overlayfs.md) — kernel constraints for the Deployment /etc
  view, including upper/work directory requirements.
- [Linux Early Boot and Root Transition](linux-boot-process.md) — kernel,
  initramfs, and root-transition context.
- [Visor Boot Manager](visor.md) — research on a proposed external UEFI Boot
  Manager; compatibility remains subject to conformance testing.

## Source traceability record

Every reference document should make its evidence boundary explicit. Record the
following for each primary source, either in a compact review record or directly
beside the claim when multiple sources are involved:

- **Last reviewed:** the date the cited source was actually checked.
- **Version/revision:** a release, specification revision, kernel version, or
  immutable commit SHA. If the source is a living document and exposes no
  immutable revision, say so explicitly; never imply that a mutable URL is
  pinned.
- **Exact location:** the relevant section, heading, API symbol, source file, or
  configuration example supporting the claim.
- **Claim boundary:** whether the statement is an external normative
  requirement, observed upstream implementation behavior, project policy, or
  an unverified compatibility hypothesis.

A review date records when the source was inspected; it is not a release date
and does not make a mutable source immutable. When implementation depends on
version-sensitive behavior, pin the exact dependency/source revision and repeat
the review against that pinned revision before treating the claim as an
implementation constraint.

## Using the evidence

A reference does not automatically make a feature mandatory for Ostrya. For each
adopted behavior, the owning architecture or specification document must state
the project decision and explain any adaptation. Do not infer compatibility from
similar terminology, and do not treat one Boot Manager's behavior as a universal
UAPI guarantee.
