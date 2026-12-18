# Failure Injection and Recovery Scenarios {#failure-scenarios}

## Purpose

This catalogue defines failures the implementation and recovery protocol must
tolerate. A failure is safely handled only when protected boot paths and
referenced data remain intact and the resulting Sysroot is inspectable.

## XBOOTLDR and multi-installation failure cases

The following cases are required additions to the original failure matrix:

- **Shared XBOOTLDR collision:** two Sysroots publish entries with the same
  case-insensitive filename. The second publication must fail before replacing
  the first entry or artifact.
- **Foreign namespace deletion attempt:** GC for one Sysroot encounters another
  Sysroot UUID namespace. It must preserve that namespace and all entries not
  positively owned by the caller.
- **Detached XBOOTLDR:** an offline transaction stages artifacts on Physical
  Storage while `boot/` is unmounted. Recovery must not mistake the underlying
  mount-point directory for the actual boot filesystem.
- **Crash before BLS publication:** staged/published artifacts and inventory may
  remain, but no final BLS entry is visible. Recovery may clean or resume only
  after validating transaction ownership.
- **Crash after inventory update but before BLS publication:** the inventory
  conservatively protects artifacts even though the entry is not yet visible.
- **Crash after BLS publication:** recovery validates the final entry,
  inventory, and exact artifact bytes before marking the transaction committed.
- **Required BootStore unavailable during GC:** GC fails closed for affected
  resources; it must not infer that entries absent from one copy are dead.
- **Stale BootStore copy:** GC computes the union of references across the
  required set and retains anything present in a valid store until repair.
- **VFAT write or sync failure:** publication does not advance to BLS
  visibility; the journal remains recoverable and no artifact is declared
  published unless target bytes and required synchronization succeeded.

These are test requirements, not claims that fault-injection tests have run.

## Failure catalogue

Table: Failure injection matrix {#failure-matrix}

| ID       | Injection point                                              | Required safety outcome                                     | Recovery expectation                                               |
| -------- | ------------------------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------------ |
| FAIL-001 | Power loss during Sysroot initialization                     | No falsely valid initialized marker                         | Reopen and classify partial layout; explicit repair or safe resume |
| FAIL-002 | Process exits during State creation                          | Partial State is not treated as complete                    | Detect staged State; resume or remove only after reference checks  |
| FAIL-003 | Repository pull fails                                        | Existing Booted and next-boot Deployments unchanged         | Report transfer phase; leave content to Ostrya maintenance         |
| FAIL-004 | Commit verification fails                                    | Untrusted Commit is not used                                | Preserve previous selection; report trust failure                  |
| FAIL-005 | Composefs image resolution fails                             | Candidate is not marked Prepared                            | Keep existing valid boot path                                      |
| FAIL-006 | State deployments.toml publication fails                     | Incomplete registry state is not exposed as valid           | Recover registry publication; preserve existing State data         |
| FAIL-007 | OverlayFS rejects the State upper/workdir and selected lower | Root transition does not complete                           | Preserve State data; report unsupported feature/filesystem         |
| FAIL-008 | Kernel or initramfs build/validation fails                   | No final artifact reference to incomplete bytes             | Remove staging output only when unreferenced                       |
| FAIL-009 | Artifact publication interrupted                             | BLS cannot reference incomplete artifact                    | Reconcile names and durable transaction record                     |
| FAIL-010 | BLS entry write fails                                        | Existing valid selection remains usable                     | Recover old/new entry publication deterministically                |
| FAIL-011 | Activation interrupted before selection publication          | Previous next-boot target remains authoritative             | Abort or resume without changing Booted identity                   |
| FAIL-012 | Activation interrupted after publication                     | Neither target's required resources are collected           | Journal determines authoritative selection; reconcile idempotently |
| FAIL-013 | GC races with Deployment preparation                         | Candidate resources remain protected                        | Transaction roots or lock prevent reclamation                      |
| FAIL-014 | GC races with bootup                                         | Selected Deployment remains available through root assembly | Boot lease or equivalent protection handoff                        |
| FAIL-015 | State .etc-work is already mounted                           | Second overlay cannot use or clear it                       | Exclusive State-level mount ownership; report busy                 |
| FAIL-016 | Physical Storage becomes read-only or returns I/O error      | No false success or unsafe partial publication              | Preserve journal and report durability failure                     |
| FAIL-017 | Lock holder process crashes                                  | Lock release does not imply transaction completion          | Inspect durable journal before mutation or GC                      |
| FAIL-018 | Unknown deploy.toml schema version                           | Metadata is not guessed or partially interpreted            | Reject with unsupported-schema diagnostic                          |
| FAIL-019 | BLS entry references missing artifact                        | Entry is not silently treated as valid                      | Preserve evidence; classify and repair under explicit policy       |
| FAIL-020 | Bootup cannot resolve selected Deployment                    | No implicit fallback to another Deployment                  | Boot failure includes phase and cause                              |
| FAIL-021 | Bootup fails before root transition                          | Candidate is not recorded as Booted                         | Preserve prior selection; external recovery policy applies         |
| FAIL-022 | Power loss during Deployment/State deletion                  | Protected shared resources are not deleted                  | Resume from durable state after revalidation                       |
| FAIL-023 | Ostrya prune begins without Admin roots                      | Required repository data survives                           | Establish roots before prune; otherwise do not prune               |
| FAIL-024 | Corrupt transaction journal                                  | Uncertain resources are conservatively retained             | Require repair/operator intervention; no speculative cleanup       |

## Mandatory failure properties

1. **No false publication:** incomplete data is never advertised as Prepared,
   Default, or bootable.
2. **No implicit fallback:** Bootup does not select another Deployment after
   selected-Deployment validation fails.
3. **No unsafe reclamation:** uncertain, shared, mounted, or transaction-held
   resources are retained.
4. **No false boot success:** success is emitted only after root transition.
5. **Idempotent recovery:** repeating recovery does not worsen the state and
   converges when evidence is sufficient.
6. **Preserve diagnostics:** recovery does not erase evidence needed to explain
   an interrupted operation.

## Crash-point methodology

Every multi-resource operation must be tested with forced termination or VM
power cut after each durable mutation and before/after its publication point.
Tests must include ext4 and Btrfs, with documented mount options and storage
emulation. A process kill alone is not a substitute for power-loss testing.

The exact crash matrix depends on the final transaction journal and publication
protocol. Those mechanisms remain implementation blockers, not assumed features.
