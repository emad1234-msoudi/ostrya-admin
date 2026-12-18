# Deployment and State Resolution {#ostrya-bootup-deployment-resolution}

## Purpose and selection source

Deployment resolution converts the identity selected by the external boot chain
into validated metadata and storage references for root assembly. A Deployment
is independently identified, belongs to one State, and references one Ostrya
Commit. Its ID is not the Commit checksum; several Deployments may reference the
same Commit.

The illustrative kernel parameter is:

~~~text
rd.ostrya.deployment=<deployment-id>
~~~

Its grammar, escaping, duplicate handling, length limit, and versioning belong
to the Boot Contract specification. Bootup consumes the selected ID; it does not
implement menu selection, Default policy, rollback ordering, or automatic
fallback.

## Resolution procedure

The resolver requires validated Physical Storage, selected Deployment ID,
State/Deployment metadata roots, deploy.toml, and local repository context.

1. Validate exactly one usable Deployment ID.
2. Locate metadata using the approved ID-to-path mapping.
3. Read deploy.toml without modifying it.
4. Parse the supported schema version.
5. Verify metadata ID matches the requested ID.
6. Resolve the owning State and verify membership.
7. Read the referenced Commit identity.
8. Resolve State `etc/`, `var/`, and `.etc-work/` locations.
9. Pass validated references to image resolution and root assembly.

Directory name alone is not proof of identity. Metadata and path identity must
agree. Exact paths are owned by the Storage Layout specification.

## Metadata validation

deploy.toml is the metadata source; its schema belongs to the deploy-toml
specification. Bootup validates syntax/schema version, Deployment ID, State
identity and membership, Commit identity/format, required OS identity fields,
and any image/repository references needed by boot invariants. Informational
fields must not become mandatory without reason. Bootup must not infer missing
data from untrusted directory names.

## State and etc resolution

Every Deployment belongs to exactly one State. The State owns one persistent
`var/` and one persistent `etc/` upper shared by its Deployments; neither is
per-Deployment or shared between States. After validating State membership,
Bootup resolves that State's `var/`, `etc/`, `.etc-work/`, and
`deployments.toml` registry.

The selected Composefs image supplies `/usr/etc` as the lower configuration
tree. The owning State's `etc/` is the OverlayFS upper and its `.etc-work/` is
the workdir. All Deployments in that State use the same upper. Deployment
creation does not copy or fork configuration from a source Deployment. Switching
or rolling back changes Root/Commit and the image lower, but preserves the
State's current `etc/` and `var/`.

The State upper and workdir must satisfy the same-filesystem and
single-active-mount constraints in [etc and var Preparation](etc-and-var.md).

## No implicit fallback

If the selected Deployment cannot be resolved or validated, the attempt fails.
Bootup must not select the newest/previous Deployment, another Deployment
sharing the Commit, another State, or reinterpret a Commit checksum as a
Deployment ID. Choosing another entry is a separate attempt.

## Boot states

- **Booted** — Deployment from which the current system was assembled.
- **Default** — Deployment selected by ordinary next-boot policy.
- **Pending Deployment** — a Deployment designated by a pending or
  test-activation policy. Its exact semantics remain unresolved; Bootup consumes
  the selected identity and does not implement that policy. See
  [Terminology](../architecture/terminology.md#terminology-status).

Bootup resolves the selected identity; it does not decide these policies.
Persistence and success/failure semantics belong to the State registry contract.
The exact `deployments.toml` schema, reader/validation semantics, writer, and
Admin/Bootup handoff remain open under OQ-035; this document does not prescribe
a registry read/write sequence.

## Security and failures

Privileged early-boot metadata requires safe path construction, traversal
rejection, explicit symlink policy, suitable ownership/permission checks,
bounded parsing, schema compatibility rules, and a defined integrity policy. No
signature format is prescribed here.

Distinguish missing/duplicate selector, missing Deployment, unreadable or
malformed metadata, unsupported schema, ID mismatch, invalid State reference,
ownership mismatch, missing Commit, missing State etc upper or .workdir, and
unsafe paths.

## Open questions

Deployment ID syntax; exact paths; deploy.toml schema and integrity; State
ownership proof; State etc-upper path; and safe recovery from stale .etc-work
state.
