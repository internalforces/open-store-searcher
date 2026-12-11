<!--
Purpose:        Permanently record important product and technical decisions as ADRs
Owner:          Architect / Researcher
Update Trigger: When an important choice is proposed, accepted, deprecated, or superseded
Harness Version: 1.1
-->

# Decision Log — open-store-searcher

## TASK-009 recovery will use the original deployed tar — 2026-12-11

The project lead selected the original-tar recovery path for the November 7 deployment.
Accept a candidate only after its raw length and SHA-256 match the deployed run.
The local repack provides file-level recovery evidence. Durable backup and registry
adoption require the original tar under the [backup contract](../publication/README.md#durable-authority-and-promotion-sequence).

## PR42 leased scratch reuse — 2026-10-28

The first hosted allocation correction still fails address latency. Reuse cleared scratch
buffers through exclusive per-search leases, keeping only one idle workspace. Accept the
bounded retained scratch cost in exchange for avoiding repeated full-record allocations;
retain independent result vectors and existing cancellation/state-publication boundaries.
Actual hosted performance remains required. No accepted public/data/status contract changes.


## PR42 bounded address-rank reuse — 2026-10-28

Use per-query address comparison flags only when interpreted name and literal-name match are
absent. Keep the oracle scorer for pages/fallback and the unchanged complete comparator order.
This internal allocation reduction changes no accepted data/status/public-interface contract.
The500msbudget and actual hosted verification remain mandatory. See the PR42 address CI report.


## Bounded TASK-009 preparation implementation — 2026-10-27

Under the user's steps 2/3 execution request, compute only required projection fields and retain
canonical address parts/keys without eager token arrays. Preserve the original detailed scorer;
split tokens only when admitted literal/name scoring consumes them. Complete source/data
contracts, ranking, cancellation, dates, status and privacy remain unchanged. This is an internal
implementation choice, not a new accepted data-delivery/status/deployment ADR. Evidence:
reports/performance-2026-10-27-task-009.md; all 55 full rank/page identities match.


## Implementation note: lossless query specialization — 2026-10-23

Implementer choice within the authorized TASK-009 performance work: use a conservative boolean
address-admission predicate, retaining every relevance and equal-key path, then keep the existing
scorer authoritative. A strict nameless district-only guard permits score 0/low-confident complete
ranking with both-field district conflicts; full requested-page scoring still generates reasons
and evidence. No matching/status policy, source delivery, public interface or architecture changes.

This internal specialization is bound to the existing scorer's strong/core conditions. Future
scoring edits must preserve the proof and complete oracle parity or remove/update the shortcut.
All55 exact-source identity comparisons and complete-page unit tests support this bounded choice.
This is not a new product ADR, performance waiver or user approval of deployment. See
[the implementation evidence](../reports/performance-2026-10-23-task-009-search-follow-up.md).


_Last updated: 2026-10-22_

## PR37 loader scheduling correction — 2026-10-22

Status: Bounded implementation correction under verification, within the user's authorized
CI repair; no new source delivery method, public interface or architecture is selected.

Hosted failure observation maps an outer loader frame that fires and a subsequent inner frame
that does not fire before the original5s assertion. No data request begins. This localizes the
unbounded wait without proving a browser scheduler cause or permanent halt.

Retain the preferred two sequential frame opportunities, each raced with a cancellable35ms
timer using the nominal fallback delay already present in locked Preact10.29.8. This value is
not derived from the5s test deadline and changes no test/performance budget. A phase advances
once; phase1 cannot directly release the loader. Cleanup and guards must reject original abort
reasons, cancel pending handles and ignore late/repeated losing callbacks.

This is best-effort asynchronous liveness when tasks resume. It cannot guarantee physical
paint or a wall-clock bound if the browser stops scheduling tasks. Fixed query-independent
two-request batches, complete-snapshot validation/promotion, retries, retained accepted data
and managed data asset URLs/content remain unchanged; the application bundle is regenerated.
Fresh source-bound performance, independent
review and exact-head canonical CI are required; affected actual AT and merge gates persist.

## TASK-009 authorized local implementation boundary — 2026-10-21

Status: Existing approved architecture executed locally; no new product or quality decision.
The user's later explicit execution authorization supersedes earlier plan-review-pending prose.
Tasks 1–6 are independently Approved, including required Actions/provenance security reviews.
Task 7 records actual-source/full-check evidence and its independent scoped review is Approved;
final independent whole-diff review is Approved for local technical delivery.

Complete current code bytes and actual host HEAD/dirty state, rather than base SHA alone, bind
local proof in the pinned gitless snapshot. Synthetic metadata/IDs used with an injected local
fetcher test the real downloader over retained bytes and never establish uploaded authority.
Private proof paths/inventories and failed attempts are retained outside Git. A changed raw ZIP
must fail selected-source identity; quality-boundary evidence separately uses the actual validator
with a coherent measured-metric clone and unchanged admitted source/policy.

No code-delivery, source-upload/registry, protected deployment, backup/recovery or recurrence
approval is inferred. TASK-009 remains active and TASK-010 paused; see the
[operational gates](../docs/deployment.md#initial-import-operational-gates--2026-10-21).

## TASK-009 initial-import design approved — 2026-10-21

The user explicitly approved the full
[October 20 initial-import design](../docs/superpowers/specs/2026-10-20-task-009-initial-import-design.md)
and requested a detailed implementation plan preserving all existing quality criteria. Upload
and deployment were explicitly withheld. Approved architecture: same-repository byte-bound
source/observation Release transport, separate initially inactive source authority, manual
current-main full inspected import/build, direct-404/protected publication guards, and narrow
two-origin successful-backup continuity. No data, tolerance, date or baseline change is approved.

The [detailed plan](../docs/superpowers/plans/2026-10-21-task-009-initial-import.md) records seven
sequential implementation/review units and remains for human review/execution authorization.
Design approval does not authorize implementation in this planning-only turn, active source IDs,
source asset/tag publication, remote setup/dispatch, environment approval, backup adoption or
recurring operation. Preserve earlier local analysis/design changes and the prior TASK-009
subagent implementation/independent-review method unless the user changes it.

## TASK-009 initial source selected — 2026-10-20

Status: Approved source selection; initial-import design remains proposed.

The user explicitly approved the retained October 16 source for first publication/recovery
verification and required the existing quality criteria to remain unchanged. Select all 195
categories / 2,951,024 rows from the exact 217,307,219-byte ZIP with SHA-256
`c90758c2d3922e78d636ab2c9967b80c690bdcd8aeca283cf9f6ecc2cc992352`. Preserve original collection
`2026-10-16T01:52:52.043Z`, null source coverage, the exact approved policy/23-ID empty list,
initial baseline and reviewed-pair contract. The collection-age warning starts October 23.

This supersedes only pending source-selection claims in the preceding analysis. It does not
adopt new tolerances, select the rejected October 19 source, authorize routine refresh, or make
the retained package a publicly verified backup. The requested
[initial-import design](../docs/superpowers/specs/2026-10-20-task-009-initial-import-design.md)
proposes separate same-repository Release source transport, an inactive current-main source
trust root and a manual full-validation/build path. Those architecture/workflow details and the
later implementation, tag/assets, trust-root activation, dispatch, deployment, complete backup
and recovery operations retain their separate approvals. No runtime source registry is changed.

## ADR Template

### ADR-NNN: Title

- Date: YYYY-MM-DD
- Status: Proposed | Accepted | Deprecated | Superseded
- Decision maker: Role or user

**Context**: Why a decision is needed  
**Decision**: What was selected  
**Rationale**: Why it was selected  
**Trade-offs**: Disadvantages  
**Consequences**: What changes

## ADR-001: Adopt AI Development Harness v1.1

- Date: 2026-08-18
- Status: Accepted
- Decision maker: User

**Context**: Multiple AI roles must share the same constraints and state while moving from the PRD to implementation.  
**Decision**: Adopt the Standard tier of AI Development Harness v1.1.  
**Rationale**: Maintain roles, approval gates, memory, tasks, prompts, and traceability consistently.  
**Trade-offs**: The documentation requires ongoing maintenance.  
**Consequences**: Every agent works from `AGENTS.md` and the memory and task documents.

## ADR-002: Zero-Cost Static Runtime

- Date: 2026-08-18
- Status: Accepted
- Decision maker: User through the approved PRD

**Context**: The product must eliminate long-term operating costs and risks from automated collection of external sites.  
**Decision**: GitHub Actions builds the data, GitHub Pages serves the static application and JSON, and search runs in the browser.  
**Rationale**: This satisfies the core requirements without a server, database, paid API, sign-up flow, or API key.  
**Trade-offs**: Static file size, browser memory use, and search performance require active management.  
**Consequences**: Runtime API and database dependencies are prohibited; data partitioning and lazy loading remain design considerations.

## ADR-003: Fail-Safe Status Determination

- Date: 2026-08-18
- Status: Accepted
- Decision maker: User through the approved PRD

**Context**: Missing results, same-name businesses, address conflicts, and new raw statuses could produce incorrect closure determinations.  
**Decision**: Without clear evidence, display `확인되지 않음` (unverified) and separate low-confidence matches into similar candidates.  
**Rationale**: The harm from a false certainty is greater than the cost of asking the user to inspect candidates.  
**Trade-offs**: The automatic-confirmation rate may be lower.  
**Consequences**: Search and status tests include these safety rules as regression gates.

## ADR-004: Implementation Technology Stack

- Date: 2026-08-18
- Status: Accepted
- Decision maker: User

**Context**: The PRD defers the language, framework, package manager, and test tools to the implementation plan.  
**Decision**: Use TypeScript 7.0.2 on Node.js 24.19.0 LTS for browser, shared, test, and pipeline code; Preact 10.29.8 with Vite 8.2.1 for the static UI; npm 11.17.0 in a single repository and single package; Preact-local state without a router or external store; and Vitest, Testing Library, Playwright, and axe for testing. Use Node's native erasable TypeScript execution for pipeline scripts and keep static JSON outside the JavaScript bundle.
**Rationale**: One language reduces schema and safety-rule drift. Preact provides declarative UI state with an approximately 3.5 kB runtime, while Vite directly supports static builds and GitHub Pages subpaths. The selected test layers cover pure logic, offline pipeline fixtures, accessible component behavior, three browser engines, and automated WCAG checks.
**Trade-offs**: Preact has a smaller ecosystem than React. Native Node TypeScript execution excludes transform-required syntax and ignores `tsconfig.json` at runtime. The single-package structure provides less enforced isolation than workspaces. Automated accessibility tests still require manual keyboard and screen-reader review.
**Consequences**: TASK-002 may scaffold the approved module directories and pinned build dependencies. TASK-003 may configure the approved test tools. New dependencies, major upgrades, lint/format choices, and coverage thresholds still require their applicable approval and review gates. See `docs/superpowers/specs/2026-08-20-technology-stack-design.md`.

## ADR-005: English-Only Harness Documentation

- Date: 2026-08-18
- Status: Accepted
- Decision maker: User

**Context**: The harness needs one consistent language for governance, handoffs, tasks, prompts, and reviews.  
**Decision**: Write all harness documentation in English. Preserve Korean text only as exact quoted product copy, source-system values, test fixtures, or glossary terms when spelling is semantically necessary.  
**Rationale**: A single documentation language improves consistency and makes agent instructions and handoffs easier to audit.  
**Trade-offs**: Korean product copy needs an English explanation when it appears in harness documents.  
**Consequences**: Existing harness Markdown is translated to English, and future updates must pass the same language rule.

## ADR-006: Separate Korean Human Handbook from AI Implementation Context

- Date: 2026-08-18
- Status: Accepted
- Decision maker: User

**Context**: Korean-speaking people need project-understanding documentation, while implementation agents need a small, authoritative English context without duplicated explanatory material.

**Decision**: Place curated Korean explanations under `handbook/ko/**` and classify them as human-facing output rather than harness content. Implementation roles must not read or use the handbook. The Documenter may access it only during an authorized milestone-close documentation pass or after an explicit human request. Every milestone closes only after affected handbook files are updated or reviewed without change and a human reviews the Korean text.

**Rationale**: A separate repository boundary and explicit role routing make the audience and authority clear while keeping documentation versioned with the project.

**Trade-offs**: The access restriction is policy-enforced rather than a universal technical sandbox. The handbook may intentionally lag work in progress until milestone close.

**Consequences**: The English harness and verification evidence remain authoritative. `AGENTS.md`, role prompts, workflow, roadmap, and task routing enforce the boundary. Conflicts are fixed in the handbook rather than in implementation.

## ADR-007: MIT Repository Foundation and Biome Quality Tooling

- Date: 2026-08-20
- Status: Accepted
- Decision maker: User

**Context**: TASK-002 must establish the first reproducible repository foundation and resolve the deferred linting, formatting, style, and code-license choices before packages are installed. The source PRD and initial harness selected Apache-2.0, but the user explicitly requested MIT during the TASK-002 design review. The approved TypeScript version is 7.0.2, while the current typescript-eslint metadata supports TypeScript only below 6.1.0.

**Decision**: License the project source code under MIT. Use `@biomejs/biome` 2.5.9 under its MIT option as the sole additional direct development dependency for linting and formatting. Use two-space indentation, 100-column lines, LF endings, single-quoted TypeScript, double-quoted JSX attributes, semicolons, trailing commas, and conventional TypeScript naming. Pin Node.js 24.19.0, npm 11.17.0, and every direct dependency exactly.

**Rationale**: MIT matches the user's approved open-source preference. Biome provides officially documented TypeScript, TSX, JSX, formatter, linter, Hooks, and accessibility support without relying on the current typescript-eslint TypeScript-version range. One quality-tool dependency reduces configuration, transitive dependencies, and supply-chain surface.

**Trade-offs**: Biome has a smaller plugin ecosystem than ESLint and does not reproduce every ESLint or Prettier rule. The React-domain naming is used for Preact's compatible Hooks model. Changing the license requires coordinated updates to the source PRD and authoritative project documents.

**Consequences**: TASK-002 installs only the approved build dependencies plus Biome, commits an exact lockfile, records transitive licenses, and creates the minimal static build. TASK-003 remains responsible for tests and coverage. Future lint-tool changes or new dependencies require their normal approval gates. See `docs/superpowers/specs/2026-08-20-repository-foundation-design.md`.

## ADR-008: Layered Test Harness and Coverage Policy

- Date: 2026-08-20
- Status: Accepted
- Decision maker: User

**Context**: TASK-003 must configure the approved test stack before data, search, status, and
dashboard features exist. The project needs fast local verification, a full browser matrix,
deterministic offline fixtures, explicit coverage minimums, and GitHub Pages subpath validation
without assuming the unresolved source-data contract.

**Decision**: Use one Vitest configuration with Node unit, Node pipeline, and jsdom component
projects, plus one Playwright configuration with desktop Chromium, Firefox, WebKit, and mobile
Chromium projects. Enforce global minimums of 80% for statements, lines, and functions and 75%
for branches. Require 100% file-level coverage for the future status-mapping module after TASK-007
defines its exact path. Separate fast verification from the full browser and accessibility matrix,
and verify the built app at `/open-store-searcher/` on a local preview server.

**Rationale**: Shared root configurations avoid duplicated policy while project-specific
environments keep browser code separate from Node pipeline tests. The split command cadence keeps
routine feedback fast and retains a mandatory full gate for task completion and releases.

**Trade-offs**: Empty unit and pipeline projects temporarily permit no tests until their owning
features are implemented. Full verification requires installed Playwright browsers and takes
longer than routine verification. Automated accessibility testing remains incomplete without
manual keyboard and screen-reader review.

**Consequences**: TASK-003 installs only the seven already approved test dependencies, adds the
layered configurations and current-app smoke tests, and defines fixture rules without speculative
source data. Later feature tasks must add tests to their owning project, and TASK-007 must add the
100% status-mapping threshold. See
`docs/superpowers/specs/2026-08-20-test-harness-design.md`.

## ADR-009: Bounded Seoul All-Category ZIP Source Contract

- Date: 2026-08-28
- Status: Accepted
- Decision maker: User

**Context**: TASK-004 verified that the Public Data Portal currently exposes 195 local
administrative licensing categories through file data and OpenAPI. The representative OpenAPI
requires account application, an external service key, pagination, and quota handling. The current
Seoul all-category ZIP path requires no API key and supplies one Seoul-wide transfer artifact, but
its browser-like request requirements, complete schema, permissions, timestamp semantics, and
archive contract are not documented as stable automation guarantees.

**Decision**: Adopt the official Seoul all-category ZIP as the sole candidate default source for
the build-time pipeline. TASK-004 must verify permission and attribution coverage for every
selected category before TASK-005 or any collector implementation starts. After that gate passes,
TASK-005 must implement and pass the bounded contract probe defined in
`reports/research-2026-08-28-source-data-contract.md`. OpenAPI remains a manual diagnostic reference
and must not become a required pipeline dependency without separate human approval for account,
key, quota, and zero-key-scope changes.

**Rationale**: The ZIP candidate matches the static, zero-cost, no-runtime-service architecture and
avoids required sign-up, secret storage, and API-key lifecycle risks while providing a single
Seoul-wide transfer artifact. It does not prove that category entries share one source data cut.

**Trade-offs**: The current archive is large, lacks usable `ETag` and `Last-Modified` headers, and
depends on observed request behavior that may change. A full staged download and content hash are
needed for change detection. Every category's entries, schema, permission, identity, raw statuses,
and time fields still require validation.

**Consequences**: TASK-004 subsequently verified official permission and attribution evidence for
all 195 selected categories in `reports/source-permission-manifest-2026-08-28.json`. TASK-005 may
therefore design and implement a non-production, fail-safe contract probe and staged collector. The
probe must validate cross-entry timestamp
consistency before treating the archive as a single data cut or deriving an archive-wide as-of
date. Publication remains prohibited until archive integrity, the approved 195-category manifest,
required schema, conservative as-of derivation, bounded change checks, and last-known-good
preservation are designed and verified by their owning tasks. Unknown statuses remain
`확인되지 않음`; ADR-009 does not authorize production data, workflows, or deployment.

## ADR-010: Native Node Collector with an Info-ZIP Adapter

- Date: 2026-08-28
- Status: Accepted
- Decision maker: User

**Context**: TASK-005 needs to stream and inspect an approximately 206 MiB ZIP without adding a ZIP
runtime package or implementing a security-sensitive archive parser. Strict TypeScript also needs
Node API declarations, which the existing dependency set does not include.

**Decision**: Implement the collector with Node.js 24.19.0 native HTTP, stream, filesystem,
child-process, and SHA-256 APIs. Put the system `unzip` executable behind an injected adapter and
invoke it without a shell. Add `@types/node` 24.13.3 as the sole new direct development dependency.

**Rationale**: GitHub-hosted Ubuntu 24.04 and the current macOS development environment provide
Info-ZIP. This approach streams large inputs, avoids a browser bundle effect, keeps the npm
supply-chain addition to type declarations, and makes the archive boundary replaceable.

**Trade-offs**: Local execution requires a compatible `unzip` executable and is not guaranteed on
Windows. A missing or incompatible executable fails closed with a typed environment rejection.
Changing to a JavaScript ZIP package requires a separate dependency decision.

**Consequences**: TASK-005 adds no workflow, deployment, production data, or publication path. It
must follow `docs/superpowers/specs/2026-08-28-seoul-collector-design.md`, use offline pipeline
tests, and record only schema-level evidence from its one manually initiated live probe.

## ADR-011: One Literal Archive Filename Alias

- Date: 2026-08-29
- Status: Accepted
- Decision maker: User

**Context**: Ubuntu 24.04 preserved all 195 official ZIP filenames. Exactly 194 matched the audited
Public Data Portal titles after removing only the fixed provider prefix and `.csv` suffix. The ZIP
entry `자원환경_단독정화조-오수처리시설설계시공업.csv` corresponds to portal file-data ID
`15045011`, whose title uses `단독정화조 및 오수처리시설설계시공업`.

**Decision**: Keep the category and record one literal filename-to-file-data-ID alias for that entry.
Do not introduce generalized hyphen, punctuation, or word normalization. Require the alias ID to
exist in the audited permission manifest and remain unique across the archive.

**Rationale**: Retaining all 195 approved categories preserves the all-category source contract.
The literal mapping is narrow, auditable, and supported by the unique official provider title and
file-data identifier without weakening fail-closed matching for other entries.

**Trade-offs**: A provider rename of either side requires an explicit contract review. The alias is
source-specific and cannot be reused as a general filename normalization rule.

**Consequences**: TASK-005 may generate and commit the schema-only 195-entry contract. Discovery
tests must reject aliases to unaudited IDs and all duplicate mappings. Publication, status mapping,
and data as-of derivation remain outside TASK-005.

## ADR-012: Lossless Transformation and Versioned Project Identifier

- Date: 2026-09-02
- Status: Accepted
- Decision maker: User

**Context**: TASK-006 needs a deterministic record contract that preserves exact source evidence
and derives separate search values. Official provider guidance uses service ID, licensing-authority
code, and management number as a composite key and warns that management number alone may repeat.
The TASK-005 schema contract contains authority code and management number in all 195 categories,
but it does not contain the provider service ID. No official evidence currently proves that the
Public Data Portal file-data ID is equivalent to that service ID or guarantees a public URL-key
contract.

**Decision**: The user approved option B on 2026-09-02. Preserve exact decoded display, raw status,
lifecycle, source identity, and provenance values separately from versioned search-only
NFKC/lowercase/Unicode-whitespace values. Never normalize identity inputs or use descriptive
fields for identity. Treat the accepted category `fileDataId` only as a versioned project
namespace, not as the provider's primary key, and hash the exact
`fileDataId`, licensing-authority code, and management number using the versioned, length-prefixed
UTF-8 SHA-256 contract in
`docs/superpowers/specs/2026-09-02-task-006-transformation-identifier-design.md`. Retain the full
digest internally, reject missing/duplicate/colliding identity evidence, and defer the public text
and share-URL format to TASK-022.

**Rationale**: Exact source values remain auditable and safe from lossy normalization. The proposed
opaque identifier is deterministic with currently accepted schema inputs and avoids publishing a
raw management number alone, while clearly distinguishing a project namespace from the provider's
documented primary key.

**Trade-offs**: File-data ID stability and its relationship to provider service ID are not
officially confirmed. A digest hides source-key text but does not create stronger identity evidence
or anonymize the record. Once exposed, identifier bytes become a compatibility boundary. Waiting
for provider service-ID evidence is safer but blocks implementation; a surrogate registry would
add state and migration complexity.

**Consequences**: TASK-006 may implement only the approved lossless record,
normalization, deterministic identity, diagnostics, and synthetic fixtures. TASK-007 still owns
status mapping, TASK-008 owns `dataAsOf`, TASK-009 and later tasks own validation/publication, and
TASK-022 owns the public URL format and migrations. Changing identity inputs, framing, hashing,
encoding, or public representation requires a new ADR and human approval. Management-number-only
and name/address-derived identifiers remain prohibited. No public textual encoding, prefix,
truncation, share-URL placement, or prior-URL compatibility policy is authorized by this ADR.

## ADR-013: Exact Aggregate Status Mapping with Fail-Safe Fallback

- Date: 2026-09-02
- Status: Accepted (2026-09-04)
- Decision maker: User (explicit `accept` in this session)

**Context**: The product must expose exactly four display statuses without interpreting missing,
new, or conflicting evidence as operating, suspended, or closed. The provider defines four
aggregate code/name pairs but states that detailed terminology varies by category. Aggregate `04`
combines cancellation, deletion, expiry, administrative suspension, and stoppage, which cannot be
represented safely as one of the product's three verified states.

**Decision**: Match exact aggregate code/name pairs only. Map `01` plus `영업/정상` to
`행정상 영업`, `02` plus `휴업` to `휴업`, and `03` plus `폐업` to `폐업`. Map the exact `04`
pair and every missing, partial, unknown, contradictory, whitespace-modified, normalized, or
lookalike pair to `확인되지 않음`. Preserve detailed fields but do not interpret them in V1. Add a
pure domain mapper, include `processedStatus` in transformation schema V2, keep identifier and
normalization versions unchanged, and enforce 100% file-level coverage for the mapper.

**Rationale**: Exact paired evidence detects drift and avoids guessing. Routing the mixed `04`
bucket to unverified respects the distinction between voluntary suspension, administrative stop,
cancellation, and expiry while maintaining the restricted product vocabulary.

**Trade-offs**: Some records that a category expert could classify more narrowly remain unverified.
The mapping is intentionally conservative until complete category-specific official evidence is
available.

**Consequences**: The user authorized implementation on 2026-09-04. Later mappings of
detailed values or changes to exact pairs require official evidence, versioning, tests, and new
human approval. TASK-008 retains production distribution and new-code validation ownership.

## ADR-014: Evidence-Gated Staged Validation and Date-Only Freshness

- Date: 2026-09-04
- Status: Accepted (2026-09-04); implementation authorized
- Decision maker: User (explicit approval in this session)

**Context**: TASK-008 is active. The accepted collector proves archive/schema integrity and a
common entry date; the V2 transformer proves identity and exact status mapping. No approved rule
turns those timestamps into a complete source coverage date. No production row-count baseline,
missing-value distribution, or JSON byte budget is available.

**Decision**: Implement a pure staged validator with accepted/rejected/review_required
outcomes, reusing the existing transformer. Require explicit reviewed limits, compatible baseline,
complete ingestion evidence, and archive-bound coverage evidence before acceptance. Use Seoul
calendar-day age and warn only when age exceeds seven days. Keep unknown raw aggregate pairs
unverified and require review before accepting their refresh. Add a separate UTF-8 JSON syntax/size
helper without selecting a public serialization or identifier format.

**Rationale**: This makes failure behavior executable without inventing normal production
distributions or overstating source precision. Missing evidence cannot become success. The
provider's D-2 statement alone does not approve ZIP-date-minus-two as a coverage rule.

**Trade-offs**: Synthetic implementation can proceed after approval, but production acceptance
remains blocked until the coverage evidence and calibrated policies are available. Date-only
freshness changes at Seoul midnight rather than an invented source time of day. Initial baseline
approval is explicit and never automatic.

**Consequences**: Approval authorizes only the staged validator, shared freshness helper, JSON
helper, and offline tests described in
`docs/superpowers/specs/2026-09-04-task-008-validation-design.md`. TASK-008 stays open until its
production evidence and review gates pass. Parser/publication integration, normalization-collision
publication policy, and atomic baseline/artifact promotion remain TASK-009. No dependency,
workflow, source delivery, status mapping, public URL, or deployment change is approved here.

**Implementation evidence**: `reports/test-2026-09-04-task-008.md` records 144 new offline tests,
362 passing full-suite tests, unchanged global/mapper coverage gates, four browser tests and two
accessibility scans. The validator, shared freshness helper, and JSON-byte helper are implemented.
Source-cut and production-calibration gates remain open; this evidence does not authorize release.

## TASK-011 implementation choices — 2026-09-05

The user requested TASK-011 execution after its scope assessment. Defer incomplete TASK-008
and make TASK-011 the sole active implementation task; this does not close M1 or activate
TASK-009/010. Use dependency-free browser pure functions and synthetic tests. Retain the source
V1 contract and exact originals; common entity references are decoded once as text, punctuation
is separated only in derived comparison keys, and address numbers/hyphens remain distinguishable.
Count graphemes after normalization and punctuation cleanup for the two-character minimum.
Keep combined input unclassified and expose both comparison views; do not infer a name/address
split, aliases, a match, or status. No new public URL, source schema, service or deployment choice.

Independent TASK-011 review refined the same implementation: candidate projection is exported
separately from query rejection, Unicode dash punctuation becomes ASCII hyphen in address keys,
and the bounded common-entity decoder handles case variants. These comparison-only changes
preserve exact originals and the unchanged source V1 normalization baseline.

## TASK-012 proposed search policy — 2026-09-05

Status: Proposed, not accepted. The user selected TASK-012 for design and offline work.
Recommend candidate-independent query interpretation, explicit address conflict vetoes, ordinal
PRD ranking tiers, separate low-confidence results and stable identifier tie-breaking without
false certainty. Details and synthetic acceptance matrix are in
`docs/superpowers/specs/2026-09-05-task-012-search-design.md`. Human design review is pending;
no runtime or source-status contract has changed.

### TASK-012 acceptance and implementation

The user explicitly approved the written proposal on 2026-09-05. Implemented and independently
Approved after 581 tests, eight browser tests and two accessibility scans. Ordinal scores are
not probabilities. The proposed tier 4 is subsumed by the bounded substring tier 3 and needs no
unreachable code branch. Unclassified partial address text can retrieve low candidates by literal
token substring, while any token containing digits must match in full. Generic references preserve
status/source metadata for future typed UI consumers without altering their values or schema.

## TASK-013 implementation choices — 2026-09-05

The user's activation/implementation request authorizes this bounded offline test harness.
Measure the unchanged engine's first three topMatches against explicit exact-case target IDs;
include low-only and omitted tie targets as misses, with null metrics for an empty denominator.
Keep synthetic provenance, numerical threshold, safety failures and release approval separate.
These are internal test/report decisions, not new public interfaces or source/status policies.
Do not tune scores, remove failure cases or close the task from synthetic measurement alone.

## TASK-013 completion continuation — 2026-09-05

The user's explicit completion request authorizes the bounded FR-03/07 parser correction and
source-backed benchmark. Preserve literal values and all original targets; keep scores, Top-3,
status rules and infrastructure unchanged. The explicit Seoul boundary and detailed-address
component rules are recorded in the completion specification. Recovered address-like names cap
at medium so they cannot acquire primary status. Final source competitor closure is a monotonic
predeclared-predicate replay and returned byte-identical records/labels. Both fixed corpora now
meet >=90%; sample-specific success does not approve the entire release.


## PR #14 review implementation choices — 2026-09-05

Preserve legal-locality annotation syntax before query punctuation removal only for an
address-only core; bare trailing address-shaped names retain inferred confidence. Consume
adjacent floor/unit sequences without altering original address keys. Source benchmark checks
bind repository fixture bytes to the audit's formatted digest, or raw digest when no formatted
value is available. These are bounded FR-03/07 and Q07/Q08 corrections under the user's review
implementation request; no new architecture, dependency, source policy or public contract.


## TASK-014 internal presentation decisions — 2026-09-06

User approved the concrete UI design and implementation. Reuse Preact local state and
existing generic search engine, preserving source/status contracts. DisplayRecord uses
type-only references to existing transformation fields; Coverage explicitly separates
synthetic, verified and unavailable evidence. No pipeline executable code enters the browser.
This is an internal component input, not the deferred public JSON/share contract.
Default demo records are invented and labeled on every page/card. No runtime loader exists.
App state binds submitted results to their dataset to prevent stale evidence on replacement.
Independent review Approved; no new architectural approval or dependency is needed.


## PR #15 remediation boundary — 2026-09-06

The current user-supplied constitution explicitly requires a warning at Seoul age >= 7
(accepted ADR-015). This supersedes the older >7 wording still in the merged checkout.
Aligned AGENTS.md with that supplied instruction. The UI reuses V1 validated calendar age
and applies >=7, preserving the historical V1 pipeline helper and its existing tests.
No new source-cut evidence, source status mapping or publication policy is accepted here.

User requested implementation of reviewed fixes and commit/push. Required dataset-level
sourceLabel/sourceUrl are internal presentation metadata, not a public JSON schema.
One shared page clock refreshes at Seoul midnight and focus/visibility events. An ephemeral
submission sequence changes live-region content even for identical repeat submissions;
it is never persisted or transmitted. Invalid submission state clears on draft edits,
while valid submitted results retain their query context. Blank names receive explicit fallback.

## TASK-015 approved implementation choices — 2026-09-07

The user approved the bounded in-chat recovery design and requested continuation. Extend only
the internal synthetic presentation boundary: injected query-free loader, explicit retry,
in-memory usable-data preservation, malformed/duplicate record exclusion and visible diagnostics.
Do not infer source update time from browser load time or weaken production data validation.
The fixed repository issue link contains no prefilled query. No new dependency, external service,
public serialization/URL format, status rule, infrastructure or deployment is introduced.


## TASK-016 approved map-link behavior — 2026-09-07

The user explicitly approved the bounded record-only map-search design, including acceptance
of the Naver HTTPS /p/search/{encodedTerms} route's unverified official compatibility. Kakao's
/link/search/{encodedTerms} is documented in its official web guide. Use source-record name
and preferred road/parcel address, fixed HTTPS origins, explicit protected new tabs, and suppress
synthetic coverage or loader provenance. No API/SDK, dependency, public identifier or status
contract changed. See reports/test-2026-09-07-task-016.md for evidence and limitations.


## TASK-017 approved UI decisions — 2026-09-08

The user approved bounded accessibility implementation. Candidate collections use native lists;
read-only evidence cards expose name and address and are keyboard-focusable, including when
no external links exist. A local button focuses the results region without changing the URL.
Submission returns focus to input; asynchronous data completion does not steal focus. Retry
uses aria-disabled plus an execution guard to remain focusable while pending. Tall card
self-focus reveals the heading; child links retain their native focus scroll position.
No new public contract or architecture ADR is needed. Custom selection remains TASK-023.


## TASK-017 assisted AT evidence method — 2026-09-08

The user agreed to report actual VoiceOver speech while the assistant operated the synthetic
UI. Explicit per-case confirmations, with native AX only as supporting evidence, resolve
the manual observation gate. Record this bounded method separately from automated checks;
no audio recording, rotor coverage, measured timing or universal AT conformance is claimed.
See reports/voiceover-2026-09-08-task-017.md.


## PR #18 review remediation — 2026-09-08

Use current display-order candidate positions across primary/eligible/similar groups to distinguish otherwise identical evidence. Positions are presentation context only, not persistent IDs or public URLs. Emit each applicable uncertainty warning independently. Bounded review correction; no architectural/status-mapping decision changed.


## TASK-018 approved measurement boundaries — 2026-09-08

User approved a bounded measurement design using the existing runtime, Vite and Playwright.
Use decimal 300,000 uncompressed code bytes and inclusive source PRD time targets; retain
all samples and apply a conservative maximum-sample local gate. Synthetic and host-relative
mobile emulation evidence is not production or real-device certification. Candidate rendering
is measured only up to 1,000 cards to bound this local audit; skipped workloads are unavailable,
never passed. This is a harness resource limit, not a product limit or approved partition policy.
No production optimization, new dependency, delivery contract or public interface was selected.


## TASK-018 optimization design accepted — 2026-09-08

The user approved the concrete continuation design with an explicit instruction to proceed.
Use semantics-preserving search work reduction and fixed, query-independent asset batches
(maximum two concurrent requests) after shell paint. Validate and replace only complete
snapshots; retain accepted data on failure and abort obsolete work. Apply to current synthetic
assets without inventing a production publication schema. This accepts deferred data requests,
not reduced total download or query-selected loading. No new dependency, source/status rule,
public identifier, infrastructure or deployment change was made. Candidate pagination remains
outside the approved scope. Measured initial code grows by 312 bytes and mobile cold search
readiness increases from 701.2 to 1078.2 ms; both code/startup budgets still pass.


## TASK-018 rendering design approved

After requesting the 500 ms large-card target, the user explicitly approved the presented
20-item similar-candidate pagination design. Retain primary/Top-3 and all ordered candidates;
show counts/ranges and native boundary controls with keyboard/focus/status support. Measure
initial page and page changes separately against 500 ms using unchanged scales/profiles.
Replace prior resource-skipped measurements with complete-count and actual-page identity
assertions. This is a visible product behavior change and must not be described as rendering
all cards simultaneously. No production-data, dependency, interface or release gate changed.

## ADR-016: Explicit Collection-Date Operation

- Date: 2026-09-12
- Status: Accepted for the date-basis change by the user's explicit continuation request
- Decision maker: User

Keep source coverage and real-data calibration research deferred. Permit a distinct collection
basis using the successful archive collection instant converted to an Asia/Seoul calendar date.
Label it with the exact product literal "데이터 수집일" and explicitly state that source coverage
is unverified. Warn at collection age >=7 Seoul calendar days. Never manufacture a coverage
assertion or turn collection/build/ZIP/row dates into a verified source-cut claim.

The validator retains coverage mode for historical callers and requires matching baseline date
bases. Its legacy internal dataAsOf field represents the selected date and must be read with
`dateBasis`; published release metadata uses `sourceDataAsOf: null` in collection mode. Unknown
statuses, ingestion integrity, reviewed policy and baseline requirements remain unchanged.
Missing quality evidence still blocks publication; this decision does not approve synthetic
limits, automatic first-run bootstrap, release gate closure or an actual deployment.

Implementation uses a private staging dataset with hexadecimal digest IDs for the existing
browser identity input, not a share-identifier/URL promise. Vite manages emitted asset names.
The site artifact carries its matching next baseline and descriptor; normal refreshes read and
verify the deployed pair and never fall back to bootstrap after an error. An initial baseline
requires explicit reviewed config and a manual bootstrap selection. No dependency was added.

## Proposed CP949 decoder dependency — 2026-09-12

Status: Proposed, awaiting explicit human approval; not an accepted ADR or installed dependency.
The user resumed production quality research. Real source evidence proves a CP949 body-decoding
prerequisite. The concrete proposal pins build-only iconv-lite@0.7.3 and its lockfile-resolved
safer-buffer@2.1.2, requires byte-preserving strict decoding and leaves status/source interfaces
unchanged. See reports/research-2026-09-12-quality-resumption.md. Do not treat the general
resumption request as approval of this subsequently identified dependency.

## Approved CP949 decoder — 2026-09-12

The user explicitly approved the proposed iconv-lite 0.7.3 and safer-buffer 2.1.2 build-only
dependency addition and strict byte validation. This supersedes the pending proposal above.
Implemented in 909bb9b; native UTF-8 remains fatal and CP949 must round-trip exactly.
Source encoding labels, delivery, status mappings and publication gates remain unchanged.

## TASK-008 bounded processing implementation — 2026-09-12

The user explicitly requested sequential processing and intermediate files in the existing free
runtime before quality calibration and deployment. Implemented this within ADR-014/016: the
same status mapper, identity frame, metrics, policy and baseline/date gates remain authoritative.
No new dependency, source transport, public identifier contract or hosting infrastructure is
introduced. In-memory validation remains the fixture oracle; the trusted streaming path shares
its quality evaluator. Research output has no publication descriptor/baseline. One observation
can establish a measured candidate shape, never normal daily variation or automatic approval.


## PR #21 review remediation — 2026-09-13

No new deployment architecture or source/status contract is adopted. The publication builder
uses 1,000,000,000 logical bytes as a conservative enforcement of the documented Pages 1 GB
hosting limit, separately from source-quality policy. A production format change remains an
explicit architecture/public-interface approval gate in AGENTS.md.


## TASK-008 compact contract approval — 2026-09-14

The user approved the measured proposal by requesting continuation after the design was presented.
Adopt versioned lossless local/shared dictionary columns, complete manifest bindings and a Worker
local store. Preserve exact evidence/IDs/order/status/date uncertainty, bounded production and
atomic last-good recovery. Public IDs do not change. Deploy no additional exact-key postings in
this first format: measured optional postings cost 252,210,834 bytes and do not prove substring or
broad-address completeness. Use proven projection flags and retain a complete ordinal scan.

Measured production-codec output including manifest is 688,433,397 bytes, versus the verified
2,439,358,850-byte original. The functional local site is 688,506,488 bytes without an accepted
quality baseline. These measurements do not fabricate a baseline, waive performance budgets,
close 05/06 review or authorize publication. Collection timestamp lives in the release descriptor;
manifest coverage and baseline date must equal its validated Seoul calendar date.


## TASK-008 reviewed-unverified contract approval — 2026-09-17

Status: Accepted; user explicitly approved the presented exact category-bound proposal.

Permit validator acknowledgment of raw `05` / "제외/삭제/전출" in the 66 categories
and raw `06` / "기타" in `15045089` and `15045092` enumerated in
`reports/decision-inputs-2026-09-16-task-008-quality.json`. Preserve every record, raw pair,
unknown-pair metric and "확인되지 않음" display status. New or mismatched spellings,
partial pairs and occurrences outside the approved category scope still require review.
Bind the exact contract to a revision, compatible validation/schema/mapping versions,
schema-manifest hash, both source archive hashes, receipt hash and this human review reference.
Reject malformed or incompatible contract input; never permit a caller-defined broader allowlist.
Missing acknowledgment retains the previous review requirement. Existing reviewed numeric-policy
and baseline gates remain mandatory. This is not approval of numerical limits, empty-category
policy, bootstrap, performance waiver, deployment, commit, push or merge.

## TASK-008 calibration protocol and ownership — 2026-09-17

Status: Accepted by the user's instruction to complete TASK-008 according to the recorded plan.

Use the plan's recommended ownership: TASK-008 closes after its original staged-quality,
calibrated-policy, baseline, accepted-validation, and independent-review gates. Keep mobile
performance, Pages publication/recovery, repository settings, and 30-day release reliability
with their existing owner tasks.

Run a conservative 30-Seoul-calendar-day calibration beginning 2026-09-17. Retain distinct
complete daily archives outside Git, all 195 metrics, hashes, failures, timing, connectivity,
decreases, and source corrections. Identical archive bytes do not count as independent
observations. This protocol does not pre-approve derived numeric limits, the 23 empty-category
candidates, the initial baseline, publication, deployment, or security settings. ADR-014's
explicit policy and baseline review gates remain unchanged.


## Approved TASK-019 security settings — 2026-09-17

The user authorized the reported security fixes, GitHub settings changes, commit and push.
Implemented the proposed direct immutable upload action and main protection with a one-review
PR requirement, strict GitHub Actions verify check (App 15368), stale-review dismissal, latest-push
approval, administrator enforcement, resolved conversations and no force push/deletion.
The environment reviewer identity remains a pending operating decision; no identity or self-review
exception is assumed. No publication approval, release waiver, quality policy or baseline follows
from this authorization. See [remediation](../reports/security-2026-09-17-task-019-remediation.md).


## Accepted solo-maintainer Actions policy — 2026-09-18

The user explicitly instructed deployment self-review to be allowed and selected retention of
main's current zero-required-review policy with risk acceptance. This supersedes the 2026-09-17
one-review/latest-push and prevent-self-review proposal. Preserve strict GitHub Actions verify,
administrator enforcement, resolved conversations and no force push/deletion. Require a manual
github-pages environment review by internalforces, permit self-review, disable administrator
bypass and restrict to branch main only (not tags). The owner accepts the absence of independent
human separation and corresponding single-account compromise/error risk. This decision does not
authorize an actual deployment, publication enablement, quality policy, baseline or release.
See [applied settings and final review](../reports/security-2026-09-18-task-019-final.md).


## TASK-008 delegated policy decision — 2026-10-16

Status: Adopted locally under the user's explicit delegation to dot. The user's exact instruction was
"open-store-searcher 결정해". Dot selected the conservative, complete proposal at
`fd6f79f1be1cff31f04ef679394ec7b4b76260ad`; this is not a claim that the user personally stated
or explicitly approved each numeric threshold verbatim.

Adopt `ValidationPolicyV1` revision `task-008-calibration-2026-10-16-v1-proposed`, its exact
23-ID `allowedEmptyCategories`, and `initialBaselineCandidate.baseline` from
`reports/task-008-validation-policy-proposal-2026-10-16.json` without changing any value,
revision or evidence reference. The `-proposed` suffix is retained for exact identity.
Canonical policy SHA-256: `090973f79398f45d52262958e2887497652cec13b4d95b608eb84c691070feff`.
Canonical baseline SHA-256: `9234ed3297166a08b500356ac01f5bcd150276c04a2bdd129d399fa0bdc6b183`.

`publication/validation-config.json` contains those complete objects and the unchanged previously
approved reviewed-unverified-pair contract. It is local non-publishing quality configuration.
`publication/config.json` remains absent; no deployed URL or production resource settings are
invented, and no scheduled collection is resumed. The replay uses existing observation resource
ceilings only. Remote branch heads and latest PR/issues had no superseding decision at inspection.

The 79 nonempty categories with no observed movement retain zero count-change tolerance. The
691,319,965-byte JSON ceiling remains supported by one compact transition. ISS-003 is unresolved;
collection date is not source-data freshness. Publication, deployment, hosted recovery, physical
mobile/performance and release acceptance remain separate gates. See the local verification report.


## ISS-003 bounded coherent-acquisition recovery — 2026-10-17

The user's explicit commit/push and ISS-003 fix request authorizes this bounded client repair.
Keep the exact approved source URLs, byte-equality contract, all size/hash/ZIP/schema/quality
limits and collection-date uncertainty. Permit at most one fresh limit/range/full transaction
only after a valid in-bounds pre-body header mismatch whose body was successfully cancelled
without abort. Do not retry ordinary HTTP, body, size, cancellation or permission failures.
Preserve numeric mismatch history through recovered success or final rejection; do not log
cookies, credentials, request bodies or source records. No cache workaround was adopted because
no-store reproduced the mismatch. Provider-internal and historical attribution remain unproven.
The persistent live mismatch and original freshness uncertainty stay open, with no false closure.


## TASK-008 conservative initial quality policy approved — 2026-10-18

The user approved the exact three inputs in `reports/calibration-2026-10-16-approval-packet.md`:
`ValidationPolicyV1` revision `task-008-calibration-2026-10-16-v1-proposed`, its exact 23-ID
allowed-empty list, and the 2026-10-16 initial baseline (195 categories, 2,951,024 records).
Canonical SHA-256 values remain `090973f79398f45d52262958e2887497652cec13b4d95b608eb84c691070feff`
(policy) and `9234ed3297166a08b500356ac01f5bcd150276c04a2bdd129d399fa0bdc6b183` (baseline).

Ruling: preserve the exact approved revision, including `-proposed`, and retain the immutable
historical proposal artifact; adoption is recorded separately. Renaming would change both
approved objects and their hashes. Use `publication/validation-config.json` for non-publishing
acceptance; enabling the workflow entry point remains TASK-009/010 work.

The user accepts conservative initial gating: 79 nonempty categories reject any count change,
first population of an empty baseline requires review, and the compact-size budget has only
176,253 bytes of observed headroom. Limits are an observed envelope, not a confidence interval
or source-freshness assurance. Future changes require evidence and explicit approval. Collection
date remains the only approved date basis; source coverage is unverified. No publication or
release approval is implied.

## TASK-009 operational recovery design approved — 2026-10-19

The user approved the [operational/recovery design](../docs/superpowers/specs/2026-10-19-task-009-operational-recovery-design.md)
and selected its GitHub Release backup recommendation. Accepted design: site URL
`https://internalforces.github.io/open-store-searcher/`, the corresponding `/release.json`,
source resource ceilings536870912/3000000/120000, a separate default-off schedule gate,
complete hash/provenance-bound Release assets plus a local copy, current-main trusted
restoration and complete public reconciliation. Exact approved quality/baseline/status-pair
objects remain unchanged. The dated configuration proposal retains its original metadata;
this decision adopts its configuration values without activating publication.

The [detailed implementation plan](../docs/superpowers/plans/2026-10-19-task-009-operational-recovery.md)
was subsequently approved by the user on October19, preserving subagent implementation
followed by independent review. Design approval is not authority to mutate remote settings, publish
assets/tags, push/merge, dispatch/approve a run, deploy/recover, enable recurrence, relax quality
or substitute retained data. The latest complete source remains quality-rejected. TASK-009
stays active and TASK-010 stays paused; no release/performance/hosted gate closes.

## TASK-009 operational design implemented locally — 2026-10-19

This records implementation of the already user-approved design/plan; it introduces no new
product decision. Use approved Pages destination/resources, separate default-off schedule hold,
GitHub Release complete backups and current-main trusted restoration. Preserve original tar,
full inventory and actual gzip binding. Current-main registry authority requires independent
successful deployment history, complete public equality, exact asset redownload and review;
proposed backup output alone is insufficient. Keep each successful complete backup registered
before another publication. No registry entry or remote resource was created. The October19
rejected source and October16 retained local proof are not selected publication candidates.
[Design](../docs/superpowers/specs/2026-10-19-task-009-operational-recovery-design.md) and
[operator gates](../docs/deployment.md) retain separate source/quality, performance/release,
code delivery, setup, dispatch, exact deployment, archive and recurring-operation approvals.


## PR #34 first-attempt artifact contract enforcement — 2026-10-21

The final review found that same-run reruns could leave ambiguous fixed-name artifacts. Enforce
the existing fresh-run/single-candidate contract with a first executable native run-attempt1
guard in both initial-import jobs. Keep fixed artifact names, no overwrite and existing
permissions rather than introducing attempt-specific names, deletion or broader access. Retry
uses a new separately authorized manual workflow_dispatch and fresh candidate review. Final
public404/main/binding-clock guards preserve the existing current-main/24-hour contract. This
is an implementation clarification of II-06/07, not a source/quality/architecture approval.
Evidence: [PR34 final review](../reports/review-2026-10-21-pr34-final.md).

## TASK-009 waiting disposition authorized — 2026-10-22

The user's explicit status-clarification/completion request authorizes moving TASK-009 from
active execution to awaiting materials and action-time approval, outside the active implementation
slot. This completes only the administrative disposition. Preserve all source/design/quality
approvals and implementation; TASK-009 itself remains incomplete for II-10/hosted AC-009-4/5.
TASK-008 is complete, TASK-010 stays paused, TASK-021 gated and TASK-027 unactivated. Resumption
requires an explicit transition with an available slot and the applicable evidence/approvals;
this grants no source upload, settings, dispatch, deployment or release approval.
See the [waiting register](../reports/status-2026-10-22-task-009-waiting.md). This supersedes earlier active-task
start guidance, without changing architecture, policy, public interfaces or historical evidence.

## Selected Prism Glass visual direction — 2026-10-22

Status: Visual direction selected by the user; detailed design is proposed for review.

The user selected concept 01 from the three generated bright multi-panel prototypes and
requested design/documentation. Preserve its pearl/cyan/lilac glass surfaces, luminous blue
search and separate result/detail/evidence panels. The selected image and exact content,
responsive, motion and safety rules are bound in the
[design specification](../docs/superpowers/specs/2026-10-22-prism-glass-dashboard-design.md).

The design recommends local CSS/SVG, existing Preact state and explicit candidate inspection,
without photos, history, favorites, registration/personal fields, new URLs or dependencies.
Those precise behavioral/token choices are designer recommendations pending detailed design
review. This records no implemented architecture change and grants no deployment, commit,
push, merge, policy/baseline or release approval. TASK-027 remains proposed.

## TASK-027 activation authorized after handoff integration — 2026-10-22

The user requested commit/push of the prepared local state, PR creation, main integration and
TASK-027 activation. Integrate the TASK-009 waiting disposition with the retained Prism Glass
reference/design, then TASK-027 owns the sole active slot. Start with detailed design confirmation
and the implementation plan; do not infer acceptance of every proposed design detail or commence
product code in this documentation delivery. TASK-009 remains incomplete outside the slot,
TASK-010 paused and TASK-021 gated. No deployment/source-upload or quality-policy approval follows.

## TASK-027 detailed design accepted — 2026-10-22

The user explicitly approved the concrete Prism Glass design after execution intake and requested
continuation. This accepts its responsive composition, tokens, bounded motion, explicit candidate
inspection/focus return and image-to-product exclusions as the implementation basis. The prior
visual-direction-only scope is superseded for detailed design acceptance. The four-task
[implementation plan](../docs/superpowers/plans/2026-10-22-task-027-prism-glass.md) is prepared and
self-reviewed; human plan review and execution-method confirmation remain pending. No product
code, policy, dependency, public interface, remote action, deployment or release gate is approved
or completed by this planning record. Existing task dispositions remain unchanged.


## TASK-027 execution and explicit model routing — 2026-10-22

The user confirmed continuation after the implementation-plan handoff, specifying GPT-6.1
Sol/high for implementation and GPT-6.1 Sol/xhigh for independent review. This supersedes the
plan's initial Luna/high implementation and Sol/high review recommendation. Execute the four
units sequentially with task-scoped spec/quality review and a final whole-diff review, preserving
the approved scope and all operational/remote approval boundaries.


## TASK-027 bounded verification rulings — 2026-10-22

- Replace only obsolete full-card-count assertions with separate summary/detail assertions,
  preserving complete counts, partial-snapshot and failure evidence. Risk if wrong: a weakened
  count could conceal a missing candidate. Task3 independent review checked this boundary.
- Preserve exact measurement bytes as `.json.raw` and use parsed-equal Biome-formatted `.json`
  reading views so actual delivered artifacts pass repository formatting. Risk if wrong: sample
  changes could invalidate comparison. Original raw hashes and parsed equality are verified;
  no formatting exclusion/configuration is added.
- Give only new multi-scan browser matrices a120s total timeout, retaining existing5s assertions,
  all scans, retry/failOnFlaky rules and performance budgets. Risk if wrong: a hung new matrix
  may wait up to120s. Original timeout/failure evidence remains, and this does not waive either
  strictdefault or manualAT acceptance. The existing product/runner defaults are unchanged.

These are test/evidence implementation judgments, not new source/status or deployment policy.

Final review representation followup: preserve the exact reviewer Markdown in a deterministic
gzip archive and normalize trailing whitespace only in its public reading view. Risk if wrong:
review bytes or findings could change; verified decompression reproduces the original SHA256,
and the normalized view changes no verdict/content. This repairs documentation whitespace only.


## TASK-027 delivery and proposed TASK-028 direction — 2026-10-22

The user explicitly authorizes branch commit/push and PR creation, superseding the prior local-only
limit for this delivery. Keep the PR draft while required acceptance is incomplete; no merge or
deployment authorization follows. The user separately requests planning for less AI-styled UI
and animation. Register proposed/unactivated TASK028with restrained Prism materials and purposeful
short feedback as coordinator recommendations, preserving product truth and all current gates.
Exact visual/motion approval and active-slot authority remain future decisions; no product code
or current approved design is changed by these planning records.


## TASK-027 actual AT acceptance before merge — 2026-10-22

The user explicitly chose unlocking and actual VoiceOver verification before the authorized
PR37 merge. No acceptance-contract deferral is adopted. Human-assisted current-source speech
observations close the previously unavailable manual criterion after independent review;
normal exact-head CI/review and protected integration still apply. Restore the complete
consented temporary test's original VoiceOver-off baseline and retain caption preferences.
The follow-up TASK-028 remains proposed/unactivated; no design, policy or operational gate is
changed by TASK-027 completion. See [final manual evidence](../reports/manual-2026-10-22-task-027-voiceover-final.md).


## TASK-028 activation and delegated design finalization — 2026-10-23

The user explicitly requests TASK-028 activation, design finalization and implementation. Adopt
the already reviewed restrained Prism proposal: neutral #F7F8FA/white surfaces, #202936/#4B5563
text, retained #2456E8 action/status/focus policy, 16/12/8px corners, compact prism identity,
120ms hover/80ms press/160ms accepted-action/180ms selection feedback and static first paint.
These exact values are the implementer's calls under delegated finalization. No classification,
content, focus, search, data transport, public interface or dependency changes are authorized.
The activation explicitly changes sequencing; TASK-027 residual actual-speech evidence is retained
without a waiver. TASK-009/010/021 remain waiting/paused/gated. No deployment is included.


## TASK-009 verified source adoption — 2026-10-23

TASK-009 is the sole active implementation/operational task. The user explicitly requested
TASK-009/010 completion, resolution of prerequisites and real-data connection, and then approved
the Chrome ChatGPT local-file access change. TASK-028 is paused outside the slot with its prior
acceptance gaps retained; PR38 is merged. TASK-010 follows TASK-009 sequentially.

The exact October16 source was recovered and hash-verified, published as Release421355167 at
tag `initial-source-seoul-2026-10-16` → `cd16e7c4dd84d6c8520399f3a7ffb72cc88f167a`.
Actual archive667614415 and observation667616298 passed complete production-downloader
verification in Ubuntu run39884746237/attempt1 at `1e92b7d`. The source registry in this
changeset selects those exact verified assets. Approved policy, baseline, reviewed pairs and
configuration bytes remain unchanged. Collection stays October16; coverage remains null/unverified,
and the seven-Seoul-calendar-day warning applies from October23.

This closes source availability/public transport verification only. Actual candidate preparation,
full-data/mobile/performance acceptance, protected publication, complete public reconciliation,
durable backup/recovery and independent final task acceptance remain. No Pages/schedule variable,
deployment setting, operational import/refresh/restore dispatch or deployment is enabled by this
change. TASK-009/010 and TASK-021/release/milestone gates remain incomplete. AC-010-5 requires
actual thirty-day evidence. Earlier waiting/no-source/upload-withheld snapshots below are historical.

See [the source-adoption evidence](../reports/test-2026-10-23-source-adoption.md) and
[independent review](../reports/review-2026-10-23-source-transport-verification.md).

## TASK-009 hosted preparation checkpoint — 2026-10-23

TASK-009 is the sole active task; TASK-028 is paused with prior acceptance gaps retained and
TASK-010 follows sequentially. PR39 merged at `bc7c3d3a43580084e6a1c7f3684c48b84cf802ca`.
Exact-main Verify39888449925 passed1,432Vitest/92browser/20accessibility/102Node checks.
Actual initial-import39888491724/attempt1 on that main completed/success: production staging
consumed195categories and exactly2,951,024rows, checked unchanged quality/baseline, built and
verified the complete site/tar, uploaded candidate12473849713 and metadata12474407680, then
rehashed/bound the same-run tar. The deploy job was skipped. No Pages setup, publication flag,
environment approval, public deployment, recovery authority or recurrence was changed.

Raw tar is691824640bytes/SHA-256
`67c29ff7ca453b2f4bc50f5372409e7f00c17cfa9e19924672de09c15da6ab8f`;
inventory binding is `eb177c5df45b231d6fa77de4fa45ef57a5ae1f80f0d6bf21aeab0577fbfe667b`.
Prepared2026-10-23T02:35:18.721Z, expiry exactly24hours later. Collection remains October16,
coverage null/unverified and age>=7Seoul-day warning applies. Runtime/configuration hashes
remain approved. No independently extracted metadata ZIP or site file count/total bytes is
claimed: the browser helper timed out; actual hosted code/log evidence and service metadata
are recorded separately. Independent preparation-only review is Approved, zero findings.

The approved initial-import design explicitly retains physical/mobile/hosted full-data
performance before first deployment; this work supplies no exception. II-10 still needs actual
publication/public-byte equality, durable backup/redownload/adoption and expired-original-artifact
recovery. TASK-010's actual30-day reliability is a later acceptance gate, not a first-publication
prerequisite. No task or milestone is marked complete. Earlier pending/no-source/active-TASK-028
snapshots are historical. See [the current preparation acceptance](../reports/acceptance-2026-10-23-task-009-preparation.md)
and [machine bindings](../reports/task-009-2026-10-23/hosted-preparation.json).
