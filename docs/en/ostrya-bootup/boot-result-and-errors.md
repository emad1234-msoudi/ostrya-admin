# Boot Result, Success Boundary, and Errors {#ostrya-bootup-boot-result-errors}

## Boot success

Under the current project decision, boot success occurs when all required
root-assembly operations have completed and the root transition to the selected
Composefs root has succeeded.

The boundary includes Deployment/State resolution, Commit/image resolution,
Composefs mount and validation, State var attachment, State etc overlay using
State .etc-work, runtime/API mount preparation, Physical Storage visibility
through the intended runtime path, and root transition.

It excludes successful startup of every service, graphical login, network
connectivity, application health, and general post-boot system health.

## Deployment selection terms

| Term               | Meaning                                                                                                                        | Owner                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| Booted Deployment  | Deployment from which the current system was assembled.                                                                        | Runtime detection / Ostrya-admin contract |
| Default Deployment | Deployment selected by ordinary next-boot policy.                                                                              | Boot-selection integration / Ostrya-admin |
| Durable outcome    | Prepared/not-yet-successful, successfully booted, or incomplete after an identifiable attempt; recorded in State `deployments.toml`. | State registry contract; exact writer/handoff open |
| Durable outcome    | Ready/not-yet-booted, successfully booted/used, or incomplete after a failed boot attempt; stored in State `deployments.toml`. | State registry / Admin-Bootup contract    |

Bootup consumes the identity selected for this attempt. Current Booted identity
is published at runtime under `/run/ostrya/`; durable outcomes belong to the
State registry. The exact registry schema, writer, and Admin/Bootup handoff
remain open under OQ-035. See the shared [Terminology and Status
Model](../architecture/terminology.md#terminology-status).

## Error principles and domains

Fail closed for invalid selected metadata/content; preserve the original phase
and cause; never silently choose another Deployment/Commit; do not weaken
integrity checks; and distinguish bootup failure from later userspace service
failure.

Stable error categories should cover:

| Domain              | Representative conditions                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------ |
| Boot input          | Missing, malformed, duplicated, or contradictory parameters.                               |
| Storage             | No/ambiguous match, unavailable device, unsupported filesystem, mount failure.             |
| Deployment metadata | Missing/invalid file, unsupported schema, ID or State mismatch.                            |
| Repository          | Repository open failure, unsupported format, Ostrya API failure.                           |
| Commit/image        | Missing reference, unavailable backing content, identity mismatch.                         |
| Integrity           | Digest, fs-verity, signature, or other required verification failure.                      |
| Composefs           | Unsupported feature, invalid image, or mount failure.                                      |
| State data          | State var missing, invalid, or unable to attach.                                           |
| etc overlay         | Missing upper/workdir, cross-filesystem upper/work, concurrent workdir use, mount failure. |
| Runtime mounts      | Required /run, /dev, /proc, or /sys setup failure.                                         |
| Root transition     | Missing init, mount visibility failure, or handoff failure.                                |

Exact Rust error enums, identifiers, messages, and logging API belong to the
public API and Boot Error specifications.

## Recovery ownership

Ostrya-bootup detects and reports failure; it does not select another
Deployment. The external Boot Manager may offer another entry. Ostrya-admin
maintains retained Deployments and administrative rollback state. Automatic
fallback must be explicitly defined by Boot Manager integration or separate
project policy.

Visor is a possible future candidate, not a selected or proven-compatible Boot
Manager. Its documented OSTree deployment behavior must not be assumed to apply
to Ostrya's Composefs model without an integration test.

## Diagnostics and attempt outcomes

Where safe, diagnostics include selected Deployment ID, State identity, boot
phase, error category, underlying filesystem/Ostrya error, and whether root
assembly or root transition completed. Do not persist secrets or signing
material.

/run is the natural early-boot runtime log location. Persistent failure records
need a separate policy and must not make success ambiguous.

An attempt may be In progress, Failed before successful transition, or Succeeded
after root transition. Any eventual durable outcome update must be atomic and
bound to the exact Deployment and boot attempt; stale records must not be
mistaken for current evidence. This document does not prescribe which component
performs that update.

## Open questions

Exact error enum/codes; log persistence; State registry outcome schema and
writer/handoff (OQ-035); boot-attempt correlation with the selected Boot Manager;
automatic retry policy; and diagnostics after unsuccessful transition.
