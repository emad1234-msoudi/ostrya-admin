# UAPI Discoverable Partitions Specification Reference {#uapi-dps-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Specification:** UAPI.2 Discoverable Partitions Specification, version 1.0.
- **Primary source:** [UAPI.2 current
  specification](https://uapi-group.org/specifications/specs/discoverable_partitions_specification/).
- **Relevant locations:** partition type UUID table; ESP and XBOOTLDR
  descriptions; “Suggested Mode of Operation”; “Sharing of File Systems between
  Installations”.
- **Claim boundary:** partition GUIDs and shared-disk guidance are external
  standard facts. Requiring XBOOTLDR and assigning Ostrya-specific namespaces
  are project policy.

## Relevant partition types

UAPI.2 identifies:
- EFI System Partition (ESP): `c12a7328-f81f-11d2-ba4b-00a0c93ec93b`;
- Extended Boot Loader Partition (XBOOTLDR):
  `bc13c2ff-59e6-4262-a352-b275fd6f7172`.

UAPI.2 describes the ESP as VFAT and XBOOTLDR as typically VFAT. When both
exist, XBOOTLDR is mounted at `/boot` and ESP at `/efi`, subject to explicit
mount configuration and discovery rules.

## Sharing and installation isolation

UAPI.2 states that two Linux operating systems on the same disk may share ESP
and XBOOTLDR, while retaining separate root, `/usr`, and `/var` partitions. This
aligns with UAPI.1's shared boot-filesystem model.

Ostrya adopts shared ESP/XBOOTLDR per GPT disk and requires XBOOTLDR. Each
installation keeps independent Physical Storage, State data, and repository. Its
stable Sysroot UUID selects a private metadata/artifact namespace within the
shared XBOOTLDR.

## What UAPI.2 does not decide

UAPI.2 does not define Ostrya's Sysroot UUID, per-Sysroot deployment inventory,
State `deployments.toml` outcome registry, BLS ownership scheme, offline
staging, transaction protocol, or GC algorithm. These remain project contracts.

Reference: [UAPI.2 Discoverable Partitions
Specification](https://uapi-group.org/specifications/specs/discoverable_partitions_specification/).
