# Framework-Matrix Registry JSONL Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build eleven strict registry schemas and one deterministic, read-only PowerShell validator that rejects malformed, unsafe, duplicate, wrongly owned, or dangling candidate records before later research slices consume them.

**Architecture:** Keep every draft-07 schema self-contained and route known registry files through one explicit contract map. A thin public script performs the bootstrap trust checks, invokes the current core-contract validator in an isolated child process, and imports one internal functional module. The module streams bounded JSONL records into a compact campaign index, then performs a deterministic second pass for contract binding, ownership, typed references, and cross-snapshot rules.

**Tech Stack:** Windows, PowerShell `7.6.4`, JSON Schema draft-07, `Test-Json`, JSON/JSONL, .NET file streams and strict UTF-8 decoding, Git, repository-local tooling only.

## Global Constraints

- Canonical Slice 2 design: `docs/superpowers/specs/2026-08-08-registry-jsonl-foundation-design.md`.
- Canonical program design: `docs/superpowers/specs/2026-08-08-framework-matrix-full-scope-design.md`.
- Program roadmap: `docs/superpowers/plans/2026-08-08-framework-matrix-full-scope-rollout-roadmap.md`.
- Plan work-unit receipt: `registry/contract-receipts/slice-2-registry-jsonl-plan-c05fc1e5c3654d18b97449546db7c74c.json`.
- Base commit for the slice is `871bfef5ead323d32b4c05a5e37e4ad9cb9d86cd` on `dev-registry-jsonl-foundation`.
- Every implementation task begins with a fresh work-state preflight, current core-contract validation, dependency-registry inspection, and a new unique task receipt.
- A failed gate, a new critical research dependency, a branch/HEAD mismatch, or unexpected dirty path stops the task before edits.
- Registry schema version is exactly `1.0.0`; current contract version is exactly `1.0.0`; current contract SHA-256 is `713932c78d3ca010f22985bc5d0d035c1ae1cfa65c07b4a533819a77a2df5fe4`.
- Repository-authored fields use `snake_case`; lifecycle, evidence, execution, coverage, severity, and verdict enums use uppercase values; relation types, terminal reference states, and origin surfaces retain the lowercase values fixed by the design.
- Every root and nested object uses `additionalProperties: false`.
- Every schema is standalone draft-07; add no external `$ref`, shared-schema generator, schema manifest language, or third-party package.
- Invariant envelope constraints are identical for `schema_version`, `contract_version`, `contract_sha256`, `record_id`, `candidate_id`, `evidence_ids`, `provenance`, and `last_validation`. `$schema`, `record_type`, and `status` are intentionally record-type-specific.
- Every SHA-256 is 64 lowercase hexadecimal characters; every full Git commit is 40 lowercase hexadecimal characters.
- Canonical record paths use `/`, remain workspace-relative, contain no empty, `.` or `..` segment, and reject rooted, drive, UNC, device, backslash, control-character, workspace-escape, and reparse traversal.
- JSON and JSONL are UTF-8 without BOM, LF-only, comment-free, and trailing-comma-free.
- One JSON/JSONL record is limited to `1,048,576` bytes. One JSONL file is limited to `268,435,456` bytes.
- The validator is read-only and performs no network, credential, global installation, production, Git, registry-write, or record-command execution.
- Dynamic evidence applies only to Windows and the tested PowerShell `7.6.4` runtime. Do not infer another platform or version as `REPRODUCED`.
- Preserve every existing scorecard, benchmark run, historical evidence, adoption record, candidate source, output, and archive file byte-for-byte.
- `AGENTS.md`, `contracts/CORE-CONTRACT.md`, `contracts/core-contract.schema.json`, and `contracts/core-contract-index.json` are read-only in this slice.
- Context7 is not used: the implementation is repository-internal and must be proven against the local PowerShell runtime and existing project tests.
- Stage, commit, push, pull request, merge, rebase, and branch changes require explicit user authorization. Commit commands below are execution stop points, not advance authorization.

---

## File Structure and Ownership

| File | Responsibility |
|---|---|
| `schemas/candidate-record.schema.json` | Campaign-level candidate identity and current-snapshot pointer |
| `schemas/candidate-snapshot.schema.json` | Pinned release, commit, package, platform, and freeze facts |
| `schemas/file-record.schema.json` | Repository/release/generated file census facts |
| `schemas/technology-record.schema.json` | Language, runtime, shell, tool, and version facts |
| `schemas/software-dependency-record.schema.json` | Direct/transitive package and deep-analysis facts |
| `schemas/ecosystem-record.schema.json` | Plugin/module/integration ecosystem facts |
| `schemas/component-record.schema.json` | Functional and operational component contract |
| `schemas/relation-record.schema.json` | Typed directed relation edge contract |
| `schemas/evidence-record.schema.json` | Claim, locator, execution, and reproducibility facts |
| `schemas/research-dependency-record.schema.json` | Evidence gap and blocker contract |
| `schemas/contract-mapping.schema.json` | Component × `CC-*` coverage and finding contract |
| `research/modules/registry-validation.psm1` | Internal bounded reader, record projection, indexes, ownership, and reference checks |
| `research/scripts/validate-registry.ps1` | Public bootstrap boundary and stable process output |
| `research/tests/test-registry-schemas.ps1` | Standalone schema, strict-object, envelope, and enum contracts |
| `research/tests/test-registry-validation.ps1` | Public-entry integration, ownership, reference, path, security, and resource tests |
| `research/fixtures/registry-validation/valid/registry/**` | Two-candidate, two-snapshot, nineteen-record canonical fixture |
| `registry/contract-receipts/{generated_work_unit_id}.json` | One unique durable receipt per implementation task |

No production `registry/candidates.jsonl` or `registry/candidates/{candidate_id}/` data is created in Slice 2.

## Public Interface

```powershell
& .\research\scripts\validate-registry.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -RegistryRoot .\research\fixtures\registry-validation\valid\registry
```

Exact positive output for the committed fixture:

```text
REGISTRY_VALID: candidates=2; snapshots=2; records=19; references=19
```

Every failure is one nonzero process result whose only public diagnostic matches:

```regex
^REGISTRY_VALIDATION_FAILURE: [A-Z_]+; path=[^;]+; line=[1-9][0-9]*; [^\r\n]+$
```

Input-boundary failures use the static safe location `path=not-available; line=1`. JSON document failures use line `1`; JSONL failures use the physical one-based record line.

## Exact Record Type Map

| Registry path | Mode | `record_type` | Schema |
|---|---|---|---|
| `candidates.jsonl` | JSONL | `candidate` | `schemas/candidate-record.schema.json` |
| `candidates/{candidate_id}/snapshot.json` | JSON | `candidate_snapshot` | `schemas/candidate-snapshot.schema.json` |
| `candidates/{candidate_id}/files.jsonl` | JSONL | `file` | `schemas/file-record.schema.json` |
| `candidates/{candidate_id}/technologies.jsonl` | JSONL | `technology` | `schemas/technology-record.schema.json` |
| `candidates/{candidate_id}/software-dependencies.jsonl` | JSONL | `software_dependency` | `schemas/software-dependency-record.schema.json` |
| `candidates/{candidate_id}/ecosystem.jsonl` | JSONL | `ecosystem` | `schemas/ecosystem-record.schema.json` |
| `candidates/{candidate_id}/components.jsonl` | JSONL | `component` | `schemas/component-record.schema.json` |
| `candidates/{candidate_id}/relations.jsonl` | JSONL | `relation` | `schemas/relation-record.schema.json` |
| `candidates/{candidate_id}/evidence.jsonl` | JSONL | `evidence` | `schemas/evidence-record.schema.json` |
| `candidates/{candidate_id}/research-dependencies.jsonl` | JSONL | `research_dependency` | `schemas/research-dependency-record.schema.json` |
| `candidates/{candidate_id}/contract-mapping.jsonl` | JSONL | `contract_mapping` | `schemas/contract-mapping.schema.json` |

Every record stores its schema path as a repository-root-relative string such as `schemas/file-record.schema.json`; fixture depth never changes this value.

## Exact Common Envelope

Every schema repeats these required invariant properties:

```json
{
  "schema_version": { "const": "1.0.0" },
  "contract_version": { "const": "1.0.0" },
  "contract_sha256": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
  "record_id": { "type": "string", "pattern": "^[a-z0-9][a-z0-9._:-]{0,199}$" },
  "candidate_id": { "type": "string", "minLength": 1, "maxLength": 100, "pattern": "^[a-z0-9]+(?:-[a-z0-9]+)*$" },
  "evidence_ids": {
    "type": "array",
    "maxItems": 1000,
    "uniqueItems": true,
    "items": { "type": "string", "pattern": "^[a-z0-9][a-z0-9._:-]{0,199}$" }
  }
}
```

Every schema repeats this closed provenance object:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["origin", "locator_type", "locator", "captured_at", "source_record_ids"],
  "properties": {
    "origin": { "enum": ["UPSTREAM_REPOSITORY", "RELEASE_PACKAGE", "GENERATED_RUNTIME", "EXTERNAL_PRIMARY", "EXTERNAL_SECONDARY", "FRAMEWORK_MATRIX_DERIVED"] },
    "locator_type": { "enum": ["REPOSITORY_PATH", "URL", "COMMAND", "RECORD_SET"] },
    "locator": { "type": "string", "minLength": 1, "maxLength": 2000 },
    "captured_at": { "type": "string", "format": "date-time" },
    "source_record_ids": {
      "type": "array",
      "maxItems": 1000,
      "uniqueItems": true,
      "items": { "type": "string", "pattern": "^[a-z0-9][a-z0-9._:-]{0,199}$" }
    }
  }
}
```

Every schema repeats this closed validation object:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["status", "validator_version", "validated_at"],
  "properties": {
    "status": { "enum": ["NOT_RUN", "PASSED"] },
    "validator_version": { "type": ["string", "null"], "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" },
    "validated_at": { "type": ["string", "null"], "format": "date-time" }
  },
  "allOf": [
    {
      "if": { "properties": { "status": { "const": "NOT_RUN" } } },
      "then": { "properties": { "validator_version": { "type": "null" }, "validated_at": { "type": "null" } } }
    },
    {
      "if": { "properties": { "status": { "const": "PASSED" } } },
      "then": { "properties": { "validator_version": { "type": "string" }, "validated_at": { "type": "string", "format": "date-time" } } }
    }
  ]
}
```

---

### Task 1: Candidate identity and snapshot schemas

**Files:**

- Create: `schemas/candidate-record.schema.json`
- Create: `schemas/candidate-snapshot.schema.json`
- Create: `research/tests/test-registry-schemas.ps1`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Consumes: exact common envelope above, current core-contract version/hash, draft-07 `Test-Json` behavior.
- Produces: `candidate` and `candidate_snapshot` records used by every later task.
- Candidate records may omit a snapshot only through the explicit `DISCOVERED` null tuple. Snapshot records start at `PINNED`.

- [ ] **Step 1: Create and validate the Task 1 work-unit receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-1-candidate-schemas-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-02,CC-05,CC-06,CC-09,CC-10,CC-12,CC-13,CC-15 `
  -ExpectedEvidence candidate-schema,snapshot-schema,schema-red-green `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: core and receipt validators emit their single success lines. Inspect every dependency registry from the validated index before continuing; the current expected count is zero.

- [ ] **Step 2: Write the failing standalone-schema test.**

Create `research/tests/test-registry-schemas.ps1` with mandatory `WorkspaceRoot`, `$ErrorActionPreference = 'Stop'`, and these helpers:

```powershell
function Assert-True([bool]$Condition, [string]$Message) {
    if (-not $Condition) { throw "TEST_FAILURE: $Message" }
}

function Get-CanonicalJson([object]$Value) {
    return ($Value | ConvertTo-Json -Depth 100 -Compress)
}

function Assert-ClosedObjects([object]$Node, [string]$Location) {
    if ($null -eq $Node) { return }
    if ($Node -is [System.Collections.IEnumerable] -and $Node -isnot [string] -and $Node -isnot [pscustomobject]) {
        $position = 0
        foreach ($item in $Node) {
            Assert-ClosedObjects $item "$Location[$position]"
            $position++
        }
        return
    }
    if ($Node -isnot [pscustomobject]) { return }
    if ($Node.PSObject.Properties.Name -contains 'type' -and $Node.type -ceq 'object') {
        Assert-True ($Node.PSObject.Properties.Name -contains 'additionalProperties') "$Location must declare additionalProperties."
        Assert-True ($Node.additionalProperties -eq $false) "$Location must reject additional properties."
    }
    foreach ($property in $Node.PSObject.Properties) {
        Assert-ClosedObjects $property.Value "$Location.$($property.Name)"
    }
}
```

Load `candidate-record.schema.json` and `candidate-snapshot.schema.json`. Assert valid JSON, draft-07 `$schema`, exact `$id`, root closure, recursive nested closure, exact root required fields, the invariant-property JSON equality from the plan, and type-specific `$schema`, `record_type`, and `status` constraints. End with `REGISTRY_SCHEMA_TESTS: 2/2 PASS`.

- [ ] **Step 3: Run the focused test and preserve RED.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: nonzero `TEST_FAILURE` because `schemas/candidate-record.schema.json` is missing.

- [ ] **Step 4: Implement the candidate schema.**

Use `$id` `urn:framework-matrix:schema:candidate-record:1.0.0`, record `$schema` const `schemas/candidate-record.schema.json`, `record_type` const `candidate`, and this exact status enum:

```json
["DISCOVERED", "PINNED", "INVENTORIED", "MAPPED", "STATIC_VERIFIED", "RUNTIME_VERIFIED", "REVIEWED", "COMPLETE", "BLOCKED", "INCOMPLETE"]
```

Require the common envelope plus:

```json
["display_name", "owner", "repository_url", "homepage_url", "documentation_url", "license", "copyright", "current_snapshot_id", "snapshot_path"]
```

Use bounded HTTPS URI strings for repository/homepage/documentation URLs, allowing `null` only for homepage/documentation. Use bounded strings for identity, license, and copyright. Define `current_snapshot_id` as ID-or-null and `snapshot_path` as a bounded string-or-null. Add draft-07 `if`/`then`/`else`: `DISCOVERED` requires both current-snapshot fields to be null; every other state requires both to be strings.

- [ ] **Step 5: Run the test and preserve the second RED.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: nonzero `TEST_FAILURE` because `schemas/candidate-snapshot.schema.json` is missing.

- [ ] **Step 6: Implement the snapshot schema.**

Use `$id` `urn:framework-matrix:schema:candidate-snapshot:1.0.0`, record `$schema` const `schemas/candidate-snapshot.schema.json`, `record_type` const `candidate_snapshot`, and snapshot status enum:

```json
["PINNED", "INVENTORIED", "MAPPED", "STATIC_VERIFIED", "RUNTIME_VERIFIED", "REVIEWED", "COMPLETE", "BLOCKED", "INCOMPLETE"]
```

Require `snapshot_id`, `release`, `commit_sha`, `default_branch`, `frozen_at`, `snapshot_sha256`, `packages`, `declared_platforms`, `declared_hosts`, `declared_runtimes`, `runtime_scope`, and `upstream_freshness`. Use these closed nested contracts:

```text
release: version, tag, released_at, url, prerelease=false
package item: name, ecosystem, registry_url, version, package_url
runtime_scope: windows, powershell, codex
runtime_scope entry: status, version, evidence_ids
upstream_freshness: checked_at, source_url, latest_stable_version, matches_frozen_release
```

`snapshot_id` uses the stable-ID pattern; `commit_sha` uses `^[a-f0-9]{40}$`; `snapshot_sha256` uses the SHA-256 pattern. Runtime status uses `NOT_RUN`, `DECLARED_ONLY`, `OUT_OF_RUNTIME_SCOPE`, `NOT_RUN_HOST_OUT_OF_SCOPE`, `NOT_APPLICABLE`, or `REPRODUCED`. Arrays of platforms, hosts, and runtimes are unique bounded strings.

- [ ] **Step 7: Run the schema suite and verify GREEN.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: `REGISTRY_SCHEMA_TESTS: 2/2 PASS`.

- [ ] **Step 8: Review scope, then stop for commit authorization.**

```powershell
git diff --check
git diff --name-only
git diff -- schemas/candidate-record.schema.json schemas/candidate-snapshot.schema.json research/tests/test-registry-schemas.ps1 $receiptPath
```

Expected scope: two schemas, the focused test, and this task's unique receipt. After explicit authorization:

```powershell
git add -- schemas/candidate-record.schema.json schemas/candidate-snapshot.schema.json research/tests/test-registry-schemas.ps1 $receiptPath
git commit -m "feat: add candidate registry schemas"
```

---

### Task 2: Census schemas

**Files:**

- Create: `schemas/file-record.schema.json`
- Create: `schemas/technology-record.schema.json`
- Create: `schemas/software-dependency-record.schema.json`
- Create: `schemas/ecosystem-record.schema.json`
- Modify: `research/tests/test-registry-schemas.ps1`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Consumes: Task 1 envelope test and candidate/snapshot ownership fields.
- Produces: four snapshot-owned census record types for Slice 3.
- All four require `snapshot_id` with the stable-ID pattern.

- [ ] **Step 1: Run preflight and create the Task 2 receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-2-census-schemas-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-02,CC-05,CC-06,CC-09,CC-10,CC-12,CC-13,CC-14,CC-15 `
  -ExpectedEvidence file-schema,technology-schema,software-dependency-schema,ecosystem-schema `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: fresh intended branch/HEAD, all dependency registries read, and one valid Task 2 receipt.

- [ ] **Step 2: Expand the schema test before creating schemas.**

Add the four exact schema/type pairs to the test's ordered contract list:

```powershell
[ordered]@{
    'schemas/file-record.schema.json' = 'file'
    'schemas/technology-record.schema.json' = 'technology'
    'schemas/software-dependency-record.schema.json' = 'software_dependency'
    'schemas/ecosystem-record.schema.json' = 'ecosystem'
}
```

Require the invariant envelope comparison for all six schemas and change the exact terminal output to `REGISTRY_SCHEMA_TESTS: 6/6 PASS`.

- [ ] **Step 3: Run the test and preserve RED.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: nonzero missing `file-record.schema.json` failure.

- [ ] **Step 4: Create the file schema.**

Require the common envelope, `snapshot_id`, and these exact fields:

```json
["path", "name", "extension", "mime_type", "origin_surface", "size_bytes", "sha256", "encoding", "bom", "newline", "is_symlink", "is_executable", "language_or_format", "classification", "functional_role", "behavior_relevant", "scope_layer", "component_ids", "license"]
```

Use status `UNCLASSIFIED`, `CLASSIFIED`, `ANALYZED`, `NOT_APPLICABLE`, or `BLOCKED`; origin `repository`, `release_package`, or `generated_runtime`; scope `GLOBAL`, `PROJECT`, `SESSION`, or `LOCAL`. `classification` is closed and requires Boolean `generated`, `vendored`, `binary`, `asset`, and `lockfile`. `size_bytes` is a nonnegative integer. `component_ids` is a unique stable-ID array.

- [ ] **Step 5: Create the technology schema.**

Require `snapshot_id`, `technology_kind`, `name`, `role`, `minimum_version`, `recommended_version`, `locked_version`, `version_source_record_ids`, `version_conflicts`, `documentation_drift`, `windows_compatibility`, `evidence_level`, and `execution_status`.

Technology kind is:

```json
["PROGRAMMING_LANGUAGE", "SCRIPTING_LANGUAGE", "SHELL", "RUNTIME", "COMPILER", "INTERPRETER", "PACKAGE_MANAGER", "BUILD_TOOL", "TEST_TOOL", "LINT_TOOL", "FORMATTING_TOOL", "SCHEMA_LANGUAGE", "CONFIGURATION_LANGUAGE"]
```

Lifecycle status is `DISCOVERED`, `INVENTORIED`, `STATIC_VERIFIED`, `RUNTIME_VERIFIED`, `REVIEWED`, `COMPLETE`, `BLOCKED`, or `INCOMPLETE`. Version fields are bounded string-or-null; source IDs are unique stable IDs; conflicts and drift are bounded string arrays. Evidence is exactly `DECLARED`, `IMPLEMENTED`, `TESTED_UPSTREAM`, `REPRODUCED`, `INFERRED`, `UNKNOWN`, or `CONTRADICTED`. Execution is exactly `NOT_RUN`, `DECLARED_ONLY`, `OUT_OF_RUNTIME_SCOPE`, `NOT_RUN_HOST_OUT_OF_SCOPE`, `NOT_APPLICABLE`, or `REPRODUCED`.

- [ ] **Step 6: Create the software-dependency schema.**

Require `snapshot_id`, `package_name`, `ecosystem`, `declared_constraint`, `resolved_version`, `dependency_scope`, `directness`, `dependency_chain_ids`, `used_function`, `license`, `platform_condition`, `lifecycle_scripts`, `deprecation_risk`, `compatibility_risk`, and `deep_analysis`.

Dependency scope is `runtime`, `dev`, `build`, `optional`, or `peer`; directness is `DIRECT` or `TRANSITIVE`. `deep_analysis` is closed and requires Boolean `required`, bounded `reason`, and status `NOT_STARTED`, `IN_PROGRESS`, `COMPLETE`, `BLOCKED`, or `OUT_OF_SCOPE`.

- [ ] **Step 7: Create the ecosystem schema.**

Require `snapshot_id`, `name`, `ecosystem_type`, `owner`, `source_url`, `version`, `release_tag`, `commit_sha`, `ownership_class`, `core_relationship`, `install_relationship`, `invocation_relationship`, `supported_hosts`, `supported_platforms`, `license`, `trust_status`, `availability`, `deep_audit`, and `related_record_ids`.

Ownership is `FIRST_PARTY`, `COMMUNITY`, or `THIRD_PARTY`; core relationship is `BUNDLED`, `REQUIRED`, or `OPTIONAL`; availability is `AVAILABLE`, `MOVED`, `DEPRECATED`, or `BROKEN`. Commit SHA is lowercase 40-hex or null. `deep_audit` uses the same closed status contract as software dependencies.

- [ ] **Step 8: Run the schema suite and verify GREEN.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: `REGISTRY_SCHEMA_TESTS: 6/6 PASS`.

- [ ] **Step 9: Review scope, then stop for commit authorization.**

Expected scope is the four schemas, the schema test, and Task 2 receipt. After authorization:

```powershell
git add -- schemas/file-record.schema.json schemas/technology-record.schema.json schemas/software-dependency-record.schema.json schemas/ecosystem-record.schema.json research/tests/test-registry-schemas.ps1 $receiptPath
git commit -m "feat: add census registry schemas"
```

---

### Task 3: Component, relation, evidence, dependency, and mapping schemas

**Files:**

- Create: `schemas/component-record.schema.json`
- Create: `schemas/relation-record.schema.json`
- Create: `schemas/evidence-record.schema.json`
- Create: `schemas/research-dependency-record.schema.json`
- Create: `schemas/contract-mapping.schema.json`
- Modify: `research/tests/test-registry-schemas.ps1`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Consumes: Tasks 1–2 common envelope and ID constraints.
- Produces: the five behavior/evidence contracts consumed by the semantic validator.
- Finding IDs are stable IDs and share the campaign-wide identity namespace with record IDs.

- [ ] **Step 1: Run preflight and create the Task 3 receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-3-behavior-schemas-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-01,CC-02,CC-03,CC-04,CC-05,CC-06,CC-07,CC-08,CC-09,CC-10,CC-11,CC-12,CC-13,CC-14,CC-15 `
  -ExpectedEvidence component-schema,relation-schema,evidence-schema,research-dependency-schema,contract-mapping-schema `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: fresh intended branch/HEAD, all dependency registries read, and one valid Task 3 receipt.

- [ ] **Step 2: Expand the schema test to all eleven contracts.**

Add the exact file/type pairs `component`, `relation`, `evidence`, `research_dependency`, and `contract_mapping`. Assert all eleven invariant envelopes, all recursive object closures, exact type-specific status enums, lowercase hash patterns, and the exact terminal line `REGISTRY_SCHEMA_TESTS: 11/11 PASS`.

- [ ] **Step 3: Run the test and preserve RED.**

Expected: nonzero missing `component-record.schema.json` failure.

- [ ] **Step 4: Create the component schema.**

Require `snapshot_id`, `component_type`, `purpose`, `user_benefit`, `activation`, `preconditions`, `input_contract`, `output_contract`, `postconditions`, `decision_rules`, `read_scope`, `write_scope`, `side_effects`, `states`, `transitions`, `termination_conditions`, `agent_roles`, `tool_ids`, `authority_boundaries`, `config_sources`, `precedence_rules`, `caller_component_ids`, `callee_component_ids`, `artifact_operations`, `behavior`, `failure_handling`, `security_boundaries`, `observability`, `test_file_ids`, `performance`, `contract_dimension_ids`, `contract_mapping_ids`, and `limitations`.

Use these exact nineteen component classes:

```json
["CLI_ENTRY_POINT", "COMMAND_SCRIPT", "PLUGIN_EXTENSION_MODULE", "ADAPTER_HOST_INTEGRATION", "HOOK_TRIGGER_EVENT_HANDLER", "SKILL_CAPABILITY", "AGENT_ROLE_PERSONA", "PROMPT_INSTRUCTION_OPERATIONAL_DOCUMENT", "WORKFLOW_STEP_GATE_CONTROL_LOOP", "TEMPLATE_SCAFFOLD", "GENERATOR_RENDERER", "LIFECYCLE_MANAGER", "CONFIG_POLICY_PRECEDENCE_RESOLVER", "SCHEMA_MANIFEST_REGISTRY", "STATE_CACHE_JOURNAL_MEMORY", "API_MCP_TOOL_INTERFACE", "TEST_FIXTURE_ORACLE", "CI_CD_RELEASE_AUTOMATION", "REFERENCE_GENERATED_ARTEFACT"]
```

Close these nested objects:

```text
transition: from_state, to_state, trigger, condition
artifact_operations: generated_file_ids, read_file_ids, modified_file_ids, deleted_file_ids
behavior: success, failure, blocked, cancellation
failure_handling: retry_policy, timeout_policy, rollback_policy, idempotency, recovery
observability: logs, audit, telemetry, evidence
performance: runtime_overhead, context_impact, token_impact
```

All prose values are bounded strings or bounded unique arrays; every `*_ids` field uses stable IDs; `contract_dimension_ids` uses exactly `CC-01` through `CC-15`. Component lifecycle is `IDENTIFIED`, `ANALYZED`, `STATIC_VERIFIED`, `RUNTIME_VERIFIED`, `REVIEWED`, `COMPLETE`, `BLOCKED`, or `INCOMPLETE`.

- [ ] **Step 5: Create the relation schema.**

Require `snapshot_id`, `source_record_id`, `target_record_id`, `relation_type`, `condition`, `cardinality`, `runtime_meaning`, `target_state`, `cross_snapshot`, `cross_snapshot_reason`, and `unresolved_locator`.

Use status `RESOLVED` or `BROKEN`; cardinality `ONE_TO_ONE`, `ONE_TO_MANY`, `MANY_TO_ONE`, or `MANY_TO_MANY`; and these exact enums:

```text
relation_type: contains, imports, calls, invokes, triggers, subscribes, delegates, reads, writes, deletes, generates, validates, checks, configures, installs, updates, migrates, references, depends_on, blocks, supersedes, compatible_with, conflicts_with
target_state: internal, generated, direct_dependency, transitive_dependency, external_normative, external_informational, broken
```

Draft-07 conditionals enforce:

```text
BROKEN: target_record_id=null, target_state=broken, unresolved_locator=string, evidence_ids has at least one item
RESOLVED: target_record_id=stable ID, target_state is not broken, unresolved_locator=null
cross_snapshot=true: cross_snapshot_reason=string and evidence_ids has at least one item
cross_snapshot=false: cross_snapshot_reason=null
```

- [ ] **Step 6: Create the evidence schema.**

Require `snapshot_id`, `claim`, `evidence_type`, `source_locator`, `execution`, `reproducibility`, `contradicting_evidence_ids`, `scope_limitations`, and `security_limitations`. Shared `status` is exactly `DECLARED`, `IMPLEMENTED`, `TESTED_UPSTREAM`, `REPRODUCED`, `INFERRED`, `UNKNOWN`, or `CONTRADICTED`. Evidence type is exactly `SOURCE_CODE`, `CONFIGURATION`, `UPSTREAM_TEST`, `LOCAL_RUNTIME`, `DOCUMENTATION`, `RELEASE_METADATA`, `PACKAGE_METADATA`, `ISSUE`, `PULL_REQUEST`, `HISTORY`, or `DERIVED_ANALYSIS`. Execution status is exactly `NOT_RUN`, `DECLARED_ONLY`, `OUT_OF_RUNTIME_SCOPE`, `NOT_RUN_HOST_OUT_OF_SCOPE`, `NOT_APPLICABLE`, or `REPRODUCED`.

Close `source_locator` with nullable `commit_sha`, `path`, `line_start`, `line_end`, and `url`, plus `anyOf` requiring at least one non-null locator. Close `execution` with `status`, `command`, `environment`, `platform`, `powershell_version`, `codex_version`, `exit_code`, `stdout`, `stderr`, `output_sha256`, and `not_run_reason`. Model environment as an array of closed `{name,value}` items. Model stdout/stderr as nullable closed `{locator,excerpt,sha256}` objects. Do not allow arbitrary environment properties.

- [ ] **Step 7: Create the research-dependency schema.**

Require `snapshot_id`, `dependency_type`, `affected_component_ids`, `affected_dimension_ids`, `depends_on_ids`, `blocked_record_ids`, `severity`, `priority`, `risk`, `missing_evidence`, `owner_role`, `resolution_condition`, and `next_executable_step`. Use these exact contracts:

```text
dependency_type: MISSING_EVIDENCE, BROKEN_REFERENCE, CONTRADICTION, RUNTIME_BLOCKER, TOOLING_BLOCKER, SCOPE_LIMIT, HUMAN_DECISION_REQUIRED
status: OPEN, BLOCKED, RESOLVED, ACCEPTED_GAP, OUT_OF_SCOPE
severity: CRITICAL, HIGH, MEDIUM, LOW
priority: integer 1 through 5 inclusive
owner_role: RESEARCHER, REVIEWER, SECURITY_REVIEWER, USER, TOOLING_OWNER
```

- [ ] **Step 8: Create the contract-mapping schema.**

Require `snapshot_id`, `component_id`, `dimension_id`, `research_dependency_ids`, `positive_solutions`, `anti_patterns`, `known_limitations`, and `verdict`. Shared `status` is exactly `COVERED`, `PARTIAL`, `GAP`, `NOT_APPLICABLE`, or `ACCEPTED_GAP`. Verdict is exactly `POSITIVE`, `MIXED`, `NEGATIVE`, `UNKNOWN`, or `NOT_APPLICABLE`. Each finding array item is closed and requires `finding_id`, `statement`, and unique `evidence_ids`. `dimension_id` is exactly one current `CC-*` ID.

- [ ] **Step 9: Run the schema suite and verify GREEN.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: `REGISTRY_SCHEMA_TESTS: 11/11 PASS`.

- [ ] **Step 10: Review scope, then stop for commit authorization.**

Expected scope is the five schemas, schema test, and Task 3 receipt. After authorization:

```powershell
git add -- schemas/component-record.schema.json schemas/relation-record.schema.json schemas/evidence-record.schema.json schemas/research-dependency-record.schema.json schemas/contract-mapping.schema.json research/tests/test-registry-schemas.ps1 $receiptPath
git commit -m "feat: add behavior and evidence schemas"
```

---

### Task 4: Bounded reader, fixture, and public validator boundary

**Files:**

- Create: `research/modules/registry-validation.psm1`
- Create: `research/scripts/validate-registry.ps1`
- Create: `research/tests/test-registry-validation.ps1`
- Create: `research/fixtures/registry-validation/valid/registry/candidates.jsonl`
- Create: `research/fixtures/registry-validation/valid/registry/candidates/fixture-alpha/**`
- Create: `research/fixtures/registry-validation/valid/registry/candidates/fixture-beta/**`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Public script parameters: mandatory `WorkspaceRoot` and `RegistryRoot` strings.
- Module export: `Invoke-RegistryValidation([string]$WorkspacePath, [string]$RegistryPath, [string]$ContractVersion, [string]$ContractSha256, [string[]]$DimensionIds)` returning a summary object with integer `candidate_count`, `snapshot_count`, `record_count`, and `reference_count`.
- Phase one validates and projects all records; Task 4 does not yet resolve reference targets.

- [ ] **Step 1: Run preflight and create the Task 4 receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-4-bounded-reader-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-02,CC-03,CC-05,CC-06,CC-08,CC-09,CC-10,CC-11,CC-12,CC-13,CC-15 `
  -ExpectedEvidence valid-fixture,bounded-reader,public-validator,parse-red-green `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: fresh intended branch/HEAD, all dependency registries read, and one valid Task 4 receipt.

- [ ] **Step 2: Create the exact valid fixture.**

Every fixture record uses contract hash `713932c78d3ca010f22985bc5d0d035c1ae1cfa65c07b4a533819a77a2df5fe4`, `last_validation` `{status: NOT_RUN, validator_version: null, validated_at: null}`, and a schema-valid provenance object. Use these exact record IDs and reference-bearing fields:

| Record | `record_id` | Reference-bearing fields |
|---|---|---|
| candidate alpha | `fixture-alpha` | `current_snapshot_id=snapshot:fixture-alpha:v1` |
| candidate beta | `fixture-beta` | `current_snapshot_id=snapshot:fixture-beta:v1` |
| snapshot alpha | `snapshot:fixture-alpha:v1` | none |
| snapshot beta | `snapshot:fixture-beta:v1` | none |
| file alpha | `file:fixture-alpha:cli` | `component_ids=[component:fixture-alpha:cli]` |
| technology alpha | `technology:fixture-alpha:powershell` | none |
| direct dependency alpha | `software-dependency:fixture-alpha:pwsh` | none |
| transitive dependency alpha | `software-dependency:fixture-alpha:json` | `dependency_chain_ids=[software-dependency:fixture-alpha:pwsh]` |
| ecosystem alpha | `ecosystem:fixture-alpha:plugin` | none |
| component alpha CLI | `component:fixture-alpha:cli` | callee helper, file operation, mapping ID |
| component alpha helper | `component:fixture-alpha:helper` | none |
| component beta CLI | `component:fixture-beta:cli` | none |
| same-snapshot relation | `relation:fixture-alpha:cli-helper` | source alpha CLI, target alpha helper |
| comparative relation | `relation:fixture-alpha:beta-compatible` | source alpha CLI, target beta CLI, alpha release evidence |
| alpha release evidence | `evidence:fixture-alpha:release` | none |
| alpha source evidence | `evidence:fixture-alpha:source` | none |
| beta release evidence | `evidence:fixture-beta:release` | none |
| research dependency | `research-dependency:fixture-alpha:helper-gap` | affected helper and blocked helper |
| contract mapping | `contract-mapping:fixture-alpha:cli:cc-01` | component, evidence, dependency, finding evidence, and derived provenance sources |

The component alpha CLI references helper through `callee_component_ids`, file through `artifact_operations.read_file_ids`, and the mapping through `contract_mapping_ids`. The comparative relation references `evidence:fixture-alpha:release`. The mapping references `component:fixture-alpha:cli`, `evidence:fixture-alpha:source`, and `research-dependency:fixture-alpha:helper-gap`; its single positive finding also references the source evidence; its derived provenance has only `component:fixture-alpha:cli` as a source. These choices yield exactly 19 records and 19 ID references.

Use this deterministic filler policy so fixture authors do not invent semantically irrelevant values:

```text
captured_at/released_at/frozen_at/checked_at: 2026-08-09T00:00:00Z
HTTPS URL form: https://example.invalid/{candidate_id}/{field-purpose}
fixture-alpha commit/SHA-256: 40 or 64 lowercase "a" characters as required
fixture-beta commit/SHA-256: 40 or 64 lowercase "b" characters as required
every version value: 1.0.0
every release tag: v1.0.0
required bounded prose: Fixture value.
required non-reference string arrays: ["fixture"]
required integer: 1
required Boolean: false unless the semantic table or a schema conditional requires true
optional nullable fields: null unless a schema conditional requires a string
```

Set lifecycle values deterministically: candidates and snapshots `PINNED`; file `CLASSIFIED`; technology, dependencies, and ecosystem `INVENTORIED`; components `IDENTIFIED`; relations `RESOLVED`; alpha/beta release evidence `DECLARED`; alpha source evidence `IMPLEMENTED`; research dependency `OPEN`; mapping coverage `COVERED` with verdict `POSITIVE`. Use source paths `sources/fixture-alpha/cli.ps1` where a repository path is required. Upstream provenance may use its record's deterministic HTTPS URL or repository path. Only the mapping provenance is `FRAMEWORK_MATRIX_DERIVED`/`RECORD_SET`, with the single component source stated above.

Write JSONL as one compressed object per LF-terminated line and JSON as UTF-8 without BOM with LF.

- [ ] **Step 3: Write the initial public integration test.**

Create these exact helpers:

```powershell
function Invoke-RegistryValidator([string]$WorkspacePath, [string]$RegistryPath) {
    $arguments = @(
        '-NoLogo', '-NoProfile', '-NonInteractive', '-File', $validator,
        '-WorkspaceRoot', $WorkspacePath,
        '-RegistryRoot', $RegistryPath
    )
    $output = @(& $pwshPath @arguments 2>&1)
    return [pscustomobject]@{ code = $LASTEXITCODE; output = $output }
}

function Assert-Rejected([object]$Result, [string]$Code, [string]$SafePath, [int]$Line, [string]$Message) {
    Assert-True ($Result.code -ne 0) $Message
    $joined = @($Result.output) -join ' '
    Assert-True ($joined -match "REGISTRY_VALIDATION_FAILURE: $Code;") $Message
    Assert-True ($joined -match "path=$([regex]::Escape($SafePath)); line=$Line;") $Message
}
```

Assert the fixture returns exactly one line, exactly `REGISTRY_VALID: candidates=2; snapshots=2; records=19; references=19`. Create an ownership-checked GUID copy, corrupt candidate line 1 JSON syntax, and assert `JSON_PARSE_INVALID` at `candidates.jsonl`, line 1. Insert a blank line 2 and assert `JSONL_EMPTY_RECORD` at line 2. Cleanup only a resolved `test-registry-*` path beneath `research/fixtures/registry-validation`.

- [ ] **Step 4: Run the test and preserve RED.**

```powershell
& .\research\tests\test-registry-validation.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: nonzero failure because `research/scripts/validate-registry.ps1` is missing.

- [ ] **Step 5: Implement the public bootstrap boundary.**

Mirror the proven Slice 1 boundary functions without importing untrusted code first: `Fail`, `Test-IsChildPath`, `Get-NormalizedPublicRelativePath`, `Test-IsUnsafePublicRelativePath`, `Assert-NoReparsePoint`, `Get-ConfinedWorkspacePath`, and `Invoke-CoreContractValidator`. Use one leading `./` or `.\` normalization only for the public parameter; reject repeated dot prefixes.

After validating the fixed module and core-validator paths, run the core validator in the current PowerShell executable with `-NoLogo -NoProfile -NonInteractive`, discard all child streams, import only the checked module path, load the validated core index, and call:

```powershell
$summary = Invoke-RegistryValidation `
    -WorkspacePath $workspacePath `
    -RegistryPath $registryPath `
    -ContractVersion $index.contract_version `
    -ContractSha256 $index.contract_sha256 `
    -DimensionIds @($index.dimensions)
Write-Output "REGISTRY_VALID: candidates=$($summary.candidate_count); snapshots=$($summary.snapshot_count); records=$($summary.record_count); references=$($summary.reference_count)"
```

Pass through only errors beginning `REGISTRY_VALIDATION_FAILURE:`; map every other exception to static `UNEXPECTED_ERROR`.

- [ ] **Step 6: Implement the module contract map and bounded readers.**

Export only `Invoke-RegistryValidation`. Define the fixed limits:

```powershell
$script:MaximumRecordBytes = 1048576
$script:MaximumJsonlBytes = 268435456
$script:StrictUtf8 = [System.Text.UTF8Encoding]::new($false, $true)
```

Implement these exact internal signatures:

```powershell
function Fail-Registry([string]$Code, [string]$Detail, [string]$RelativePath, [int]$LineNumber)
function Get-RegistryRecordDefinitions()
function Assert-SafeRecordPath([string]$WorkspacePath, [string]$RelativePath, [string]$ReportPath, [int]$LineNumber)
function Read-JsonDocument([string]$FullPath, [string]$RelativePath, [string]$SchemaPath)
function Read-JsonLines([string]$FullPath, [string]$RelativePath, [string]$SchemaPath)
function ConvertTo-RegistryProjection([object]$Record, [string]$RelativePath, [int]$LineNumber)
function Get-ReferenceDescriptors([object]$Record)
```

`Read-JsonLines` uses `FileStream` and a bounded per-line `MemoryStream`; rejects UTF-8 BOM bytes, byte `0x0D`, invalid UTF-8, overlong records, oversized files, explicit blank lines, invalid JSON, and schema failures before projection. It returns zero records for a zero-byte JSONL file. Suppress `Test-Json` warnings and raw diagnostics.

The projection stores only safe path, line, record type/ID, candidate/snapshot IDs, status, current snapshot fields, relation fields, mapping key inputs, finding IDs, and typed reference descriptors. It does not retain raw JSON text.

- [ ] **Step 7: Run the focused test and verify GREEN.**

```powershell
& .\research\tests\test-registry-validation.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: the exact success line is observed and the three initial assertions pass. The script ends `REGISTRY_VALIDATION_TESTS: 3/3 PASS`.

- [ ] **Step 8: Run schema regression and parse checks.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
Get-ChildItem .\research\scripts\validate-registry.ps1,.\research\modules\registry-validation.psm1 | ForEach-Object {
    $tokens = $null
    $errors = $null
    [System.Management.Automation.Language.Parser]::ParseFile($_.FullName, [ref]$tokens, [ref]$errors) | Out-Null
    if ($errors.Count -ne 0) { throw "PARSE_FAILURE: $($_.FullName)" }
}
```

Expected: `REGISTRY_SCHEMA_TESTS: 11/11 PASS` and no parse failure.

- [ ] **Step 9: Review scope, then stop for commit authorization.**

After authorization:

```powershell
git add -- research/modules/registry-validation.psm1 research/scripts/validate-registry.ps1 research/tests/test-registry-validation.ps1 research/fixtures/registry-validation/valid $receiptPath
git commit -m "feat: add bounded registry reader"
```

---

### Task 5: Campaign identity and ownership validation

**Files:**

- Modify: `research/modules/registry-validation.psm1`
- Modify: `research/tests/test-registry-validation.ps1`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Consumes: Task 4 projections and exact contract version/hash.
- Produces: campaign-wide record/finding index, candidate index, snapshot index, and ownership guarantees.
- Candidate line order is physical; candidate directory traversal is ordinal by normalized relative path.

- [ ] **Step 1: Run preflight and create the Task 5 receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-5-identity-ownership-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-03,CC-05,CC-06,CC-08,CC-09,CC-10,CC-12,CC-13,CC-15 `
  -ExpectedEvidence duplicate-id,candidate-ownership,snapshot-ownership,contract-binding `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: fresh intended branch/HEAD, all dependency registries read, and one valid Task 5 receipt.

- [ ] **Step 2: Add failing identity and ownership cases.**

Using separate GUID fixture copies, assert these exact failures:

| Mutation | Code | Safe path | Line |
|---|---|---|---:|
| second record reuses `fixture-alpha` | `DUPLICATE_RECORD_ID` | `candidates.jsonl` | 2 |
| candidate `record_id` differs from `candidate_id` | `CANDIDATE_OWNERSHIP_MISMATCH` | `candidates.jsonl` | 1 |
| alpha file declares `candidate_id=fixture-gamma` | `CANDIDATE_UNKNOWN` | `candidates/fixture-alpha/files.jsonl` | 1 |
| alpha file declares `candidate_id=fixture-beta` | `CANDIDATE_OWNERSHIP_MISMATCH` | `candidates/fixture-alpha/files.jsonl` | 1 |
| alpha file declares beta snapshot | `SNAPSHOT_OWNERSHIP_MISMATCH` | `candidates/fixture-alpha/files.jsonl` | 1 |
| alpha current snapshot ID is unknown | `SNAPSHOT_UNKNOWN` | `candidates.jsonl` | 1 |
| alpha snapshot `record_id` differs from `snapshot_id` | `SNAPSHOT_OWNERSHIP_MISMATCH` | `candidates/fixture-alpha/snapshot.json` | 1 |
| alpha `snapshot_path` points at beta | `SNAPSHOT_OWNERSHIP_MISMATCH` | `candidates.jsonl` | 1 |
| any record has zero contract hash | `CONTRACT_BINDING_MISMATCH` | mutated record path | mutated line |
| unknown JSONL appears in alpha directory | `UNEXPECTED_REGISTRY_FILE` | `candidates/fixture-alpha/unexpected.jsonl` | 1 |

Also add a positive `DISCOVERED` candidate line with null snapshot fields and no directory; assert the fixture remains valid with candidate count 3, snapshot count 2, record count 20, and reference count 19.

- [ ] **Step 3: Run the suite and preserve RED.**

Expected: the first duplicate-ID assertion fails because Task 4 only projected records.

- [ ] **Step 4: Implement deterministic indexes.**

Use ordinal dictionaries and hash sets:

```powershell
$recordIndex = [System.Collections.Generic.Dictionary[string,object]]::new([System.StringComparer]::Ordinal)
$candidateIndex = [System.Collections.Generic.Dictionary[string,object]]::new([System.StringComparer]::Ordinal)
$snapshotIndex = [System.Collections.Generic.Dictionary[string,object]]::new([System.StringComparer]::Ordinal)
$identitySet = [System.Collections.Generic.HashSet[string]]::new([System.StringComparer]::Ordinal)
```

Insert record IDs and nested finding IDs into `identitySet`; fail on the second physical location. Compare every projection's contract binding before index insertion.

- [ ] **Step 5: Implement candidate and snapshot ownership.**

Add exact internal functions:

```powershell
function Assert-CandidateOwnership([object[]]$Records, [System.Collections.Generic.Dictionary[string,object]]$CandidateIndex)
function Assert-SnapshotOwnership([object[]]$Records, [System.Collections.Generic.Dictionary[string,object]]$CandidateIndex, [System.Collections.Generic.Dictionary[string,object]]$SnapshotIndex)
function Assert-CurrentSnapshotBinding([object]$Candidate, [System.Collections.Generic.Dictionary[string,object]]$SnapshotIndex)
```

Enforce candidate record ID equality, snapshot record ID equality, candidate directory equality, candidate existence, snapshot existence, same-candidate ownership, and exact canonical snapshot path. `DISCOVERED` candidates require both pointer fields null and do not require a directory.

- [ ] **Step 6: Reject unknown registry files before reading.**

Enumerate candidate-directory `*.json` and `*.jsonl` leaves in ordinal relative-path order and compare each name with the fixed record map. Ignore non-JSON leaves because Slice 2 owns only registry record surfaces. Do not scan `registry/contract-receipts`.

- [ ] **Step 7: Run the suite and verify GREEN.**

Expected terminal output includes `REGISTRY_VALIDATION_TESTS: 14/14 PASS`; the original fixture success remains exact.

- [ ] **Step 8: Review scope, then stop for commit authorization.**

After authorization:

```powershell
git add -- research/modules/registry-validation.psm1 research/tests/test-registry-validation.ps1 $receiptPath
git commit -m "feat: validate registry identity ownership"
```

---

### Task 6: Typed references, cross-snapshot rules, and status consistency

**Files:**

- Modify: `research/modules/registry-validation.psm1`
- Modify: `research/tests/test-registry-validation.ps1`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Consumes: complete Task 5 record/finding indexes.
- Produces: forward-reference-safe type, ownership, relation, provenance, and mapping integrity.
- Cycles remain allowed and unclassified; only existence, type, scope, and composite-key uniqueness are checked.

- [ ] **Step 1: Run preflight and create the Task 6 receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-6-reference-integrity-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-02,CC-03,CC-04,CC-06,CC-08,CC-09,CC-10,CC-13,CC-15 `
  -ExpectedEvidence typed-references,forward-reference,cross-snapshot,mapping-uniqueness,status-consistency `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: fresh intended branch/HEAD, all dependency registries read, and one valid Task 6 receipt.

- [ ] **Step 2: Add failing reference cases.**

Assert:

| Mutation | Code |
|---|---|
| file references unknown component ID | `REFERENCE_UNKNOWN` |
| file `component_ids` targets evidence | `REFERENCE_TYPE_INVALID` |
| provenance source ID is unknown | `REFERENCE_UNKNOWN` |
| alpha relation targets beta with `cross_snapshot=false` | `CROSS_SNAPSHOT_REFERENCE_INVALID` |
| cross-snapshot `calls` relation | `CROSS_SNAPSHOT_REFERENCE_INVALID` |
| cross-snapshot relation has no evidence | `SCHEMA_INVALID` |
| second mapping uses a new record ID but the same candidate/snapshot/component/dimension | `CONTRACT_MAPPING_DUPLICATE` |
| evidence `status=REPRODUCED` with execution `NOT_RUN` | `STATUS_INCONSISTENT` |
| derived provenance has empty `source_record_ids` | `STATUS_INCONSISTENT` |

Add one positive broken relation with null target, target state `broken`, HTTPS unresolved locator, and one evidence ID. It must validate and increase records to 20 and references to 21.

- [ ] **Step 3: Run the suite and preserve RED.**

Expected: first unknown-reference assertion fails because Task 5 indexes but does not resolve descriptors.

- [ ] **Step 4: Implement typed reference descriptors.**

Every descriptor is a closed PowerShell object with `field`, `target_id`, `allowed_record_types`, `allow_finding`, and `scope`. Extract descriptors for common evidence/provenance IDs and every type-specific `*_ids` field. Resolve only after all records and findings are indexed.

Use these core mappings:

```text
evidence_ids -> evidence
component_ids/caller_component_ids/callee_component_ids/affected_component_ids -> component
contract_mapping_ids -> contract_mapping
dependency_chain_ids -> software_dependency
depends_on_ids/research_dependency_ids -> research_dependency
test_file_ids and artifact operation IDs -> file
source_record_id/target_record_id/blocked_record_ids/related_record_ids/provenance sources -> any existing record allowed by the field rule
finding evidence_ids -> evidence
```

- [ ] **Step 5: Implement scope and relation rules.**

Normal references require equal candidate and snapshot. Candidate-to-current-snapshot is the explicit campaign-level exception. Comparative relations may cross only when `cross_snapshot=true`, type is `supersedes`, `compatible_with`, or `conflicts_with`, reason is non-null, and evidence is non-empty. Broken relations do not resolve a target ID but must satisfy their schema tuple.

- [ ] **Step 6: Implement mapping and status semantics.**

Build mapping key as ordinal join of candidate ID, snapshot ID, component ID, and dimension ID. Reject the second key. Verify dimension membership in the current contract. Enforce:

```text
evidence status REPRODUCED <=> execution status REPRODUCED and platform Windows and non-null PowerShell/Codex versions
provenance origin FRAMEWORK_MATRIX_DERIVED => locator_type RECORD_SET and non-empty source_record_ids
last_validation NOT_RUN => null version/time
last_validation PASSED => non-null version/time
```

- [ ] **Step 7: Run the suite and verify GREEN.**

Expected terminal output: `REGISTRY_VALIDATION_TESTS: 24/24 PASS`.

- [ ] **Step 8: Review scope, then stop for commit authorization.**

After authorization:

```powershell
git add -- research/modules/registry-validation.psm1 research/tests/test-registry-validation.ps1 $receiptPath
git commit -m "feat: validate registry reference integrity"
```

---

### Task 7: Security, encoding, resource, and deterministic error hardening

**Files:**

- Modify: `research/modules/registry-validation.psm1`
- Modify: `research/scripts/validate-registry.ps1`
- Modify: `research/tests/test-registry-validation.ps1`
- Create during execution: one GUID-named receipt under `registry/contract-receipts/`

**Interfaces:**

- Consumes: complete Task 6 validator.
- Produces: all design error codes, static safe output, reparse-safe loading, resource enforcement, and residue-free failure behavior.

- [ ] **Step 1: Run preflight and create the Task 7 receipt.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$index = Get-Content -Raw -LiteralPath .\contracts\core-contract-index.json | ConvertFrom-Json -ErrorAction Stop
foreach ($dependencyRegistryPath in @($index.dependency_registry_paths)) {
  $dependencyFullPath = Join-Path (Get-Location).Path $dependencyRegistryPath
  Get-Item -Force -LiteralPath $dependencyFullPath | Out-Null
  Get-Content -Raw -LiteralPath $dependencyFullPath | Out-Null
}
$workUnitId = "slice-2-task-7-security-hardening-$([guid]::NewGuid().ToString('N').ToLowerInvariant())"
$receiptPath = ".\registry\contract-receipts\$workUnitId.json"
& .\research\scripts\new-contract-receipt.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -WorkUnitId $workUnitId `
  -WorkUnitType task `
  -DimensionIds CC-03,CC-08,CC-09,CC-10,CC-11,CC-12,CC-13,CC-15 `
  -ExpectedEvidence path-boundaries,reparse-boundaries,encoding-boundaries,resource-boundaries,diagnostic-containment,residue-check `
  -ReceiptPath $receiptPath
& .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
```

Expected: fresh intended branch/HEAD, all dependency registries read, and one valid Task 7 receipt.

- [ ] **Step 2: Add exact path and encoding negatives.**

Use separate fixture copies for exactly 18 cases: public absolute RegistryRoot, repeated dot prefix, evidence POSIX-absolute/UNC/drive-qualified/backslash-separated/parent-traversal path, repository-path provenance traversal, UTF-8 BOM, CRLF, invalid UTF-8, comment, trailing comma, root extra property, nested extra property, invalid status, uppercase SHA-256, and wrong-length SHA-256. Expected codes are respectively `PATH_INVALID`, `ENCODING_INVALID`, `JSON_PARSE_INVALID`, or `SCHEMA_INVALID`; every assertion includes exact safe path and line.

- [ ] **Step 3: Add reparse and nested-validator containment tests.**

Build a complete GUID mini-workspace under `research/fixtures/registry-validation/test-workspace-*`. Copy the actual contracts, schemas, public script, module, and valid fixture. Add exactly five cases: junctions at registry root, candidate directory, schema path, module path, and core-validator path. For the module and core-validator cases, place a marker-writing malicious script behind the junction and assert `PATH_REPARSE_POINT` before execution; marker remains absent. Remove junctions non-recursively and verify targets remain.

- [ ] **Step 4: Add resource and diagnostic containment tests.**

Add exactly four cases. Create one compressed JSONL record whose UTF-8 byte count is `1,048,577` and assert `RESOURCE_LIMIT_EXCEEDED` before schema evaluation. Use `FileStream.SetLength(268435457)` on a temporary JSONL file and assert file-limit rejection before content read. Put a unique sentinel in malformed JSON and invalid core-index content as two separate cases; assert the sentinel, `Test-Json` warning text, and `CORE_CONTRACT_VALIDATION_FAILURE` never appear in public output.

- [ ] **Step 5: Add determinism, read-only, and cleanup tests.**

Add exactly three cases. Place valid but independently failing mutations in two files and assert ordinal path order always chooses the same first failure across two runs. Hash every committed fixture file before and after positive and negative invocations and assert exact equality. In `finally`, terminate bounded child processes, remove only ownership-checked GUID paths, and assert zero `test-registry-*`, marker, junction, captured-output, and live-child residue.

- [ ] **Step 6: Run the suite and preserve RED.**

Expected: the first newly added boundary assertion fails before the hardening implementation.

- [ ] **Step 7: Complete the stable error boundary.**

Ensure every design code is emitted by one explicit failure path:

```text
INPUT_MISSING, PATH_INVALID, PATH_REPARSE_POINT, UNEXPECTED_REGISTRY_FILE,
ENCODING_INVALID, JSONL_EMPTY_RECORD, JSON_PARSE_INVALID, SCHEMA_INVALID,
CONTRACT_VALIDATION_FAILED, CONTRACT_BINDING_MISMATCH, DUPLICATE_RECORD_ID,
CANDIDATE_UNKNOWN, CANDIDATE_OWNERSHIP_MISMATCH, SNAPSHOT_UNKNOWN,
SNAPSHOT_OWNERSHIP_MISMATCH, REFERENCE_UNKNOWN, REFERENCE_TYPE_INVALID,
CROSS_SNAPSHOT_REFERENCE_INVALID, CONTRACT_MAPPING_DUPLICATE,
STATUS_INCONSISTENT, RESOURCE_LIMIT_EXCEEDED, UNEXPECTED_ERROR
```

All details are static strings. Report normalized registry-relative paths only after safe-path validation. Suppress nested output and dispose every stream/process in `finally`.

- [ ] **Step 8: Run focused suites twice and verify GREEN.**

```powershell
& .\research\tests\test-registry-schemas.ps1 -WorkspaceRoot (Get-Location).Path
& .\research\tests\test-registry-validation.ps1 -WorkspaceRoot (Get-Location).Path
& .\research\tests\test-registry-validation.ps1 -WorkspaceRoot (Get-Location).Path
```

Expected: schema `11/11 PASS`; both registry runs emit `REGISTRY_VALIDATION_TESTS: 54/54 PASS` and the same exact fixture success line.

- [ ] **Step 9: Review scope, then stop for commit authorization.**

After authorization:

```powershell
git add -- research/modules/registry-validation.psm1 research/scripts/validate-registry.ps1 research/tests/test-registry-validation.ps1 $receiptPath
git commit -m "test: harden registry validation boundaries"
```

---

### Task 8: Complete delivery verification and request publication authorization

**Files:**

- Verify only: all Slice 2 files and task receipts
- Do not modify: scorecards, benchmark runs, historical evidence, adoption records, sources, outputs, archives, `AGENTS.md`, or core-contract files

**Interfaces:**

- Consumes: Tasks 1–7 commits and their receipts.
- Produces: fresh test, direct-validator, residue, diff, scope, security-review, and code-review evidence.
- No push, PR, or merge occurs in this task without separate authorization.

- [ ] **Step 1: Run a fresh completion preflight and gate.**

```powershell
& C:\Users\littl\.agents\tools\work-state-preflight.ps1 -RepositoryPath (Get-Location).Path -OutputFormat Markdown
& .\research\scripts\validate-core-contract.ps1 -WorkspaceRoot (Get-Location).Path -IndexPath .\contracts\core-contract-index.json
$taskReceiptPaths = @(Get-ChildItem .\registry\contract-receipts\slice-2-task-*.json | Sort-Object Name | ForEach-Object {
    ".\registry\contract-receipts\$($_.Name)"
})
$receiptPaths = @(
    '.\registry\contract-receipts\slice-2-registry-jsonl-design-9fb27f42b3844703870cfd91d76b8e19.json'
    '.\registry\contract-receipts\slice-2-registry-jsonl-plan-c05fc1e5c3654d18b97449546db7c74c.json'
) + $taskReceiptPaths
foreach ($receiptPath in $receiptPaths) {
    & .\research\scripts\validate-contract-receipt.ps1 -WorkspaceRoot (Get-Location).Path -ReceiptPath $receiptPath
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
}
```

Expected: intended branch and HEAD, clean or explicitly reviewed worktree, current contract success, and every Slice 2 design, plan, and task receipt valid.

- [ ] **Step 2: Run all focused and regression suites in separate child processes.**

```powershell
$commands = @(
    '.\research\tests\test-registry-schemas.ps1',
    '.\research\tests\test-registry-validation.ps1',
    '.\research\tests\test-core-contract.ps1',
    '.\research\tests\test-contract-receipt.ps1',
    '.\research\tests\test-agent-core-contract-gate.ps1',
    '.\benchmarks\tests\test-adoption-decision.ps1',
    '.\benchmarks\tests\test-branch-manifest.ps1'
)
foreach ($command in $commands) {
    & (Get-Command pwsh.exe -ErrorAction Stop).Source -NoLogo -NoProfile -NonInteractive -File $command -WorkspaceRoot (Get-Location).Path
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
}
```

Expected historical regression lines include `CORE_CONTRACT_TESTS: 7/7 PASS`, `CONTRACT_RECEIPT_TESTS: 9/9 PASS`, `AGENT_CORE_CONTRACT_GATE_TESTS: 8/8 PASS`, `ADOPTION_DECISION_TESTS: 7/7 PASS`, and `BRANCH_MANIFEST_TESTS: 9/9 PASS`.

- [ ] **Step 3: Run direct public validators.**

```powershell
& .\research\scripts\validate-registry.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -RegistryRoot .\research\fixtures\registry-validation\valid\registry
& .\research\scripts\validate-core-contract.ps1 `
  -WorkspaceRoot (Get-Location).Path `
  -IndexPath .\contracts\core-contract-index.json
```

Expected exact registry success: `REGISTRY_VALID: candidates=2; snapshots=2; records=19; references=19`.

- [ ] **Step 4: Verify syntax, residue, and read-only fixture hashes.**

Parse every changed `.ps1` and `.psm1`. Assert no `test-registry-*`, junction, marker, capture, temporary, or live child remains. Recompute the committed fixture hashes and compare them with `git hash-object`/working-tree bytes; there must be no validator mutation.

- [ ] **Step 5: Verify diff and immutable historical scope.**

```powershell
git diff --check main...HEAD
git diff --name-only main...HEAD
git status --short
```

The branch diff may contain only the approved spec/plan, Slice 2 receipts, eleven schemas, validator/module, two focused tests, and the registry-validation fixture. Explicitly assert no path begins `benchmarks/campaigns/`, `outputs/`, `sources/`, or `archive/`, and no path is `AGENTS.md` or beneath `contracts/`.

- [ ] **Step 6: Perform targeted security review.**

Review trust boundaries for path normalization, reparse walking before import/invocation, strict decoding, bounded reads, untrusted schema/record output suppression, child-process disposal, and read-only behavior. Any Critical or Important finding stops delivery and receives its own RED/GREEN fix task and receipt.

- [ ] **Step 7: Request independent final code review.**

Review the exact branch diff from the Slice 1 merge base through current HEAD. Require explicit findings by severity, spec verdict, quality verdict, and confirmation that scorecards and adoption records are untouched. Fix Critical or Important findings before publication.

- [ ] **Step 8: Request separate Git publication authorization.**

Report current WORK_STATE, commit list, exact changed paths, tests, receipt validations, security review, code review, and residual risks. Ask separately for any remaining stage/commit, then push and PR authorization. Merge remains a later explicit user decision.

## Spec Coverage Self-Review

| Approved design area | Executable task coverage |
|---|---|
| Sections 3–7: scope, artifacts, JSONL/storage, shared envelope, identity | Tasks 1–5 |
| Section 8: all eleven record contracts and exact enums | Tasks 1–3 |
| Section 9: reference, ownership, snapshot, mapping, and status semantics | Tasks 5–6 |
| Sections 10–11: lifecycle, validator phases, stable diagnostics | Tasks 4–7 |
| Sections 12–15: testing, security, Windows/PowerShell runtime, version handling | Tasks 4, 7, and 8 |
| Sections 16–18: acceptance, Definition of Done, non-goals | Task 8 and every task's scope stop |

The plan repeats every type-specific enum needed for implementation, uses one public signature consistently, gives every TDD task a concrete RED and GREEN result, and leaves no schema, fixture, validator, test, receipt, review, or publication decision implicit.

## Execution Stop

This plan authorizes no implementation by itself. Execute only Slice 2 after the user selects an execution mode and explicitly authorizes the implementation workflow and its Git actions.
