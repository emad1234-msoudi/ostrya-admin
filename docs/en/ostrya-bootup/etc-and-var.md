# etc and var Preparation {#ostrya-bootup-etc-and-var}

## Purpose and State var

The model separates State-scoped persistent var from Deployment-scoped etc
configuration.

Each State owns exactly one persistent var area. Deployments in that State share
it; different States never share it; no Deployment gets its own var. Bootup
resolves it only after validating Deployment membership and attaches it at the
mountpoint defined by the filesystem-layout specification.

The exact mapping of /var, /home, /root, /opt, and their subdirectories remains
a specification topic.

## Deployment-specific etc

Each Deployment owns its own etc upper. The lower configuration tree is usr/etc
from the selected Composefs image. The merged etc view uses OverlayFS with:

- **lowerdir** — usr/etc from the selected image;
- **upperdir** — the selected Deployment's persistent etc directory;
- **workdir** — the owning State's .etc-work directory.

Ostrya-admin copies the selected source Deployment's etc upper when creating a
new Deployment. Bootup only mounts the prepared upper; it does not copy it or
perform a three-way merge.

Copying must preserve OverlayFS semantics, including whiteouts, opaque
directories, ownership, permissions, xattrs, ACLs, and relevant security labels.
Plain recursive copying must not be assumed sufficient. Atomic publication and
crash recovery belong to Ostrya-admin specifications.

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
    ├── .etc-work/
    └── deployments/
        ├── <deployment-a>/
        │   ├── deploy.toml
        │   └── etc/
        └── <deployment-b>/
            ├── deploy.toml
            └── etc/
~~~

This is an architectural illustration, not the final Storage Layout ABI. The
exact nesting and names of State/Deployment directories remain TBD.

## OverlayFS constraints

The Linux kernel OverlayFS documentation requires workdir to be on the same
filesystem as upperdir. Therefore, putting .etc-work under a State is not
sufficient if a Deployment's etc upper resides on another filesystem. The
Storage Layout contract must guarantee same-filesystem placement for every
supported State/Deployment arrangement.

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

Fail if State var cannot be attached, Deployment etc upper is missing or
invalid, .etc-work is missing/unwritable/on another filesystem/already in use,
OverlayFS rejects the combination, or merged etc validation fails. Never fall
back to another State or Deployment.

## Open questions

Final State/Deployment paths; var mountpoint mapping; required OverlayFS
features; enforcement of same-filesystem placement; when .etc-work is created;
safe stale-work recovery; offline/runtime locking; and GC protection of the
workdir.
