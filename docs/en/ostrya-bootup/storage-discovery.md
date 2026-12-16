# Physical Storage and BootStore Discovery {#ostrya-bootup-storage-discovery}

## Purpose

Bootup must discover the exact Physical Storage belonging to the selected
Sysroot and the XBOOTLDR assigned to that installation. It must not infer the
installation from enumeration order or from an unverified mount point.

## Physical Storage identity

Each Sysroot has a human-readable Sysroot ID and a stable Sysroot UUID. Physical
Storage filesystem UUID and GPT PARTUUID are location identifiers; optional
Btrfs subvolume information is an additional locator. These values must not be
conflated.

The selected Deployment input and storage locator must resolve to exactly one
Sysroot. Missing, duplicate, contradictory, or ambiguous identity is fatal.

## XBOOTLDR discovery

Every supported Ostrya installation requires XBOOTLDR. On GPT, Bootup must
identify the XBOOTLDR assigned to the disk containing the active ESP and
validate:
- GPT type GUID for XBOOTLDR;
- expected PARTUUID and filesystem identity;
- same-disk relationship to the active ESP;
- expected filesystem profile;
- that the discovered filesystem is mounted from the expected device at Physical
  Storage `boot/`.

A mount appearing at `/sysroot/boot` is not sufficient proof of identity. Bootup
must verify the mount source and configured locator. A missing or mismatched
XBOOTLDR is a fatal boot error; there is no fallback to ESP or the underlying
unmounted directory.

## Mount sequence

The required early-boot relationship is:

1. discover and mount the installation's Physical Storage at `/sysroot`;
2. validate the real `/sysroot/boot` mount-point directory;
3. discover and mount the assigned XBOOTLDR at `/sysroot/boot`;
4. validate the per-Sysroot UUID namespace and `deployment.toml` inventory;
5. resolve the selected Deployment and its `deploy.toml`;
6. preserve Physical Storage as runtime `/sysroot` and XBOOTLDR as final `/boot`
   through root transition.

The ESP remains separately available at `/efi` when required by the runtime
mount contract. Bootup does not install or modify the Boot Manager.

## Shared-disk and multi-disk cases

Two Ostrya installations on one GPT disk share that disk's ESP/XBOOTLDR but have
distinct Physical Storage filesystems, Sysroot UUIDs, State data, and
repositories. Bootup must select only the namespace named by the validated
Sysroot identity.

A Sysroot bootable from multiple disks has a required BootStore set. Bootup must
identify the BootStore used for the current boot and validate the corresponding
namespace. Admin publication and GC must maintain the full required set; Bootup
must not treat one stale copy as authoritative for global liveness.

## Runtime visibility

Physical Storage remains reachable after root transition through `/sysroot`. The
actual XBOOTLDR mounted at `/sysroot/boot` remains visible as final `/boot`. The
ESP is mounted separately at `/efi`. Mount propagation and soft-reboot lifecycle
are part of the shared mount contract.

## Failure conditions

Classify missing Physical Storage, ambiguous Sysroot identity, unsupported
filesystem, missing XBOOTLDR, wrong partition type, unexpected PARTUUID, wrong
filesystem, incorrect same-disk relationship, mount failure, missing Sysroot
namespace, invalid inventory, and I/O errors. Bootup must not silently select
another Sysroot, State, Deployment, or BootStore.

## References

- [UAPI.1 Boot Loader
  Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
- [UAPI.2 Discoverable Partitions
  Specification](https://uapi-group.org/specifications/specs/discoverable_partitions_specification/)
- [Physical Storage and Boot Storage
  Layout](../specifications/storage-layout.md)
