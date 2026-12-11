<!--
Purpose:        Track known bugs, technical debt, unresolved risks, and workarounds
Owner:          Debugger / Reviewer
Update Trigger: When a bug or debt is found, a risk changes, or an issue is resolved
Harness Version: 1.1
-->

# Known Issues — open-store-searcher

## November 7 Pages tar unavailable for recovery — 2026-12-11

The candidate and metadata artifacts have expired. The inventory was recovered and all public
files matched. The original 691,834,880-byte tar remains missing from the locations searched,
blocking AC-009-5 backup preparation. The [verification report](../reports/verification-2026-12-11-task-009-publication.md)
records its exact SHA-256 and the evidence retained locally.

## First public browser load failed once — 2026-11-07

After successful Pages run `42342079496`, the public shell opened in desktop Chrome but the
first data load entered the error state and kept search disabled. One in-app retry completed
with zero exclusions and passed the fixed name, detail and empty-result checks. The root cause
and repeatability are unverified. See the [session evidence](session.md).

## PR42 retained collection pause and scratch follow-up — 2026-10-28

Run40651993497 ordinary Ubuntu verification passes, but mobile address819/838.9ms samples
remain failures after comparison reuse. Workspace reuse now removes repeated record-sized
buffer allocations; separate active leases and finally-clearing preserve query isolation.
110search tests and complete-source56-query parity pass. Actual new-head hosted evidence,
broader performance/publication/recovery gates and four local runtime/tool failures stay open.
See reports/ci-2026-10-28-pr42-address-ranking.md; no earlier failed sample is erased.


## PR42 address allocation and hosted performance — 2026-10-28

Run40647644280 retains mobile address failures up to1341.4ms with correct full counts and
zero query-time requests/browser errors. Query-local comparison/rank flags reduce detailed
scoring allocations; full-page oracle tests pass. Actual exact-head browser CI is still required.
Keep every earlier failed sample and the broader mixed-query/publication/recovery gates open.
See reports/ci-2026-10-28-pr42-address-ranking.md. Local Node22/macOS retains four known failures.


## Remaining performance and local verification limits — 2026-10-27

TASK-009 preparation is reduced in bounded Node diagnostics, but mixed searches remain
781.8–802.2 ms and no new browser/mobile/hosted performance acceptance exists. Retained raw
profiles include the intermediate833.5–841.2 ms regression. Warm691MB transfer and original
full readiness/browser memory remain open. The old10-candidate negative fixture is not empty;
a separate fixed fixture is now source-verified0/0. Physical testing remains user-skipped.

Local Node 22.22.3/macOS full verification has1,435 pass/4 fail: Node 24.19.0 pin, two approved-Linux
Info-ZIP checks and GNU tar packaging. Operator63 pass/36 fail reflects unsupported bsdtar.
No assertions, skips or platform policies changed. Ubuntu PR CI is the canonical check.
Owner: Implementer / Performance Engineer; performance/publication/recovery gates remain open.


## TASK-009 cloud full-data performance gaps — 2026-10-25

Exact-main full-source diagnostics retain all2,951,024rows but do not pass the500ms search gate.
Desktop district/name take659.9–673.2/586.7–598.0ms; mobile-emulated district/name take
886.4–964.9/686.4–720.7ms. Additional emulated misses and the1,858ms negative-intent outlier
are retained. This is a different host/browser from the October23Mac observations, not proof
of a code regression or actual phone performance. Worker throttling is not independently verified.

Readiness takes105.8–108.4seconds, of which90.5–92.8seconds are measured Worker preparation.
Instantaneous browser PSS is3.14–3.33GiB. Warm navigation still requests nearly691MB; no full-data
cache-hit or peak-memory claim follows. Profile phases before selecting an optimization.
The original `absent` fixture actually returns10candidates. Its source-bound raw evidence is
preserved; the helper label is corrected to `absence-intent`. A true empty-result case is unmeasured.

Current canonical hosted Verify passes. Local Debian `/usr/bin/unzip` lacks `-O UTF-8`, causing
two integration failures; the approved Ubuntu tool in private scratch enables actual replay
without changing production code, test expectations or system tools. Pinned browser download
is403blocked, while supplementary installed Chromium passes66UI/a11y tests. Physical-device
access and independent final performance/publication acceptance remain open. See
[evidence](../reports/performance-2026-10-25-task-009.md).

## TASK-009 performance risk after search follow-up — 2026-10-23

Local corrected-observer full-data search observations now remain below 500ms in all 24 samples,
including a 393x727 desktop viewport; max 365.2ms. The prior broad/address misses remain historical
evidence, not a current physical/mobile pass. Complete ranking/counts and page evidence match
for 55 source-bound queries; only two source/test files change.

An intermediate repeated-marker timing wait introduced observer overhead. All affected samples
and tool timeouts are preserved; the fresh exact-attribute observer avoids that expression.
No source data, candidate or failed sample was discarded. The same three local GNU-tar/Info-ZIP
failures remain, with supported Ubuntu verification still required for the final follow-up head.

A fresh device inventory exits 1 with a CoreDeviceService diagnostic. Actual phone CPU/memory/
network, hosted full-data performance, controlled load/LCP and browser memory remain unresolved.
No publication or performance waiver follows. See
[dated evidence](../reports/performance-2026-10-23-task-009-search-follow-up.md).


## TASK-009 full-data performance remains unresolved — 2026-10-23

Fresh exact-source desktop App measurements retain 2,951,024 rows and all candidate counts.
The bounded cooperative-checkpoint proposal reduces unnecessary task scheduling, but broad
searches still take 675.6–757.8ms and the partial-address sample 564.3ms through two frame
opportunities, exceeding 500ms. Loading began hidden and is uncontrolled. Physical-device
inventory is inaccessible through the current CoreDeviceService connection; no physical/mobile/
hosted performance pass or waiver exists. Continue profiling before any larger optimization.

Local complete tests retain the same three baseline failures: macOS tar lacks GNU
--hard-dereference, and two Info-ZIP adapter tests reject the local filename environment.
Do not skip them or replace the approved production collector. Canonical Ubuntu verification
remains required. See [dated evidence](../reports/performance-2026-10-23-task-009.md).


_Last updated: 2026-10-22_

## PR37 hosted counter failure attributed — 2026-10-22

After the locally approved baseline repair, exact-head4c55774 GitHub review completes with
no findings but Verify39795194051 fails91pass/1flaky WebKit startup (all decoration first-pass).
The failed-host capture localizes the wait to the scheduled inner loader animation frame,
before any fetch;0drops and visible/focused state. No underlying scheduler cause is proven.
A bounded cancellable liveness correction is being diagnosed. Earlier initial CLS remains
unattributed; no retry-to-green or policy relaxation. See the host-capture report below.
The preferred two-frame path now has35ms cancellable alternatives per phase, with once/late/
abort cleanup guards. Local51tests, type/style and8first-attempt startup/recovery browser
cases pass; independent source/test review is Approved. Fresh performance passes all49gates
with152current bindings; independent measurement review is Approved. Exact-head CI/review
are still required.
This removes the sole frame-notification dependency without attributing
the browser's scheduling behavior. Previous refresh performance retains150/152 matching files.

Verify39791048517 on b3d1033 fails91browserpass/1flaky after passing static/1,425unit tests.
Captured native event order places the detail effect's first start after the baseline; there
are no duplicated related starts or dropped animation entries in this failed attempt.
An exact-once native-start test precondition is locally verified (four first-attempt engine
passes) and independently Approved; no production cause is inferred. See the
[baseline correction](../reports/test-2026-10-22-pr37-animation-baseline.md).
Earlier WebKit5s and initial non-input CLS failures remain unresolved even though they do not
recur in this observation. See [current capture](../reports/test-2026-10-22-pr37-ci-observation.md).
Exact b3d1033 GitHub review completes with no findings. New correction-head CI/review, affected actual AT and final
acceptance remain open; the human cannot enable VoiceOver now. No main merge or deployment.

## Earlier PR37 exact-head CI follow-up — 2026-10-22

Current pushed source/head:5524090793ffcffcabc8d81dc2925ea0a42d7fe5, PR37 open/unmerged.
[Verify39778033230](https://github.com/internalforces/open-store-searcher/actions/runs/39778033230)
attempt1 fails failOnFlaky:1425tests/59files and static/build pass;91browserpass plus one WebKit
startup-batching case passes only on built-inretry1. Axe/packaging not reached. Previously observed
nondeterministic startup failure, cause unresolved; do not call it proven main/external behavior.

One isolated diagnostic and three predetermined two-worker startup/map pairs pass first attempts,
but cannot establish the hosted5s cause. Earlier diagnostic collection errors are retained separately.
No tracked product/test/config change follows. Source152 bindings remain current. Independent
review supported exactly one unchanged-head canonical fresh observation. Attempt2/job119835178890
also fails: static/1425tests pass;89browserpass+3flaky (WebKit startup requests0/2; WebKit recovery
submit disabled; Chromium decoration layoutshift0.028657389322916667). All pass on built-inretry;
axe/packaging unreached. Further canonical reruns STOPPED. Startup/initial geometry diagnosis
continues; preserve both failed attempts and do not claim passing diagnostics repair them.

GitHub review request6340664201 is still running; independent Sol/xhigh code/test/performance
approval remains scoped. Affected actual pending-refresh VoiceOver is unperformed because the
human cannot restart it now. Explicit actual-verification-before-merge condition remains, as do
final acceptance, exact-head CI/review and original-thread/protected-main gates. QA tab/server are
stopped; no settings changed during this attempt. TASK027 stays active; TASK028 unactivated.
Private paired outcome/summary and all attempts remain under the task's .superpowers/sdd folder.
Test-only hosted failure-observation preparation now follows the inconclusive full92 local
run (91pass/1flaky animation counter; all targetedWebKitfirst-pass). Type/style/92collection and
all7asset equality pass; all152 measured inputs still current. Independent observation review
is Approved for hosted capture only. Both failed WebKit smoke commands/provenance limits are
retained; no clean runtime-suite, PG15 or AT acceptance is inferred. See [CI observation evidence](../reports/test-2026-10-22-pr37-ci-observation.md).
This handoff update follows the pushed checkpoint and is not a product/source change.

## TASK-027 final-review correction and remaining AT gate — 2026-10-22

Final GitHub review on PR37 head3c67280 found P2 retained-data refresh pagination blocking.
TASK-027 is reopened as the sole active task. The minimal result-busy correction and two focused
regressions have independent Sol/xhigh code/test approval; pinned workspace32/type/style/build
and fresh all-budget performance pass. The new performance report binds all152 current files;
old source8ed3ddb acceptance and its150/152 remaining matching hashes are historical.
See [current correction evidence](../reports/test-2026-10-22-pr37-refresh.md).

The human cannot restart VoiceOver now. Only the changed pending-refresh paging state lacks
actual speech verification; prior normal-flow observations have a reviewed carry-forward bridge.
The user's explicit actual-verification-before-merge condition remains mandatory. No AT waiver,
current-head full CI/review success or merge is claimed. The owned QA tab/server are stopped;
VoiceOver/Utility inventory shows not running and no settings changed during this attempt.
Commit/push and fresh CI/review remain authorized preparation. TASK-028 is proposed/unactivated,
TASK-009 waiting, TASK-010 paused and TASK-021 gated. No deployment or handbook work occurs.
Earlier completion and delivery statements below retain only their original checkpoint scope.

## TASK-027 verification acceptance resolved — 2026-10-22

Canonical hosted Verify39757243712 on `d4f9b9e` passes the normal full command and packaging
(1,423/92/20 plus101), resolving the missing required-default pass. The human subsequently
starts VoiceOver and confirms current-source repeated-search, inspection/return and both
page/range announcements without decorative speech. [Final manual evidence](../reports/manual-2026-10-22-task-027-voiceover-final.md)
and [independent final acceptance](../reports/review-2026-10-22-pr37-final-acceptance.md)
resolve I1/PG-15 and I2/PG-10 within TASK-027. No product defect, timeout relaxation, policy
waiver or production compatibility claim is inferred. Original outcomes below remain historical.
The complete delivered-artifact formatting failure is corrected with raw bytes preserved;
full-inventory pinned checks pass. Final documentation-head integration checks remain separate.

### Prior verification limits (historical)

The local CUA attempt could observe the macOS VoiceOver Settings switch and restore off, but
could not obtain an executing VoiceOver/caption output surface. The caption setting remained
at its original checked value; utility and Settings apps were quit. Manual PG-10 therefore
remains unverified, separately from actual Chrome200% zoom, native AX and keyboard/focus proof.
See [the bounded AT attempt](../reports/manual-2026-10-22-task-027-assistive-technology.json).
This is an environment/evidence limit, not a diagnosed application screen-reader defect.

The pinned container exposes8 CPU entries with a2-CPU quota. Strict default-parallel browser
runs have reported WebKit startup flakes under the existing5s deadline; failOnFlaky correctly
rejects them. Serialized diagnostics retain assertions, retry/flaky policy and deadlines.
Final delivered-state default `verify:full` exits1 after successful static/1,423coverage/build/
quality stages:91/92 browser cases pass; WebKit all-pagination startup fails the existing5s
assertion on both attempts. The unchanged single-worker full profile passes92/92browser and20/20accessibility without
retries/flakes; Task4 code-quality review is Approved, while its ImportantPG10/15 acceptance gaps and acceptance Request Changes remain open.
Fresh whole-branch code-quality review is Approved with no implementation defect. Original static logs contain AppleDouble diagnostics; bounded
runner-only backup/cleanup and same-source lint/format checks remove those errors, retaining two
pre-existing useTemplateINFOs. No source or policy changed.
Results remain separate; no runner policy or product budget is relaxed. PG15 remains open.

## TASK-009 initial-import local evidence — 2026-10-21

No new unresolved production defect was found by Task 7's actual retained-source proof,
all-file artifact/preservation audits or pinned 1,366 / 68 / 20 +96 Node checks. The earlier cross-task
empty operator-file binding issue was fixed and independently rereviewed before this proof.
Task 7 independent scoped spec/quality review is Approved; final independent whole-diff review is Approved for local technical delivery. ISS-003 upstream/source coverage,
full-data/physical/mobile performance, hosted/public publication and durable recovery gates remain
open. The selected historical source does not resolve daily live-policy/freshness risk. Both
registries remain inactive and routine operation paused; see
[current evidence](../reports/test-2026-10-21-task-009-initial-import.md).

## Active Bugs

| ID | Severity | Description | Found | Owner |
|---|---|---|---|---|
| ISS-001 | High | macOS bundled Info-ZIP and Homebrew Info-ZIP 6.00_8 transform UTF-8 Korean filenames in the official Seoul ZIP inventory, so the exact schema contract cannot be accepted locally | 2026-08-28 | Architect / Implementer |
| ISS-003 | Medium | Provider range/full representation inconsistency reproduced; bounded client recovery and numeric diagnostics added, but the live two-attempt check still rejects and upstream cause remains open | 2026-10-03 | Researcher / Debugger |

## Technical Debt and Unresolved Risks

| ID | Description | Impact | Target resolution |
|---|---|---|---|
| DEBT-002 | ADR-009 permission coverage and TASK-005 delivery, schema, integrity, and entry-date contracts are verified, but conservative data as-of derivation remains undecided | Production publication remains prohibited until freshness semantics and later validation gates pass | M1 / TASK-008 |
| DEBT-003 | Atomic preservation method for the last known-good data is undecided | A failed refresh could regress the service | M1 / TASK-009 |
| DEBT-004 | Resolved for TASK-013: reviewed 25-district restaurant snapshot and independent source replay | Source 98/100 and synthetic 28/30 meet the bounded >=90% criterion; all-category accuracy is not claimed | Verified 2026-09-05 |
| DEBT-005 | No reviewed Seoul count/missing-value baseline or JSON budget exists; ADR-014 proposes explicit policy with no defaults | TASK-008 production acceptance cannot pass before measured evidence and reviewed limits | M1 / TASK-008 |
| DEBT-006 | Recorded source PRD path is absent on this Windows host; repository PRD-name search found only traceability | Exact source-PRD design acceptance cannot be claimed; user was asked for the current location | TASK-008 design |
| DEBT-007 | Current Windows host fails the real collector environment gate; no WSL installation or retained Actions archive exists | Cannot collect accepted production calibration observations here until approved Linux access/setup is available | TASK-008 evidence collection |
| DEBT-008 | TASK-008 calibration needs row observations, while accepted ADR-014 defers production row-parser integration to sequential TASK-009 | Requires an explicitly reviewed observation path or ingestion-prerequisite scope decision; schema-only probe cannot supply row metrics | TASK-008 completion |

TASK-008 implementation confirms DEBT-002 remains unresolved: the two sampled official dataset pages
still state daily D-2 coverage, but do not prove complete archive source-cut or timezone semantics.
No production row parser exists. Proposed validation fixtures must remain synthetic; TASK-009
must provide reviewed production ingestion and serialized-artifact binding before integration.

TASK-008 independent review found sparse-array header/policy bypasses and impossible baseline
collision participation during implementation. Both were reproduced and fixed before delivery;
regressions and malformed-policy precedence cases pass. No new unresolved code bug was identified.

TASK-007 verification introduced no new known bug. Windows retains two existing Info-ZIP
integration skips; all status-mapping tests execute. Category-specific detailed vocabularies remain
intentionally uninterpreted under ADR-013. Any later refinement requires official evidence and
human approval; production status-distribution validation remains TASK-008.

### ISS-001: macOS Info-ZIP transforms official UTF-8 entry names

- Severity: High
- Found: 2026-08-28
- Reproduction: List the verified 215,968,197-byte official Seoul archive through either
  `/usr/bin/unzip -Z1` or Homebrew Info-ZIP 6.00_8 on the current macOS host.
- Root cause: Both local Info-ZIP builds emit transformed Unicode representations for entries whose
  ZIP metadata identifies UTF-8 Korean filenames; other archive readers preserve the names.
- Impact: Exact one-to-one matching against the 195 approved permission titles cannot be accepted
  from this host. The collector now detects the incompatible signature before contacting the
  provider and returns `environment_unavailable`.
- Temporary workaround: Run the committed manual probe on the approved Ubuntu 24.04 environment
  with a compatible Info-ZIP build. Do not normalize or guess transformed names.
- Permanent fix direction: Use the verified compatible Ubuntu 24.04 Info-ZIP 6.0-28ubuntu4.1
  environment for contract probing and future automation; retain the fail-early capability gate.
- Related FR and tests: FR-13; `src/pipeline/unzip-archive.test.ts`,
  `src/pipeline/discover-archive-contract.test.ts`, and
  `reports/probe-2026-08-28-seoul-archive-contract.md`.

### ISS-003: repeated transfer_incomplete calibration rejection

- Status: **Open upstream; client mitigation and diagnostic gap addressed.** Current range/full
  representation inconsistency was reproduced on 2026-10-17. The bounded live check still
  rejected both attempts, so no provider recovery or new accepted archive is claimed.
- Severity: Medium. Found: 2026-10-03. Owner: Researcher / Debugger / Implementer.
- Historical evidence: the 2026-10-03, 2026-10-04 and 2026-10-09 attempts each retained only a
  126-byte rejection log, SHA-256 `5abed7ee788809bcd8fa39e81786e2df6962e8cad2a7ff058b62c1ebe0254075`.
  They contain the generic mismatch message, not numeric headers or server identity. Successful
  later collections do not establish the historical cause. Existing dated receipts remain intact.
- Reproduction: the same approved public archive endpoint reports 217,356,588 bytes in range
  evidence and 217,307,219 in full-response headers; a no-store diagnostic reverses those sizes.
  Both replies are ZIP responses, with no ETag or Last-Modified. Cache bypass is not a remedy.
  Two incompatible representations across requests are directly observed; provider-internal
  cache/load-balancer/deployment attribution is not proven, nor retroactively asserted for October.
- Client fix: retain sanitized numeric mismatch evidence. Retry at most once with a fresh limit,
  range and full-response transaction, only after a valid in-bounds pre-body mismatch and successful
  non-aborted cancellation. Persistent mismatch, malformed/out-of-bounds length, body/HTTP failure
  or cancellation still rejects. Exact byte equality, min/max, hash, ZIP and category checks remain.
  Observation rejection output now preserves mismatch history instead of dropping it.
- Actual validation: one non-publishing live collector invocation rejected two opposing mismatches
  in 410 ms and left zero staged files. Previous accepted data was not touched. Deterministic
  regressions verify successful transient recovery and all bounded failure/cleanup cases.
- Remaining action: obtain coherent provider representations or a provider-supported immutable
  version/coverage attestation, then revalidate within bounds. Do not waive equality or label this
  issue resolved on a successful unrelated collection. No provider contact/message was sent.
- Source freshness: generic daily/D-2 portal guidance does not bind a particular Seoul archive,
  timezone and complete 195-category source cut. The info endpoint returned a redirect, not an
  attestation. Original source freshness remains unverified; collection time is not substituted.
- Evidence: [diagnosis and verification](../reports/test-2026-10-17-iss-003.md),
  [sanitized diagnostics](../reports/diagnostic-2026-10-17-iss-003.json), and
  [independent review](../reports/review-2026-10-17-iss-003.md).
- Scope: the user's October 17 fix request supersedes the historical no-retry calibration rule
  only for this bounded client recovery. Recurring calibration remains paused. TASK-009/010/021,
  source freshness, publication/recovery and release gates remain open.

## Resolved

| ID | Description | Resolved | Resolution |
|---|---|---|---|
| DEBT-001 | Language, framework, package manager, and test tools were undecided | 2026-08-20 | ADR-004 approved TypeScript, Node.js, Preact, Vite, npm, and the test stack. |
| ISS-002 | One official ZIP filename used a hyphen where the audited portal title used `및` | 2026-08-29 | The user approved one literal alias to audited file-data ID `15045011`; tests reject unapproved or duplicate IDs, and the 195-entry contract passed exact reinspection. |

## Issue Template

### ISS-XXX: Title

- Severity: Critical | High | Medium | Low
- Found: YYYY-MM-DD
- Reproduction:
- Root cause:
- Impact:
- Temporary workaround:
- Permanent fix direction:
- Related FR and tests:

## TASK-011 review outcome — 2026-09-05

Independent review found coupled candidate/query validation, dropped Unicode hyphens and
uppercase entity notation gaps. All were resolved with failing-then-passing regression tests
and an Approved re-review. No new open defect remains. TASK-012 owns ranking and candidate
integration; TASK-014/015 own UI input/guidance wiring, so their end-to-end checks remain pending.

## TASK-012 review outcome — 2026-09-05

Review resolved erased original-record field types and a strict descriptor typing issue in the
browser sentinel. Parent verification corrected inherited sendBeacon instrumentation and literal
partial-address fallback, with regression evidence. Independent final review Approved; no new
open implementation finding remains. The intentionally bounded address grammar leaves unsupported
or ambiguous syntax low-confidence; realistic Seoul coverage/90% recall remains TASK-013 and
full-data latency remains TASK-018. These synthetic results do not close either production gate.

## TASK-013 measured search limitations — 2026-09-05

The unchanged accepted engine returns low-only results for fictional names `"별담문구"` and
`"신사동"` because their suffixes look like address components. Five identical licensing targets
cannot all appear in a Top-3 and correctly suppress primary selection. These five misses are
preserved in reports/quality-2026-09-05-task-013.json (25/30), not relabeled or filtered away.
A reviewed parser improvement and representative source-backed corpus remain required before
claiming the release criterion; TASK-013 stays active. No status-mapping defect was found.

## TASK-013 completion evidence supersedes the initial quality deficit — 2026-09-05

The earlier 25/30 and missing-source notes are historical. Query/address interpretation corrections
now preserve the same synthetic labels at 28/30 and the reviewed source corpus at 98/100. The
source sample was deterministically selected before scoring and independently replayed, including
all declared collision/core competitors. Thus DEBT-004's fixture-location/source-evidence gap is
resolved for this bounded task. Remaining intentional misses are tied licensing IDs and ambiguous
historical-road annotations; no unsafe status inference or relaxed conflict veto is introduced.
These results do not establish all-category or full-dataset performance or overall release approval.


## PR #14 regressions resolved — 2026-09-05

R1 address-only parenthesized locality loss, R2 unchecked source corpus/audit digest mismatch,
and R3 adjacent floor/unit ambiguity were reproduced and corrected. Twelve additional test
cases cover the regressions and valid-binding paths; reports/review-2026-09-05-pr14.md records
verification. Existing tied-ID and historical-road benchmark misses remain unchanged.


## TASK-014 review outcome — 2026-09-06

Independent review Approved; no new unresolved implementation defect. The UI defaults to
explicitly synthetic fixtures because source-cut and production publication remain gated.
TASK-015 owns loading/recovery/staleness, TASK-016 maps and TASK-017 full assistive-technology
flow. TASK-018 must resolve full-data candidate-list rendering and partitioning/performance;
TASK-014's six-record demo is not evidence for production-scale rendering or search latency.


## PR #15 review remediation — 2026-09-06

User authorized review fixes, commit and push. Resolved five findings: >=7 Seoul-day warnings,
shared midnight/focus/visibility clock, repeat live-region announcements, obsolete invalid
state clearing, missing-name fallback, and dataset-level provenance visible without cards.
The current user-provided ADR-015 boundary supersedes the older merged AGENTS wording;
aligned the invariant but preserved V1 pipeline helper behavior. No dependency/public schema,
source mapping, workflow, production deployment or handbook change.
Pinned verify:full passed 492 tests, 24 browser tests and 8 zero-violation axe scans.
Independent re-review Approved after 38 component tests and typecheck. Evidence:
reports/review-2026-09-06-pr15.md and reports/pr15-verification-manifest.json.
TASK-014 is complete again; TASK-015 is next and TASK-008 remains deferred/incomplete.


## TASK-016 accepted compatibility limitation — 2026-09-07

Naver HTTPS /p/search/{encodedTerms} has no verified official support guarantee in inspected
provider documentation. The user accepted this limitation with the bounded design. Tests verify
local URL generation and intercepted navigation only, not live provider matching/availability.
Revisit if the provider route changes. This does not weaken status or source evidence rules.


## Resolved: PR #17 nonportable evidence reference — 2026-09-07

FR-10 previously referred to .worktrees/task013-quality, which is absent in a fresh
checkout. Comment 3949635920 is addressed by repository-relative links to both committed
TASK-016 verification reports. Git-tracked target validation passed; no runtime defect.


## TASK-017 manual evidence gate resolved — 2026-09-08

The tall-card focus defect is fixed and covered in four browser projects. User-assisted
VoiceOver observations now pass all seven cases in reports/voiceover-2026-09-08-task-017.md.
CUA still cannot capture speech directly; user confirmations supply the manual evidence.
No rotor, measured announcement latency or other AT combination is claimed. This limitation
does not invalidate the bounded assisted matrix. No TASK-017 blocker remains.


## PR #18 review remediation — 2026-09-08

PR #18 comments 3953627026 and 3953627033 resolved: identical candidate identity and suppressed overlapping live guidance. Regression/full-check evidence: reports/review-2026-09-08-pr18.md. Changed speech has automated coverage; manual VoiceOver was not repeated.


## Open: TASK-018 measured search/rendering and production performance gaps — 2026-09-08

Owner: Performance Engineer / Implementer; TASK-021 must keep performance release acceptance
open until approved remediation and remeasurement pass. The TASK-014 assignment of full-data
rendering/partitioning to TASK-018 is not resolved by completing a bounded measurement audit.
See reports/performance-2026-09-08-task-018.md and its bound JSON.

On Apple M3 with Chromium Pixel 5 emulation and fourfold CPU slowdown, 1,000 same-district
address candidates take up to 1,478.4 ms to reach the measured display/paint opportunity.
At 50,000 synthetic records, common-name display takes 2,488.4 ms, no-match display 1,535.5 ms,
and diagnostic exact search alone 1,817.6 ms. These exceed the 500 ms target. Same-district
address queries at 10,000/50,000 candidates were not rendered above the 1,000-card harness
resource cap; their end-to-end result is unavailable, not pass. No product truncation exists.

Follow-up: design accessible bounded initial rendering with access to every candidate;
profile semantic-preserving search CPU improvements; evaluate real data partitioning when
source/publication contracts exist. Any interaction or delivery/interface change retains its
approval gate. Production scale, physical mobile devices and Pages/CDN performance remain
unverified. TASK-018 audit completion is not performance or release approval; TASK-008 remains
explicitly on hold. No subsequent task was activated or security/status behavior changed.


## TASK-018 optimization follow-up — 2026-09-08

The optimized report supersedes baseline search-cost estimates, not its production warning.
Mobile 50,000-record exact computation falls from 1817.6 to 146.6 ms; common-name display falls
from 2488.4 to 690.2 ms and absent-result display from 1535.5 to 69.8 ms. Three display cells
still exceed 500 ms, eight are unavailable above the harness's 1,000-card cap, and thirteen
pass. Mobile 1,000-record address display is 1410.8 ms. labTargetsMet and productionVerified
remain false. Performance Engineer / Implementer must address broad candidate DOM cost and
measure full production data before TASK-021 release acceptance. Index preparation at 50,000
mobile records is 2056.1 ms; partitioning still downloads all records. Current three-part
synthetic loading is implemented and tested, while production delivery stays with the existing
TASK-008/009/010 gates. TASK-008 remains on hold. Evidence:
reports/performance-2026-09-08-task-018-optimized.md and matching JSON.


## TASK-018 result-page performance remediation

The previously open lab display misses and eight unavailable search cells are resolved for
the user-approved 20-item pagination behavior. All 24 search cells and 16 applicable navigation
groups pass 500 ms. Mobile first-page maximum is 182.8 ms and navigation maximum is 46.9 ms.
This does not claim simultaneous full-card DOM rendering within 500 ms. ProductionVerified
remains false: all-data download/index preparation, production source-cut/publication and
physical-device verification retain their existing gates. Earlier issue measurements are
historical evidence. No remaining known implementation issue is inferred from these closed
lab misses. Evidence: reports/performance-2026-09-08-task-018-paginated.md in the working checkout.


## TASK-019 security review follow-up — 2026-09-09

No confirmed current-application vulnerability requires remediation. TASK-010/021 must review
actual Actions workflows and repository permissions when available (none exist in reviewed
b614838); TASK-009/021 retain production artifact limits/provenance/publication security gates.
TASK-020 retains public security-reporting documentation. These are deferred release checks,
not discovered exploits or a reason to resume held TASK-008. See the
[TASK-019 security report](../reports/security-2026-09-09-task-019.md). No architectural or security-policy decision changed.


### PR #20 evidence corrections — 2026-09-10

Three documentation/evidence findings are resolved: checkout-dependent FR-12 evidence pointer,
public transcript local-path disclosure and missing artifact-scan definition. Exact scan replay
and full verification pass; see reports/review-2026-09-10-pr20.md. Historical Git objects and
existing review comments may retain the former local path; no history rewrite was performed.
No new application vulnerability or architecture decision was introduced.


### PR #20 acceptance-record correction — 2026-09-11

The missing TASK-019 criterion/evidence matrix and incorrect external-link source citations
are corrected. No recorded approval waived actual Actions review, so AC-019-8 remains unchecked
and overall TASK-019 is deferred/incomplete in the backlog. See the
[acceptance record](../tasks/completed.md#task-019-acceptance-criteria-and-evidence).
This is a documentation/status correction, not a new application vulnerability or policy change.

## TASK-009 operational recovery gap — 2026-10-19

DEBT-003 is locally implemented/tested but remains open for hosted durability. The existing
workflow's one-day same-run artifact and current-main checks cannot restore after expiry or
main advancement. There is no retained-input or historical restore interface or automatic
post-deploy public reconciliation. Adding production config also starts daily preparation even
with deployment disabled. The [proposed design](../docs/superpowers/specs/2026-10-19-task-009-operational-recovery-design.md)
addresses those boundaries without bypassing main/environment protections. The user approved
the design and detailed plan with GitHub Release backup on October19; implementation/review
are underway. No remote permission or risk acceptance is adopted by that design approval.
The current complete source is blocked by exact existing quality limits, as recorded in
[operations evidence](../reports/operations-2026-10-19-task-009.md). That rejection is a working
safety gate, not authority to widen policy or a newly diagnosed validator bug.

## TASK-009/010 publication integration dependencies — 2026-09-12

TASK-009 owns resolution of the production serializer/identifier encoding, fixed partition
manifest, durable matching baseline/recovery state and candidate-to-byte validation contract.
The current internal Uint8Array transformation and synthetic browser loader do not define them.
TASK-008 coverage/policy/calibration evidence remains held, and cannot be fabricated to unblock
publication. See the [proposed transaction and acceptance matrix](../docs/superpowers/specs/2026-09-12-task-009-010-publication-design.md).
This is a known integration gap, not a confirmed security exploit. TASK-009/010 remain incomplete.

## Collection-date integration and verification gates — 2026-09-12

The user-approved collection-date mode removes the need to pretend source coverage is known;
it does not waive quality policy, bootstrap or resource calibration. The serializer/staging,
deployed-baseline binding and build/workflow foundation now exist. Earlier descriptions of
those modules as entirely absent are historical. No reviewed production config or hosted
verification exists. Production loading currently uses one fixed dataset asset; partition
sizing and real-data performance remain release work.

Two Windows WebKit E2E failures remain: candidate map-link keyboard activation and ordered
source/map-link focus. Both reproduce on unchanged ec6bb6f with pinned Node and the same
browser binaries; no product keyboard change or skip was added. Full verify:full remains
unsuccessful. Eight separate Windows quality-CLI path/junction failures were fixed and pass.
Owner: Tester / Debugger for Windows WebKit evidence; Release Manager for hosted gates.
Evidence: reports/test-2026-09-12-task-009-010.md. TASK-019 AC-019-8 remains unclosed because
Actions account/environment settings and independent review are unavailable.

## Publication runner and actual settings follow-up — 2026-09-12

Approved Ubuntu verify:full passes 638/68/20 in run 34691119664. Earlier full-verification
blocking notes are superseded; Windows WebKit still skips native anchors in a minimal HTML
reproduction (reports/webkit-link-focus-2026-09-12.mjs), with no product workaround applied.
The repository settings assessment found missing main/environment protection and a transitive
mutable first-party upload action. Proposed remedies are recorded, not applied; publication
remains disabled. See reports/security-2026-09-12-publication-settings.md. Owners: Security
Reviewer/Release Manager for protection and recovery; Tester for the Windows engine limitation.

## Source decoding findings — 2026-09-12

Resolved: Ubuntu default OEM conversion corrupts UTF-8 DOS-origin ZIP filenames. An exact
synthetic name/date/body regression failed before the explicit -O UTF-8 fix and passes afterward;
approved Ubuntu full verification passes 639/68/20 in run 34692123385.

Open: Native Node EUC-KR decoding does not preserve CP949 extension bytes. The actual glasses
category member passes Python CP949 decoding and its CRC but fails the current parser. Synthetic
81 41 is wrongly decoded as U+0081/U+0041 instead of U+AC02. Do not disable fatal decoding or
publish a partial archive. Proposed build-only iconv-lite support requires dependency approval.

Open: Some hosted source probes fail with UND_ERR_CONNECT_TIMEOUT at ten seconds. Local bounded
source diagnostics succeed, and one corrected hosted collection reached body parsing. This is
not evidence of reliable daily acquisition. Owner: Implementer/Researcher for CP949 support;
Release Manager for hosted reliability. See reports/research-2026-09-12-quality-resumption.md.

CP949 update: the user approved the decoder dependency; 909bb9b fixes synthetic extension
corruption with strict byte preservation. Full-source replay remains necessary before treating
the production ingestion prerequisite as resolved. See reports/test-2026-09-12-cp949.md.

Open production resource issue: 34692668848 exhausted the 6144 MiB heap after 127 categories
(1,723,957 parsed rows). Existing staging retains whole raw, transformed and display arrays;
production memory/partition work remains necessary. The research inventory now discards rows
after each category, but 34692888618 and its retry failed on provider connection before testing
that remediation against the source. Full validated metrics and a baseline remain unavailable.

## TASK-008 complete-source results — 2026-09-12

Resolved parser coverage: Ubuntu run 34692888618 attempt 3 completes all 195 categories and
2,939,947 rows with zero parser errors. The final bounded producer completes the same source
locally at 1,822,576 KiB peak Node RSS with a 2,048 MiB heap, retaining all global quality gates.
The old all-row/all-candidate staging implementation is replaced. Ubuntu replay 34695738766
at fbb2d65 completes all rows in 910,348 ms at 2,265,876 KiB peak Node RSS without increasing
the runner's existing memory configuration. Dataset and validation exactly match local results.

Open browser blocker: the 2,439,358,850-byte dataset crashes Chromium 151 during the current
single-file load on local HTTP. Streaming production output does not solve browser loading.
Owner: Architect/Performance Engineer for a reviewed static delivery/index design. No new
public contract or publishing configuration has been approved by this observation.

Open quality gate: exact source pairs 05 / "제외/삭제/전출" and 06 / "기타" account for
187,173 unknown pairs across 68 categories. They remain unverified and require explicit review;
23 observed empty categories also need review before policy adoption. One source observation
cannot establish daily drift limits. See reports/test-2026-09-12-bounded-source.md.


## PR #21 review remediation — 2026-09-13

PR #21 confirms another production blocker: the measured 2,439,358,850-byte single dataset
exceeds GitHub Pages' 1 GB published-site limit before HTML/JS/baseline overhead. The builder
now rejects oversized totals and preserves previous output; this is mitigation, not a delivery-format
solution. Owner: Architect/Performance Engineer. Approved compact/static delivery and measured
browser feasibility remain required. The two attribution/date-wording review findings are fixed.

Local macOS full verification encounters two unchanged native unzip tests: Apple unzip rejects
the approved Linux -O UTF-8 option. Source and tests match PR head 759db3a. Do not disable
these tests or relax the collector environment gate; obtain current Ubuntu CI evidence.

Ubuntu verification update: implementation 392b528 passes all 680 tests, 68 browser checks and
20 accessibility checks in run 34740089608. The Apple unzip incompatibility remains a local
platform limitation, not a regression introduced by the PR #21 corrections.


PR #21 third review: the bootstrap bypass of an existing deployed baseline is locally corrected.
Only an explicit release-descriptor 404 permits the reviewed initial baseline; normal refresh
continues to require deployed-state binding. See the third-review section of
[review evidence](../reports/review-2026-09-13-pr21.md). Current Ubuntu verification remains
pending; local verification has 690 passes and the same two unchanged Apple unzip failures.


PR #21 fourth review: baseline-only deployed descriptors and unchecked browser measurement
inputs are locally corrected. Exact descriptor entries and streamed dataset hash/length are now
required. Current local full verification has 712 passes and the same two Apple unzip failures;
current Ubuntu evidence is pending. Historical actual-data browser reports were not rerun or
retroactively verified. See the fourth-review section of the PR #21 review report.


Fourth-review hosted follow-up: 7a1dd37 passes Ubuntu Verify run 34746030961 (714/68/20).
Observation run 34746029824 fails twice with UND_ERR_CONNECT_TIMEOUT to file.localdata.go.kr:443
before collection. Runner/provider connectivity remains unresolved; no source contract change
is proven. See the fourth-review CI diagnosis in reports/review-2026-09-13-pr21.md.


CI connectivity follow-up: attempt 3 of run 34746029824 passed unchanged 7a1dd37; both PR checks
now pass. All 195 categories / 2,940,404 rows completed without parser errors and the report hash
was verified. This incident is recovered; future provider-network reliability is not guaranteed.
See CI observation recovery in reports/review-2026-09-13-pr21.md. Production quality/hosting gates remain open.


PR #22 corrects comment 3999130863: deployed release.json now names the actual digest-addressed
asset, and the reader rejects stale staging/unsafe/unbound paths. Actual small-site build tests
verify all descriptor file hashes and sizes. Production dataset size/browser feasibility remains
unresolved; this descriptor correction cannot make the 2.44 GB dataset deployable.


## TASK-008 compact delivery limitations — 2026-09-14

The complete original now fits a functional static research site and loads/searches locally.
Full-source desktop readiness still takes 48–49 seconds; warm HTTP cache did not prevent almost
all 198 MB of gzip payload from being transferred again. Sampled browser-process-tree RSS reached
4.56 GB, including old/new refresh overlap. These are local observations on a 16 GiB Mac, not mobile
or hosted guarantees. Physical/mobile full-source readiness and memory remain unverified; the
measured gzip payload alone needs at least 992 seconds at the existing 200,000 B/s lab throughput
before protocol/CPU costs (arithmetic lower bound, not a measured mobile run).

The pinned macOS full suite retains two native InfoZIP filename/stream failures in unchanged
`unzip-archive.test.ts`. The recovered local Ubuntu 24.04 ARM64 container passes all 754 tests and the complete browser/
accessibility suites with one worker. Default parallel WebKit produced two startup flakes; ten
baseline repetitions did not reproduce them. Preserve that limitation and strict flaky handling.
Hosted GitHub evidence remains unavailable; historical PR22 CI cannot certify this tree. Required
policy/bootstrap baseline, 05/06 review, production quality and release gates remain unresolved.


## TASK-008 operational gate reconciliation — 2026-09-16

Ordinary hosted CI is now verified: merged main `bac6dce` has the same tree as PR #23 head
`da9e63c` and passes 755/68/20 in run 34971716730. Earlier hosted-CI-pending notes are historical.
This does not resolve actual full-source mobile/CDN or public recovery evidence. The latest
scheduled refresh stops at absent reviewed `publication/config.json`, before collection and
publication; no Pages site, protected environment or deployed baseline is available.
See [hosted assessment](../reports/verification-2026-09-16-task-008-hosted.md).


### Actual-source mobile-emulated result and quality contract gap

The 2026-09-16 full-source run on current `da9e63c` measured 49.24 s readiness, 566.4 ms broad
district search (500 ms target exceeded), and 2.956 GB sampled browser-tree RSS. Page CPU was
throttled 4x; Worker CPU coverage was not established. A 200,000 B/s aggregate gzip observation
remained not ready at 60 s. Finite-window shell paint is separate from the retained late LCP
entry and complete readiness. See [measurement](../reports/performance-2026-09-16-task-008-mobile.md).
Performance Engineer / Implementer own further profiling and relevant target-device verification.
No product, privacy, completeness or performance budget was changed.

The validator unconditionally requires review for any positive unknownPairCount, so current
ValidationPolicyV1 cannot accept the observed 05/06 rows. The exact category-bound
[reviewed-unverified proposal](../reports/research-2026-09-16-task-008-quality-gates.md)
requires human approval before implementation; it preserves display statuses and all evidence.
Only two changed-archive observations exist in this packet, insufficient to infer numeric drift
limits. Original PRD access is resolved. Quality policy/bootstrap and hosted release remain open.


## TASK-008 reviewed-unverified contract disposition — 2026-09-17

The user approved exact category-bound 05/06 acknowledgment; implementation keeps raw pairs,
unknown counts and unverified display states. Explicit matching contract input resolves only
the known pair-review diagnostic. It cannot waive new pairs, arbitrary categories, numeric
policy or baseline approval. The prior statement that no acceptance contract exists is
historical. Numeric calibration, reviewed empty-category policy and baseline remain open.
The array extra-property strictness issue found during independent review was fixed with
a regression; no unrelated security policy or dependency change was made.

## TASK-008 calibration interval — 2026-09-17

The recommended ownership and 30-Seoul-calendar-day protocol are approved and active. The first
current observation is complete and distinct: 2,941,453 rows across all 195 categories, with no
category-count decrease and the repeated 23-category empty set. Its -1 suspended-status delta is
retained as a correction signal. This still supplies only three observed transitions and cannot
justify a production policy. Numeric limits, allowed empties, and the initial baseline remain
open until the interval completes and the derived proposal receives explicit approval.


## TASK-019 actual Actions review — 2026-09-17

Fresh authenticated settings and immutable upstream evidence reconfirm the previously reported
publication gaps. SEC-ACTIONS-01 (Medium): github-pages environment/reviewer restriction and
main protection/rulesets are absent. SEC-ACTIONS-02 (Low): the pinned Pages upload composite
invokes mutable actions/upload-artifact@v4. Publication remains disabled; no external-PR
privilege escalation is claimed. Proposed exact upload replacement and concrete settings are in
[Actions review](../reports/security-2026-09-17-task-019-actions.md). Owner: Security Reviewer /
Release Manager, with Implementer for an approved workflow patch. Security acceptance remains
open pending explicit approval and remediation/disposition. Recovery retention and hosted
failure/reconciliation evidence remain TASK-009/010/021 gates. No new risk acceptance was made.


## TASK-019 remediation follow-up — 2026-09-17

SEC-ACTIONS-02 is corrected on codex/task-019-actions-review with a directly pinned upload action;
default-branch adoption still requires review/merge. SEC-ACTIONS-01 is partially remediated:
main protection is applied and verified, while the required deployment reviewer identity is
pending user input. Only internalforces is currently listed as a collaborator; enforced PR
approval prevents self-authored merges without another eligible approver. No automatic bypass
or weaker review policy was adopted.

Verification limitation: unchanged Linux Info-ZIP tests fail on macOS (795 pass, two fail), and
Docker Desktop cannot start the approved Ubuntu environment. Full verification, actual Linux
packaging checks and final review remain open. See [remediation](../reports/security-2026-09-17-task-019-remediation.md).


## TASK-019 findings disposition — 2026-09-18

SEC-ACTIONS-02 is resolved by merged PR #25 and passing final-head Ubuntu packaging checks.
SEC-ACTIONS-01 is closed with applied environment protections and explicit solo-maintainer risk
acceptance: zero required PR approvals and deployment self-review allowed. Manual deployment
review, main-only branch policy and disabled administrator bypass are verified. See
[final review](../reports/security-2026-09-18-task-019-final.md). No unresolved Actions finding
blocks AC-019-8; revisit the accepted risk if collaborators/trust boundaries change. Existing
production/mobile, quality-policy/baseline, hosted publication/recovery and release gates remain.


## TASK-008 adoption limits retained — 2026-10-16

The exact locally adopted policy does not resolve ISS-003. Offline replay of retained bytes does
not exercise or diagnose the three response-length/range transfer failures; their cause remains
unresolved. No unrelated historical private log was investigated.

The observed envelope is conservative, not a confidence interval: 79 nonempty categories retain
zero absolute/relative count-change tolerance, first population of an empty category still needs
review, and the 691,319,965-byte compact ceiling rests on one observed transition. Any future
rejection requires evidence and a separate decision; no threshold was silently relaxed. The
October 16 collection date supplies no original source freshness. Hosted/mobile performance,
publication/recovery and release evidence remain with their existing owners. This continuation
only adopts the linked local quality inputs and verifies them without publishing.


## TASK-008 conservative initial policy limitations — 2026-10-18

The user explicitly approved the observed-envelope quality policy, exact 23 allowed-empty
categories and 2026-10-16 baseline. Historical missing-policy/baseline notes above are superseded
for TASK-008. This approval accepts conservative rejections rather than inventing tolerance:
79 nonempty categories have zero count-change allowance, first population of an empty baseline
requires review, and the compact JSON ceiling has only 176,253 bytes of observed headroom.
Normal growth/correction may therefore block a refresh. Future relaxation requires evidence and
explicit approval; failed candidates must preserve prior accepted bytes. These criteria do not
establish provider freshness, reliable future acceptance, mobile performance or hosted recovery.
ISS-003 remains open; no collector rule or cause was changed/inferred during this adoption.


## PR32 evidence-adapter review findings repaired — 2026-10-18

Four P2 review findings are repaired locally: historical resource-limit fallback, host-fixed
audit archive path, warning-as-rejection summary and stale active-task checkout/delivery context.
New18-case regressions cover actual CLI wiring and preservation-report refusal on binding,
mutation, diagnostic mismatch or cleanup failure; a fresh actual726-file audit verifies the real
bytes unchanged. The old receipt is retained as historical evidence of its classification bug,
with a new corrected receipt and explicit supersession. See
[verification](../reports/test-2026-10-18-pr32-remediation.md). These local harness repairs do not
resolve ISS-003 upstream or source freshness, relax calibrated policy, enable publication, or
close operational/recovery/physical/mobile/hosted performance and release limits.

## TASK-009 operational recovery limitations — 2026-10-19

Local config/recovery implementation resolves the missing local entry-point/schedule/durable
restore code gap; it does not resolve hosted acceptance. Empty registry intentionally refuses
all production recovery. No successful Pages publication, durable Release backup adoption,
original-artifact-expired hosted recovery, actual whole-site public equality or30-day reliability
has occurred. Dated absence readbacks are not operation-time permission; transport uncertainty
is never404. October19 all195-category/2,952,086-row unchanged-policy quality rejection remains;
no retained-input import or older-snapshot override exists. ISS-003/source coverage and physical,
mobile/full-data/hosted performance and release prerequisites remain open. Final independent
whole-diff review remains pending. See [evidence](../reports/test-2026-10-19-task-009-operational-recovery.md).

Real-package integration found the new verifier rejected the existing producer's `warnings`
field. The Task1 owner fixed only strict inert warning admission, its tests and the shared
fixture; independent spec/quality correction review is Approved with zero findings. The initial
proof failure and pre-fix1092/68/20 run remain historical. Fresh current-source proof preserves
all730 files/691,233,947 bytes and exact original691,804,160-byte tar; no real source or package
bytes changed. Final accumulated evidence supersedes pre-fix counts in the current report.

## TASK-009 current-source envelope rejection explained — 2026-10-20

Fresh retained-byte replay reproduces the October 19 rejection: 51 diagnostics across 18
category scopes (nine fixed maxima, nine absolute plus nine relative count changes, 24 status
share changes). No global metric fails; its fixed count maximum has only 96 rows of headroom.
Three previously zero-change categories each gained one row. Existing-row edits and denominator
changes both account for share failures; the baseline-only control still rejects nine fixed
maxima. This is verified policy behavior, not a new confirmed parser/validator defect.

Exact-source comparison finds 1,065 additions, three absent prior identities and 1,766 changed
matched rows. The three absent prior identities were administratively operating in category
15045037; their removal reason is unknown and must not imply closure. All source-delta and
status accounting reconciles. Compact bytes for the rejected source were not measured because
staging stops before serialization. See the [analysis and proposal](../reports/research-2026-10-20-task-009-first-publication.md).

The exact accepted October 16 source is recommended only as a proposed initial acceptance
candidate. Selection and trusted initial import remain unapproved; ordinary live refresh and
provenance-restricted recovery cannot substitute for that missing import. Collection-age warning
starts October 23. Daily policy, source truth/coverage, ISS-003, performance and hosted/release
gates remain open. No policy, baseline, source or implementation changed.

## TASK-009 initial-source decision resolved; design proposed — 2026-10-20

The user subsequently approved the exact October 16 retained source with quality unchanged.
Only source selection is resolved; a [proposed initial-import design](../docs/superpowers/specs/2026-10-20-task-009-initial-import-design.md)
and fresh builder check now cover the missing manual entry point and exact source transport.
Current code still cannot perform it. Backup provenance currently admits only refresh as the
origin workflow, so the proposed dedicated import requires a narrow two-path admission before
successful first-import backup/recovery can be registered. No registry bypass is appropriate.
Design/implementation/security/operational approval and actual hosted/performance/release gates
remain separate. No new vulnerability or code defect is asserted by this design record.

## TASK-009 initial-import design approval recorded — 2026-10-21

The full design is now user-approved, with unchanged quality and explicit upload/deployment
hold. A [self-reviewed detailed plan](../docs/superpowers/plans/2026-10-21-task-009-initial-import.md)
addresses the missing local entry point and first-import backup-origin admission. It is not
implemented. Actual source asset IDs and activation remain unavailable until later authorized
upload/readback/trust-root delivery. Current-source quality, source coverage/ISS-003, local
implementation/review, full-data performance and actual hosted/release gates remain open.


## PR #34 initial-import workflow findings — 2026-10-21

Three P2s from the remote and independent final review are corrected locally: recheck current
main at the deployment boundary; revalidate expiry after both network probes; reject same-run
reruns before work and require a fresh manual run. The independent core rereview is Approved;
accumulated/final-head verification remains a gate before merge. See the
[final review evidence](../reports/review-2026-10-21-pr34-final.md). These are guard corrections,
not a quality-policy or source/status change. ISS-003 and hosted/performance/release gates remain
open. The initial8 test-only lint warnings were fixed without suppression; five pre-existing
informational notices remain nonblocking.


## TASK-009 source transport environment gap — 2026-10-22

The current preflight could not locate the exact approved 217,307,219-byte October 16 ZIP in
the searched project/temporary directories. Docker's daemon is unavailable and the Docker
application was not found. Historical raw proof is retained as dated evidence; do not describe
this as a fresh archive verification or assume that the archive is lost elsewhere. Locate and
rehash the original accepted bytes before upload/replay; a new live archive is not a substitute.
The integration also returns 403 for detailed branch-protection reads. Normal protected PR
integration remains available, but actual deployment requires a fresh permitted full protection
review. Existing physical/mobile/full-data and hosted recovery gates remain open. See the
[preflight](../reports/research-2026-10-22-task-009-source-transport.md).


## TASK-028 current-environment verification limits — 2026-10-23

Owner: Tester / Reviewer. Presentation is implemented, but supported Ubuntu full verification,
current rendered/mobile/media/axe/actual-zoom/VoiceOver and runtime performance remain open.
Current macOS full suite passes1,429 and fails the two Linux Info-ZIP integration cases plus the
GNU-tar round trip (`--hard-dereference` unsupported). Local server bind is denied and browser
bootstrap blocked; native tooling rejects file preview. No assertion/runner/budget is weakened,
no workaround is attempted, and no new product defect is inferred from these platform limits.
See [verification](../reports/test-2026-10-23-task-028.md). TASK-027 residual actual-AT remains
separate; TASK-009/010/021 operational/release gates are unchanged.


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
