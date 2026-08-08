# Framework-Matrix registry JSONL foundation design

**Status:** user-approved design

**Date:** 2026-08-08

**Delivery slice:** Slice 2 — generic registry schemas and JSONL validation

**Prerequisite:** Slice 1 at merge commit `d60b2e8cd52735e75e26541e2612be752d638572`

**Canonical program design:** `docs/superpowers/specs/2026-08-08-framework-matrix-full-scope-design.md`

**Dependency roadmap:** `docs/superpowers/plans/2026-08-08-framework-matrix-full-scope-rollout-roadmap.md`

**Design work-unit receipt:** `registry/contract-receipts/slice-2-registry-jsonl-design-9fb27f42b3844703870cfd91d76b8e19.json`

## 1. Outcome

Slice 2 establishes the machine-readable contract layer used by every later
candidate campaign. It provides strict schemas for ten JSONL record types and
one standalone snapshot record, plus one read-only Windows/PowerShell
validator that checks syntax, schema conformance, identity, ownership, and
cross-record references.

The slice does not fetch a candidate release, populate production registry
data, extract components, close a behavior graph, generate reports, or make an
adoption decision.

## 2. Core-contract binding

This design affects `CC-02`, `CC-03`, `CC-05`, `CC-06`, `CC-08`, `CC-09`,
`CC-10`, `CC-11`, `CC-12`, `CC-13`, and `CC-15`.

Expected evidence is:

- this approved Slice 2 design;
- a self-review with no placeholders, contradictions, ambiguity, or scope
  drift;
- a targeted diff review limited to this design and its receipt.

The validated core-contract index currently lists zero research-dependency
registries. No prerequisite research dependency blocks this design.

## 3. Scope

### 3.1 In scope

- ten strict JSONL record schemas;
- one strict standalone snapshot schema;
- a single public read-only validator entry point;
- a small internal functional PowerShell module;
- deterministic two-phase schema and semantic validation;
- stable failure codes and line-numbered JSONL failures;
- a minimal real-filesystem integration fixture;
- positive, negative, boundary, security, and regression tests;
- Windows and PowerShell as the only dynamically qualified runtime.

### 3.2 Out of scope

- candidate release resolution, checkout, archive download, or package fetch;
- production candidate registry rows;
- file census generation;
- component extraction or relation closure;
- evidence locator existence and content-hash verification;
- dependency-cycle analysis;
- report or dossier generation;
- Linux, macOS, WSL, VM, container, or non-Codex live-host execution;
- external libraries, global installation, credentials, or networked runtime;
- changes to scorecards, benchmark runs, historical evidence, adoption
  records, candidate sources, or published outputs.

## 4. Architectural decisions

### 4.1 Candidate identity and snapshot are separate

`registry/candidates.jsonl` is the canonical campaign-level candidate index.
It stores stable candidate identity and a reference to the current snapshot.
Each candidate's `snapshot.json` is the only canonical source for release,
commit, package, platform, and freeze metadata. Release facts are not copied
into the global candidate record.

This produces eleven schemas:

1. `schemas/candidate-record.schema.json`
2. `schemas/candidate-snapshot.schema.json`
3. `schemas/file-record.schema.json`
4. `schemas/technology-record.schema.json`
5. `schemas/software-dependency-record.schema.json`
6. `schemas/ecosystem-record.schema.json`
7. `schemas/component-record.schema.json`
8. `schemas/relation-record.schema.json`
9. `schemas/evidence-record.schema.json`
10. `schemas/research-dependency-record.schema.json`
11. `schemas/contract-mapping.schema.json`

The ten JSONL types are candidate plus the nine candidate-local record types.
The snapshot schema validates one JSON object rather than a JSONL stream.

### 4.2 Self-contained schemas

Every schema is a complete draft-07 document. Every root and nested object
uses `additionalProperties: false`. Common envelope declarations are repeated
inside each schema so that every file remains independently validatable.

The validator module and common contract tests centrally enforce identical
names, types, and constraints for `schema_version`, contract binding,
`record_id`, `candidate_id`, `evidence_ids`, `provenance`, and
`last_validation`. The `$schema` and `record_type` constants and the `status`
enum are intentionally record-type-specific. The implementation does not
depend on external `$ref` or `allOf` composition whose draft-07 property
evaluation would weaken or conflict with strict additional-property
rejection.

### 4.3 One public entry point and one internal module

The public interface is:

```powershell
& .\research\scripts\validate-registry.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -RegistryRoot .\registry
```

Both parameters are mandatory. The script has no mode flag and no default
path. It performs public-boundary checks and delegates pure validation work to
`research/modules/registry-validation.psm1`.

The module contains small single-purpose functions for:

- safe path resolution and reparse-point walking;
- bounded UTF-8/LF JSON and JSONL reading;
- per-record schema validation;
- normalized record projection;
- campaign-wide identity indexing;
- ownership validation;
- typed reference validation;
- deterministic result formatting.

The set of supported record types and their schema paths is an explicit
read-only mapping in code. Slice 2 does not introduce a second declarative
manifest language.

### 4.4 Two-phase validation

Phase one reads recognized files in ordinal path order and records in physical
line order. Each record must parse and satisfy its schema before a normalized
projection enters the campaign index. All IDs are collected before reference
resolution, so forward references are valid and file order has no semantic
meaning.

Phase two checks contract binding, candidate and snapshot ownership, typed
references, cross-snapshot exceptions, and composite-key uniqueness. The
validator stops on the first failure in deterministic order.

## 5. Canonical registry layout

Slice 2 recognizes this structure:

```text
registry/
  candidates.jsonl
  contract-receipts/
  candidates/
    {candidate_id}/
      snapshot.json
      files.jsonl
      technologies.jsonl
      software-dependencies.jsonl
      ecosystem.jsonl
      components.jsonl
      relations.jsonl
      evidence.jsonl
      research-dependencies.jsonl
      contract-mapping.jsonl
```

`contract-receipts/` remains under the Slice 1 contract and is excluded from
the registry-record scan. Each candidate record selects its candidate
directory and snapshot. A later delivery slice may add a recognized
cross-candidate surface only by changing the contract, validator, and tests
together.

The validator requires `candidates.jsonl`. A `DISCOVERED` candidate may exist
without a snapshot or candidate directory. Every later lifecycle state selects
one candidate directory and snapshot. The validator checks every present,
recognized candidate-local file but does not require record files belonging to
later slices to exist early. Unknown JSON or JSONL files inside a candidate
registry directory fail validation. A zero-byte JSONL file represents zero
records and is valid; an explicit blank line in a non-empty JSONL stream is an
invalid record.

## 6. Naming, identity, hash, and path rules

Repository-authored field names use `snake_case`. Uppercase enum values are
used for lifecycle, evidence, execution, coverage, severity, and verdict
states. Lowercase enum values are retained for relation types, terminal
reference states, and origin surfaces already fixed by the program design.

Every record has a lowercase stable `record_id` matching
`^[a-z0-9][a-z0-9._:-]{0,199}$`. Candidate IDs are lowercase kebab-case. A
`record_id` is unique across every record type and file in the campaign. Stable
nested `finding_id` values share the same campaign identity namespace and may
not collide with records or other findings.

For candidate records, `record_id` equals `candidate_id`. For snapshot
records, `record_id` equals `snapshot_id`. These equality constraints are
semantic checks because draft-07 does not compare sibling values.

Every SHA-256 is exactly 64 lowercase hexadecimal characters. The schema
checks the shape; semantic checks compare contract hashes with the validated
core-contract and compare reference-bound hashes when the relevant slice owns
that evidence.

A repository-relative path:

- is non-empty and uses `/` separators;
- is not rooted, drive-qualified, UNC, or device-qualified;
- contains no empty, `.` or `..` segment;
- contains no backslash, NUL, or control character;
- resolves beneath the declared workspace root;
- does not traverse a reparse point in any existing path segment.

Candidate snapshot paths must exist because the validator reads them. Slice 2
checks evidence paths for safety but does not require the evidence target to
exist or match a content hash; that belongs to the later evidence-locator
gate. External source URLs must be absolute HTTPS URLs.

## 7. Common record envelope

All eleven schemas require:

- `$schema`;
- `schema_version`;
- `contract_version`;
- `contract_sha256`;
- `record_type`;
- `record_id`;
- `candidate_id`;
- `status`;
- `evidence_ids`;
- `provenance`;
- `last_validation`.

`schema_version` is exactly `1.0.0` in this slice. Contract version and hash
must equal the current validated core-contract. Every snapshot-owned record
also requires `snapshot_id`. The campaign-level candidate record instead
requires `current_snapshot_id` and `snapshot_path`; these fields are nullable
only while its status is `DISCOVERED`.

`evidence_ids` is a unique array of stable IDs. It may be empty when the
record's lifecycle legitimately precedes evidence collection; completion
gates in later slices determine when evidence is mandatory.

The shared `status` field is the record type's primary state and is not
duplicated under a second name:

- candidate and snapshot use candidate lifecycle status;
- file and contract mapping use coverage status;
- technology, software dependency, ecosystem, and component use their
  lifecycle status;
- relation uses `RESOLVED` or `BROKEN`;
- evidence uses evidence level;
- research dependency uses research-dependency status.

Execution status, target terminal state, verdict, severity, and deep-audit
state remain separate fields because they answer different questions.

### 7.1 Provenance

`provenance` is a closed object with:

- `origin`: `UPSTREAM_REPOSITORY`, `RELEASE_PACKAGE`, `GENERATED_RUNTIME`,
  `EXTERNAL_PRIMARY`, `EXTERNAL_SECONDARY`, or
  `FRAMEWORK_MATRIX_DERIVED`;
- `locator_type`: `REPOSITORY_PATH`, `URL`, `COMMAND`, or `RECORD_SET`;
- `locator`: a bounded non-empty string interpreted according to
  `locator_type`;
- `captured_at`: an RFC 3339 date-time;
- `source_record_ids`: a unique array of source IDs.

Repository-path locators use the safe relative-path contract. URL locators use
HTTPS. Commands are sanitized evidence strings and are never executed by the
validator. A derived record uses `RECORD_SET` and at least one source record.

### 7.2 Last validation metadata

`last_validation` is a closed object with:

- `status`: `NOT_RUN` or `PASSED`;
- `validator_version`: `null` for `NOT_RUN`, otherwise a semantic version;
- `validated_at`: `null` for `NOT_RUN`, otherwise an RFC 3339 date-time.

The tuple must be internally consistent. The registry validator is read-only
and does not update this object. A stored `PASSED` value reports a prior run;
the current process result is always the authoritative validation outcome.
Failed input is rejected and is not published as a canonical record.

## 8. Record contracts

### 8.1 Candidate

The candidate record adds `display_name`, `owner`, `repository_url`,
`homepage_url`, `documentation_url`, `license`, `copyright`,
`current_snapshot_id`, and `snapshot_path`. A nullable homepage or
documentation URL requires an evidence-backed research dependency or accepted
gap in the candidate campaign.

Allowed lifecycle states are `DISCOVERED`, `PINNED`, `INVENTORIED`, `MAPPED`,
`STATIC_VERIFIED`, `RUNTIME_VERIFIED`, `REVIEWED`, `COMPLETE`, `BLOCKED`, and
`INCOMPLETE`. `DISCOVERED` requires null current-snapshot fields. Every later
state requires both fields to be non-null and to resolve to the same owned
snapshot.

### 8.2 Candidate snapshot

The snapshot record adds:

- release version, tag, date, HTTPS URL, and a false prerelease marker;
- full 40-character lowercase commit SHA and default branch;
- freeze time, snapshot ID, and deterministic snapshot SHA-256;
- package entries with name, ecosystem, registry URL, version, and package
  URL;
- declared platforms, hosts, and runtimes;
- separate Windows, PowerShell, and Codex execution-scope entries;
- upstream freshness check time, source URL, observed stable version, and
  frozen-release match result.

Its lifecycle starts at `PINNED` and then uses `INVENTORIED`, `MAPPED`,
`STATIC_VERIFIED`, `RUNTIME_VERIFIED`, `REVIEWED`, `COMPLETE`, `BLOCKED`, or
`INCOMPLETE`. A non-matching freshness result does not silently move the frozen
release; it requires explicit handling in a later campaign slice.

### 8.3 File

The file record adds path, name, extension, MIME, origin surface, byte size,
SHA-256, encoding, BOM, newline, symlink and executable state, language or
format, generated/vendored/binary/asset/lockfile flags, functional role,
behavior relevance, scope layer, component IDs, license, and coverage.

Origin surface is `repository`, `release_package`, or `generated_runtime`.
Scope layer is `GLOBAL`, `PROJECT`, `SESSION`, or `LOCAL`. Coverage status is
`UNCLASSIFIED`, `CLASSIFIED`, `ANALYZED`, `NOT_APPLICABLE`, or `BLOCKED`.

### 8.4 Technology

The technology record identifies one of: programming language, scripting
language, shell, runtime, compiler, interpreter, package manager, build tool,
test tool, lint tool, formatting tool, schema language, or configuration
language. It records minimum, recommended, and locked versions; version
sources; conflicts; documentation drift; Windows compatibility; evidence
level; and execution status.

### 8.5 Software dependency

The software-dependency record adds package name, ecosystem, declared
constraint, resolved version, dependency scope, directness, dependency chain,
used function, license, platform condition, lifecycle scripts,
deprecation/compatibility risk, and a closed deep-analysis decision with
required flag, reason, and status.

Dependency scope is `runtime`, `dev`, `build`, `optional`, or `peer`.
Directness is `DIRECT` or `TRANSITIVE`.

### 8.6 Ecosystem

The ecosystem record adds name, type, owner, source URL, available version,
release tag, commit SHA, ownership class, core relationship, install and
invocation relationship, supported hosts and platforms, license, trust state,
availability, deep-audit decision, and related record IDs.

Ownership class is `FIRST_PARTY`, `COMMUNITY`, or `THIRD_PARTY`. Core
relationship is `BUNDLED`, `REQUIRED`, or `OPTIONAL`. Availability is
`AVAILABLE`, `MOVED`, `DEPRECATED`, or `BROKEN`.

Technology, software-dependency, and ecosystem lifecycle status is one of
`DISCOVERED`, `INVENTORIED`, `STATIC_VERIFIED`, `RUNTIME_VERIFIED`, `REVIEWED`,
`COMPLETE`, `BLOCKED`, or `INCOMPLETE`. Lifecycle, evidence, execution, and
coverage fields remain separate.

### 8.7 Component

The component type enum covers:

- CLI or executable entry point;
- command or script;
- plugin, extension, or module;
- adapter or host integration;
- hook, trigger, or event handler;
- skill or capability;
- agent, sub-agent, role, or persona;
- prompt, instruction, or operational document;
- workflow, step, gate, or control loop;
- template or scaffold;
- generator or renderer;
- installer, initializer, updater, migrator, recovery, or uninstaller;
- config, policy, or precedence resolver;
- schema, manifest, or registry;
- state store, cache, journal, or memory;
- API, MCP, or tool interface;
- test, fixture, or oracle;
- CI/CD, release, or automation;
- reference index or generated artefact.

The record captures purpose, user benefit, activation, preconditions, input
and output contracts, postconditions, decision rules, read and write scope,
side effects, states and transitions, termination, agent/role/tool/authority
boundaries, configuration and precedence, callers and callees, artifact
operations, success/failure/blocked/cancellation behavior,
retry/timeout/rollback/idempotency, recovery, security boundaries,
observability, test references, performance and context/token impact,
limitations, contract-mapping IDs, and evidence IDs.

Component lifecycle is `IDENTIFIED`, `ANALYZED`, `STATIC_VERIFIED`,
`RUNTIME_VERIFIED`, `REVIEWED`, `COMPLETE`, `BLOCKED`, or `INCOMPLETE`.

### 8.8 Relation

A relation is a directed edge with source record, target record when resolved,
relation type, condition, cardinality, runtime meaning, target terminal state,
cross-snapshot marker, cross-snapshot reason, unresolved locator when broken,
and evidence.

Relation type is one of `contains`, `imports`, `calls`, `invokes`, `triggers`,
`subscribes`, `delegates`, `reads`, `writes`, `deletes`, `generates`,
`validates`, `checks`, `configures`, `installs`, `updates`, `migrates`,
`references`, `depends_on`, `blocks`, `supersedes`, `compatible_with`, or
`conflicts_with`.

Target terminal state is `internal`, `generated`, `direct_dependency`,
`transitive_dependency`, `external_normative`, `external_informational`, or
`broken`.

### 8.9 Evidence

The evidence record adds an exact claim, evidence type, source
locator, execution observation, reproducibility, contradicting evidence IDs,
and explicit scope and security limitations.

Its shared `status` is the evidence level: `DECLARED`, `IMPLEMENTED`,
`TESTED_UPSTREAM`, `REPRODUCED`,
`INFERRED`, `UNKNOWN`, or `CONTRADICTED`. Evidence type is `SOURCE_CODE`,
`CONFIGURATION`, `UPSTREAM_TEST`, `LOCAL_RUNTIME`, `DOCUMENTATION`,
`RELEASE_METADATA`, `PACKAGE_METADATA`, `ISSUE`, `PULL_REQUEST`, `HISTORY`, or
`DERIVED_ANALYSIS`.

The source locator can contain a commit SHA, safe path, one-based inclusive
line range, or HTTPS release/PR/issue/documentation URL. At least one locator
must be present.

Execution observation contains status, sanitized command and environment,
platform, PowerShell and Codex versions, exit code, sanitized stdout/stderr
locator or bounded excerpt and hash, combined output hash, and a not-run reason
when applicable. Execution status is `NOT_RUN`, `DECLARED_ONLY`,
`OUT_OF_RUNTIME_SCOPE`, `NOT_RUN_HOST_OUT_OF_SCOPE`, `NOT_APPLICABLE`, or
`REPRODUCED`.

`REPRODUCED` is valid only for an actual Windows/PowerShell/Codex execution.
An upstream test may support `TESTED_UPSTREAM` but cannot imply `REPRODUCED`.

### 8.10 Research dependency

The research-dependency record adds dependency type, affected component IDs,
affected `CC-*` IDs, dependency IDs, blocked record IDs, severity, priority,
risk, missing evidence, owner role, resolution condition, and next executable
step.

Dependency type is `MISSING_EVIDENCE`, `BROKEN_REFERENCE`, `CONTRADICTION`,
`RUNTIME_BLOCKER`, `TOOLING_BLOCKER`, `SCOPE_LIMIT`, or
`HUMAN_DECISION_REQUIRED`. Status is `OPEN`, `BLOCKED`, `RESOLVED`,
`ACCEPTED_GAP`, or `OUT_OF_SCOPE`. Severity is `CRITICAL`, `HIGH`, `MEDIUM`, or
`LOW`; priority is an integer from 1, highest, through 5, lowest. Owner role is
`RESEARCHER`, `REVIEWER`, `SECURITY_REVIEWER`, `USER`, or `TOOLING_OWNER`.

### 8.11 Contract mapping

The contract-mapping record represents one candidate × snapshot × component ×
core-contract-dimension tuple. It adds component ID, dimension ID, evidence
IDs, research-dependency IDs, positive solutions, anti-patterns, known
limitations, and verdict.

Coverage status is `COVERED`, `PARTIAL`, `GAP`, `NOT_APPLICABLE`, or
`ACCEPTED_GAP`. Verdict is `POSITIVE`, `MIXED`, `NEGATIVE`, `UNKNOWN`, or
`NOT_APPLICABLE`.

Every positive solution, anti-pattern, and limitation is a closed finding
object with a stable `finding_id`, exact statement, and evidence IDs. Findings
are observations, not automatic `CHOSEN` or `ADOPTED` decisions. The mapping
record is the canonical owner of these findings; component records reference
their mapping records instead of copying findings.

## 9. Reference and ownership rules

- Every `candidate_id` resolves to one candidate record.
- A candidate directory name equals its records' `candidate_id`.
- Every `snapshot_id` resolves to one snapshot owned by the same candidate.
- For every candidate beyond `DISCOVERED`, `current_snapshot_id` and
  `snapshot_path` resolve to the same snapshot.
- `evidence_ids` target evidence records.
- `component_ids` target component records.
- Software dependency chains target software-dependency records.
- Research dependency `depends_on_ids` target research-dependency records;
  blocked records and dimensions use separate typed fields.
- Contract mappings target existing components, evidence, research
  dependencies, and one dimension from the validated core-contract.
- A candidate × snapshot × component × dimension tuple is unique.
- Relation source and target types are validated.
- A missing relation target is allowed only for terminal state `broken`, with
  an unresolved locator and evidence.
- Normal functional references remain inside one candidate and snapshot.
- Cross-snapshot relations require an explicit marker, reason, and evidence,
  and are restricted to `supersedes`, `compatible_with`, and
  `conflicts_with`.
- Provenance source IDs may cross between indexed snapshots only when
  explicitly marked as historical source tracking. A historical source that
  is not present in the current campaign uses a commit/path or HTTPS locator
  instead of a dangling record ID.
- Forward references are allowed; dangling references are not.

Dependency-cycle reporting is deliberately deferred. Slice 2 validates target
existence, target type, and ownership without interpreting later workflow or
dependency graph semantics.

## 10. Error, security, and resource contract

Success emits exactly one controlled line:

```regex
^REGISTRY_VALID: candidates=[0-9]+; snapshots=[0-9]+; records=[0-9]+; references=[0-9]+$
```

Failure emits one stable boundary message:

```regex
^REGISTRY_VALIDATION_FAILURE: [A-Z_]+; path=[^;]+; line=[1-9][0-9]*; [^\r\n]+$
```

Path and line are included only after they have passed the safe reporting
contract. Input-path failures do not echo an untrusted path. Raw record data,
raw nested-validator output, and version-dependent `Test-Json` diagnostics are
not replayed.

The initial stable code set is:

- `INPUT_MISSING`
- `PATH_INVALID`
- `PATH_REPARSE_POINT`
- `UNEXPECTED_REGISTRY_FILE`
- `ENCODING_INVALID`
- `JSONL_EMPTY_RECORD`
- `JSON_PARSE_INVALID`
- `SCHEMA_INVALID`
- `CONTRACT_VALIDATION_FAILED`
- `CONTRACT_BINDING_MISMATCH`
- `DUPLICATE_RECORD_ID`
- `CANDIDATE_UNKNOWN`
- `CANDIDATE_OWNERSHIP_MISMATCH`
- `SNAPSHOT_UNKNOWN`
- `SNAPSHOT_OWNERSHIP_MISMATCH`
- `REFERENCE_UNKNOWN`
- `REFERENCE_TYPE_INVALID`
- `CROSS_SNAPSHOT_REFERENCE_INVALID`
- `CONTRACT_MAPPING_DUPLICATE`
- `STATUS_INCONSISTENT`
- `RESOURCE_LIMIT_EXCEEDED`
- `UNEXPECTED_ERROR`

The validator treats repository files, schemas, records, external locators,
and nested tool output as untrusted data. It performs no network access,
credential access, global installation, Git mutation, registry mutation, or
command execution from record content.

The core validator runs in an isolated PowerShell child process after its full
path has passed workspace and reparse checks. Its streams are discarded. A
launch failure or nonzero exit becomes the static
`CONTRACT_VALIDATION_FAILED` registry-layer error.

JSON and JSONL must be UTF-8 without BOM, use LF, and contain no comments or
trailing commas. One record is limited to 1 MiB and one JSONL file to 256 MiB.
The reader does not load a complete JSONL file at once. Only normalized fields
required by semantic validation remain in the linear-memory campaign index.

Dynamic claims from this slice apply to Windows and the locally verified
PowerShell `7.6.4` runtime. No other platform or PowerShell version receives a
`REPRODUCED` claim from these tests.

## 11. Testing strategy

The tests use real repository-local schemas and real files, not mocks. One
committed valid fixture contains two candidates and two snapshots, covers all
eleven schemas, uses a forward reference, contains same-snapshot references,
and includes one permitted comparative cross-snapshot relation.

Each negative test creates an ownership-checked GUID workspace, changes only
the intended fixture fact, invokes the public validator, asserts the exact
failure code and safe location, and removes only its known temporary path.

Required negative coverage includes:

- malformed JSON and an explicit blank JSONL row;
- duplicate IDs across different record types;
- unknown and wrong-type references;
- candidate and snapshot ownership mismatches;
- a mismatched candidate snapshot pointer;
- an illegal cross-snapshot reference;
- absolute, UNC, drive-qualified, backslash, and traversal paths;
- a reparse-point path;
- extra root and nested properties;
- invalid lifecycle, evidence, execution, and coverage statuses;
- uppercase and wrong-length SHA-256 values;
- core-contract version and hash mismatches;
- an unexpected registry file;
- BOM, CRLF, comments, and trailing commas;
- record and file resource-limit violations;
- suppression of partial-success and untrusted diagnostic output.

The file-size boundary test uses file metadata and a bounded sparse fixture;
it does not allocate or parse 256 MiB of content. All tests assert no fixture,
child-process, marker, or reparse residue.

## 12. Definition of Done

Slice 2 is complete only when:

1. all eleven schemas are valid standalone draft-07 documents;
2. invariant envelope constraints are identical across the schemas, while
   `$schema`, `record_type`, and `status` retain their documented
   record-type-specific constraints;
3. the valid multi-record fixture passes through the public entry point;
4. every required negative case fails with its stable code and safe line
   location;
5. the validator is read-only, deterministic, path-confined, and
   reparse-safe;
6. all changed PowerShell scripts and modules parse successfully;
7. focused Slice 2 tests and direct positive/negative smoke checks pass;
8. all Slice 1 focused suites and applicable repository regressions pass;
9. no temporary filesystem or process residue remains;
10. `git diff --check` passes;
11. the diff contains only authorized Slice 2 schema, validator, module, test,
    fixture, receipt, spec, and plan paths;
12. historical scorecards, benchmark runs, evidence, adoption records,
    candidate sources, and outputs remain unchanged;
13. targeted security review and independent final code review report no
    Critical or Important finding.

## 13. Primary risks and controls

| Risk | Control |
|---|---|
| Common envelope drifts between schemas | One shared contract test checks all eleven schemas |
| Validation depends on filesystem order | Ordinal path order and physical line order |
| Raw PowerShell diagnostics vary or leak content | Static registry-layer errors suppress nested output |
| A full-file load exhausts memory | Streaming JSONL reader, compact index, and explicit limits |
| Later slices cannot validate partial registry state | Validate every present recognized file; completeness belongs to later coverage gates |
| Lifecycle and evidence claims are conflated | Separate lifecycle, evidence, execution, and coverage fields |
| Windows path behavior masks unsafe input | Forward-slash canonical paths plus containment and reparse tests |
| A stored validation claim becomes stale | Current read-only validator result overrides record metadata |

## 14. Documentation-source decision

Context7 and external documentation are not required for this design because
it specifies repository-internal contracts and follows the already tested
Slice 1 `Test-Json` pattern. Implementation must verify behavior against the
local PowerShell runtime and repository tests rather than copying external
examples.
