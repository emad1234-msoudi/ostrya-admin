# State Configuration and Persistent Data {#ostrya-bootup-etc-and-var}

## State selection and ownership

After resolving and validating a Deployment, Ostrya-bootup resolves its owning
State. That State is the sole source of persistent `etc/` and `var/` for the
boot. No data is selected from another State or copied from another Deployment.

Every State owns one `etc/` upper, one `var/`, and one `.etc-work/`. Deployments
in the same State share these directories. Different States remain isolated.

## /etc OverlayFS assembly

The selected Commit's Composefs image supplies `/usr/etc` as the lower
configuration tree. Bootup mounts the State's `etc/` upper over that lower using
the State's `.etc-work/` as the OverlayFS work directory:

- **lowerdir:** `/usr/etc` from the selected Deployment's Composefs image;
- **upperdir:** `etc/` owned by the Deployment's State;
- **workdir:** `.etc-work/` owned by the same State.

The upper is persistent across Deployments in that State. Bootup does not copy
it, migrate it, or run an OSTree three-way merge. Deployment preparation also
does not copy it. A rollback therefore changes the immutable image and its
`/usr/etc` lower, but preserves the State's existing upper configuration.

The upper and workdir must satisfy Linux OverlayFS requirements, including
same-filesystem placement and exclusive use of the workdir by the active
overlay. The workdir must be suitable and empty when mounting, and must not be
modified while the overlay is active. Bootup must fail safely if the combination
is invalid; it must not clear an unverified stale work directory.

## /var attachment and FHS path mapping

Bootup attaches the State's single persistent `var/` as runtime `/var`. The
Commit's `/var` must be empty. OS image content must not rely on files shipped
in `/var` being refreshed during later Deployment creation; services should
initialize runtime data through mechanisms such as tmpfiles or systemd-managed
state directories.

The Ostrya filesystem profile uses these persistent mappings:

| Image path   | Target          |
| ------------ | --------------- |
| `/home`      | `/var/home`     |
| `/opt`       | `/var/opt`      |
| `/srv`       | `/var/srv`      |
| `/root`      | `/var/roothome` |
| `/usr/local` | `/var/usrlocal` |
| `/mnt`       | `/var/mnt`      |
| `/tmp`       | `/sysroot/tmp`  |

The listed paths are symbolic links in the image to the specified targets.
`/tmp` is the exception to State-var storage: its target is the Physical Storage
`tmp/` directory exposed through runtime `/sysroot`. The other listed targets
are within the State's `var/`. This is the adopted OSTree-style mapping, not a
claim that FHS itself requires these links.

## Runtime ordering

Bootup must establish the selected Deployment's Composefs root and the Physical
Storage access path, resolve the owning State, attach State `var/`, and assemble
merged `/etc` before completing the root transition. The exact mount namespace
and propagation details are governed by the boot and storage contracts.

## Failure conditions

Bootup fails explicitly if the State binding is invalid, State `var/` or `etc/`
is missing or unusable, `.etc-work/` is missing/unwritable/on a different
filesystem/already in use, or OverlayFS rejects the mount. It must not fall back
to another State or Deployment's mutable data.

## References

- [State and Deployment Model](../architecture/state-and-deployment-model.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [Linux OverlayFS
  documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- [UAPI Linux File System Hierarchy](../references/uapi-filesystem-hierarchy.md)
- [libostree filesystem mapping](../references/libostree.md)
