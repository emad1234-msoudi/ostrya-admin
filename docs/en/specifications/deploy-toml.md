# Deployment Metadata Format: deploy.toml {#deploy-toml-specification}

## Status and scope

**Status: Draft specification.** The filename `deploy.toml` is an
owner-confirmed architectural choice. The semantic content below follows
confirmed architecture decisions; exact key names, table layout, types, version
field, and compatibility rules are not yet ratified.

This document defines the role and validation boundary of Deployment metadata.
It does not redefine Ostrya Commit objects or repository metadata.

## File identity and encoding

Each Deployment has one metadata file named `deploy.toml` in its Deployment
directory.

The file format is TOML. A conforming parser must accept a valid UTF-8 TOML
document and reject malformed syntax, duplicate/conflicting definitions, and
invalid values according to the selected TOML version and project schema.

The project must pin a TOML specification version and a schema version before
implementation. TOML syntax version and Ostrya Deployment metadata schema
version are separate concepts.

Reference: [TOML v1.0.0 specification](https://toml.io/en/v1.0.0).

## Semantic information

The metadata must provide, directly or through an explicitly specified and
validated relation, enough information to establish:

- the unique Deployment ID;
- the owning State identity or an equivalent unambiguous State binding;
- the referenced Ostrya Commit identity;
- OS identity information derived from the selected Commit's `os-release` data;
- kernel metadata needed by administrative inspection and boot-artifact
  compatibility checks;
- Deployment-specific settings that are part of the published contract.

The Deployment ID is not the Commit checksum. Multiple Deployment IDs may refer
to the same Commit.

OS information is descriptive metadata. It must not override the repository
Commit identity or substitute for validating content. Kernel metadata is not
proof that a Kernel or Initramfs artifact is valid; artifact validation is performed against
the actual artifact.

## Required validation

A reader must validate metadata before using it to resolve a Deployment. At
minimum, validation must establish:

1. valid UTF-8 and valid TOML syntax;
2. a supported schema version;
3. presence and types of required fields;
4. agreement between embedded Deployment ID, selected ID, and directory
   identity;
5. agreement between State binding and the containing State;
6. canonical Commit identity as defined by Ostrya;
7. structurally valid required OS and kernel metadata;
8. safe path resolution and traversal protection;
9. an explicit policy for unknown fields.

Malformed, ambiguous, unsupported, or identity-mismatched metadata is a fatal
Deployment-resolution error. Bootup must not guess missing values from directory
names or silently select another Deployment.

## Mutability and ownership

Ostrya-admin is the writer and lifecycle owner of `deploy.toml`. Ostrya-bootup
reads and validates it during boot and must not rewrite it as part of normal
root assembly.

The file is not mutable runtime status storage. A field such as `booted = true`
cannot be authoritative evidence of the currently booted Deployment. The
owning State's separate `deployments.toml` records durable Deployment
outcomes; current Booted identity is runtime evidence under `/run/ostrya/`.
The XBOOTLDR per-Sysroot `deployment.toml` is a distinct boot-resource
inventory and must not be confused with either file.

Metadata updates must be published atomically according to the storage and
transaction contract. Readers must observe either the prior complete version or
the new complete version, never a partial document.

## Illustrative shape — non-normative

The following is only a conceptual grouping of information. It is not a
validated schema, and its keys and table names must not be implemented as a
compatibility promise.

~~~toml
# Illustrative only — not the finalized schema.
[deployment]
# unique deployment identity and State binding

[content]
# Ostrya Commit reference

[os]
# selected os-release identity fields

[kernel]
# kernel release and architecture metadata

[settings]
# explicitly supported Deployment settings
~~~

Boot-artifact references may be stored in this file or in a separate
administrative manifest. The project has not selected that representation.
Whichever representation is chosen must preserve independent Kernel Artifact and
Initramfs Artifact layers and allow artifacts to be shared between Deployments.

## Publication and recovery

The writer must build metadata in a staging location, validate the complete
result, and publish it as one transaction step. The final temporary naming,
fsync sequence, rename behavior, directory durability, and transaction journal
are defined by the Storage Layout and Lock Protocol specifications and remain
TBD until those contracts are ratified.

Recovery must distinguish an unpublished staging file, a published valid file,
and corrupt or partially migrated metadata. It must not reinterpret an invalid
file as a new Deployment.

## Versioning and compatibility

The schema must include an explicit version identifier before the first stable
release. A reader must reject unsupported major versions. Unknown-key policy,
additive minor changes, migration, and downgrade compatibility remain TBD.

Schema migration must not change Deployment identity or silently change the
Commit reference.

## Open items

- Exact TOML schema, key names, tables, types, and required/optional status.
- Schema versioning and unknown-key policy.
- Whether State identity is explicit or derived from a validated parent.
- Canonical Commit checksum serialization and accepted algorithms.
- Exact `os-release` fields and kernel metadata fields.
- Location of conventional Kernel and Initramfs artifact references.
- Atomic publication, fsync, and interrupted-update recovery.
- Metadata integrity/authenticity policy.
