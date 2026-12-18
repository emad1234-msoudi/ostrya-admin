# etc and var Preparation {#ostrya-bootup-etc-and-var}

## Purpose and State var

The State owns both persistent `var/` and persistent `etc/` shared by its
Deployments.

Each State owns exactly one persistent `var/` and one persistent `etc/` upper.
Deployments in that State share both; different States never share them; no
Deployment gets its own `var/` or `etc/`. Bootup resolves it only after
validating Deployment membership and attaches it at the mountpoint defined by
the filesystem-layout specification.

The supported profile follows the OSTree-adapting FHS mapping:

- `/home` → `/var/home` (a real directory inside the State's `var/`);
- `/root` → `/var/roothome`;
- `/opt` → `/var/opt`;
- `/srv` → `/var/srv`;
- `/usr/local` → `/var/usrlocal`;
- `/mnt` → `/var/mnt`;
- `/tmp` → `/sysroot/tmp` (transient and outside State `var/`).

The Commit's `/var` directory is empty. The OS image's boot-time directory
population mechanism creates the target directories inside the owning State's
`var/`; they are not seeded from Commit `/var`. `/var/home` must not be a
symlink to global `/sysroot/home`, because that would defeat State isolation.
Bootup must also ensure the transient `/sysroot/tmp` target exists before the
root transition; its backing and cleanup policy remain separate from State
`var/` persistence. See [Storage
Layout](../specifications/storage-layout.md#state-var-and-fhs-path-mapping) and
the [libostree reference](../references/libostree.md).

## State-scoped etc

Each State owns one persistent `etc/` upper shared by all Deployments. The
selected Composefs image supplies `/usr/etc` as lower; the State's `etc/` is the
upper and `.etc-work/` is the workdir. Deployment creation does not copy or fork
an upper. A Deployment switch changes the image lower but preserves the State
upper. Rollback changes Root/Commit only and does not roll back `/etc` or
`/var`. No three-way merge is performed.

## Confirmed State-level .etc-work decision

**Confirmed project decision:** each State contains exactly one persistent
`.etc-work/` directory. Ostrya-bootup uses it as the OverlayFS workdir for that
State's active `/etc` overlay. The directory is State-scoped management storage
on Physical Storage; it is not part of the runtime filesystem.

Illustrative structure:

~~~text
state/
└── <state-id>/
    ├── var/
    ├── etc/
    ├── .etc-work/
    ├── deployments.toml
    └── deployments/
        ├── <deployment-a>/
        │   └── deploy.toml
        └── <deployment-b>/
            └── deploy.toml
~~~

This is an architectural illustration, not the final Storage Layout ABI. The
exact nesting and names of State/Deployment directories remain TBD.

## OverlayFS constraints

The Linux kernel OverlayFS documentation requires workdir to be on the same
filesystem as upperdir. The State's `etc/` upper and `.etc-work/` must therefore
reside on the same filesystem. The Storage Layout contract must guarantee
same-filesystem placement for every supported State/Deployment arrangement.

The workdir must also be a real, empty directory when the OverlayFS mount is
created, must be suitable for OverlayFS, and must not be concurrently assigned
to multiple overlay mounts. The kernel may use it for internal working state
while the overlay is mounted; bootup must not modify it then. The baseline model
has one active Deployment root per running State, so that State's .etc-work is
reserved for its active etc overlay. Offline tools must not mount a second
overlay using the same workdir. A future requirement for concurrent mounts needs
distinct workdirs and an explicit architecture change.

Reference: [Linux kernel OverlayFS
documentation](https://docs.kernel.org/filesystems/overlayfs.html).

## Lifecycle and recovery

.etc-work is OverlayFS internal working state, not a second copy of
configuration and not user data. Bootup must not delete or recreate it while
mounted. It must verify that it exists, is writable, is on the correct
filesystem, and is not already in use.

If interrupted boot leaves workdir state that OverlayFS rejects, bootup fails
safely. It must not recursively clear the directory as an unverified recovery
action. A safe stale-work recovery procedure and its owner remain to be
specified.

Ostrya-admin GC must protect .etc-work while referenced by a booted or
in-progress overlay mount. State removal must coordinate with mount and
transaction protection.

## Runtime filesystem

`/run` is reserved for runtime state such as sockets, logs, and other ephemeral
data. It is separate from the persistent State-level OverlayFS workdir. The UAPI
filesystem hierarchy describes the distinct roles of `/run` and `/var`.

Reference: [UAPI Linux File System
Hierarchy](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/).

## Failure conditions

Fail if State `var/` or `etc/` cannot be attached, the State `etc/` upper is
missing or invalid, `.etc-work/` is missing, unwritable, on another filesystem,
or already in use, OverlayFS rejects the combination, or merged etc validation
fails. Never fall back to another State or Deployment.

## Open questions

Final State/Deployment paths; required OverlayFS features; enforcement of
same-filesystem placement; when .etc-work is created; safe stale-work recovery;
offline/runtime locking; and GC protection of the workdir.
