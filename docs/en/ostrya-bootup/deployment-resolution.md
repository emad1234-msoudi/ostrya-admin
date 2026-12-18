# Deployment and State Resolution {#ostrya-bootup-deployment-resolution}

## Purpose and selection source

Deployment resolution converts the identity selected by the external boot chain
into validated metadata and storage references for root assembly. A Deployment
has an identity independent of its Commit and belongs to exactly one State.

The illustrative kernel parameter is:

~~~text
rd.ostrya.deployment=<deployment-id>
~~~

Its grammar belongs to the Boot Contract specification. Bootup consumes the
selected ID; it does not implement menu selection, next-boot policy, rollback,
retention, or automatic fallback.

## Resolution procedure

The resolver requires validated Physical Storage, the selected Deployment ID,
the State/Deployment metadata roots, the State registry, and local repository
context.

1. Validate exactly one usable Deployment ID.
2. Locate and read the Deployment's `deploy.toml`.
3. Parse the supported schema and verify its embedded Deployment ID.
4. Resolve the owning State and verify membership.
5. Read the State's `deployments.toml` and validate that the Deployment is
   registered and eligible for this boot attempt.
6. Read the referenced Commit identity.
7. Resolve the State-owned `etc/`, `var/`, and `.etc-work/`.
8. Pass validated references to image resolution and root assembly.

Directory names alone are not proof of identity. Metadata and path identity
must agree. Exact paths are owned by the Storage Layout specification.

## Durable outcome and runtime identity

The State registry records the Deployment's durable outcome: ready but not yet
successfully booted, successfully booted/used, or incomplete because a boot
attempt failed or did not complete. Bootup reads and updates the relevant
outcome according to the Admin/Bootup contract; it does not invent additional
Deployment lifecycle states.

Current Booted identity is published under `/run/ostrya/` only after successful
root transition. A registry outcome or historical success record does not prove
which Deployment is currently running. Next-boot selection is also separate and
belongs to the external Boot Manager integration.

## State-owned /etc and /var

Every Deployment belongs to exactly one State. That State owns the only
persistent `var/` and `etc/` used by its Deployments. Bootup does not look for
a Deployment-specific upper and does not copy configuration from a source
Deployment.

The selected image's `/usr/etc` is the OverlayFS lower; the State's `etc/`
is the upper; the State's `.etc-work/` is the workdir. The same State's
`var/` is attached as runtime `/var`. See
[State Configuration and Persistent Data](etc-and-var.md).

## No implicit fallback

If the selected Deployment cannot be resolved or validated, the attempt fails.
Bootup must not select the newest/previous Deployment, another Deployment
sharing the Commit, another State, or reinterpret a Commit checksum as a
Deployment ID. Choosing another entry is a separate boot attempt.

## Security and failures

Privileged early-boot metadata requires safe path construction, traversal
rejection, explicit symlink policy, suitable ownership/permission checks,
bounded parsing, schema compatibility rules, and a defined integrity policy.

Distinguish missing/duplicate selector, missing Deployment, unreadable or
malformed metadata, unsupported schema, ID mismatch, invalid State reference,
unregistered Deployment, ownership mismatch, missing Commit, missing State
`etc/` or `var/`, unusable workdir, and unsafe paths.

## Open questions

Deployment ID syntax; exact paths; `deploy.toml` and `deployments.toml`
schemas; State ownership proof; runtime status record and failure publication;
and safe recovery from stale `.etc-work/` state.
