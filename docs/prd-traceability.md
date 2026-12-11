<!--
Purpose:        Connect PRD requirements to milestones, tasks, and verification evidence
Owner:          Planner / Reviewer
Update Trigger: When the PRD, task scope, tests, or release status changes
Harness Version: 1.1
-->

# PRD Traceability Matrix — open-store-searcher

## TASK-009 first protected publication evidence — 2026-11-07

| Requirement | Verified evidence | Remaining acceptance |
|---|---|---|
| FR-13 / AC-009-4 / II-10 | [Run 42342079496](https://github.com/internalforces/open-store-searcher/actions/runs/42342079496) records human approval and deployment of the exact current-main candidate. The [December 11 readback](../reports/verification-2026-12-11-task-009-publication.md) matched all 730 public files to the run-bound inventory, with identical descriptor reads before and after. | Public file comparison complete. Recovery is tracked below. |
| AC-009-5 / II-10 | The deployed tar's digest is recorded. A local repack restored all 730 files with a different tar digest. | Obtain the original tar, verify the durable backup by redownload, adopt the exact registry entry, and verify the protected hosted restore. |
| FR-08 / FR-12 / FR-14 | The public descriptor preserved the collection date, null source coverage, and both warning codes. | — |
| FR-02 / FR-07 / FR-08 | One desktop Chrome session passed fixed name, candidate detail, and empty-result smoke checks after a data-load retry. | — |

[Session evidence](../memory/session.md#task-009-first-pages-publication-verified--2026-11-07) records the sampled hashes and browser observations.
[TASK-009](../tasks/active.md) remains active. TASK-010's actual 30-day reliability interval is a separate gate.
The earlier evidence below describes the state at each checkpoint.

## PR42 scratch isolation and allocation evidence — 2026-10-28

FR-02/03/07 add a real-allocation RED20→GREENat-most4byte-array regression across distinct
queries and an overlapping-query/cancellation oracle regression. All110search tests and56
complete-source ordinal/count/full-field boundary-page comparisons pass. The first corrected
Ubuntu ordinary suite passes1442/92/20, but retains819/838.9ms mobile failures. The final
scratch-reuse head still requires actual unchanged hosted checks; no performance or task
acceptance is fabricated. See the PR42 address CI evidence report.


## PR42 address-ranking verification — 2026-10-28

FR-02/03/07 retain complete admission/ranking/page evidence through query-local address flags.
The repeated-field regression is observed RED(400comparisons)→GREEN(at most2), and an oracle
matrix covers conflicts, ambiguity, missing fields and literal-name fallback. All108search
tests pass. FR-08/12/13/14 source/date/privacy behavior is unchanged. Performance acceptance
requires the actual exact-head diagnostic; no budget or broader task gate is relaxed. See
[CI evidence](../reports/ci-2026-10-28-pr42-address-ranking.md).


## TASK-009 preparation optimization evidence — 2026-10-27

FR-02/03/07 preserve all 2,951,024 source records and55 complete original/current candidate-vector
and boundary-page identities. New projection/literal-key regressions are observed RED→GREEN;
all 105 search tests pass, including full-page oracle/cancellation coverage. FR-08/12/13/14
data/source/date/privacy/retained-state contracts remain unchanged. Apple M3/Node 22 diagnostics
show46.9→30.1second preparation and598.9 MiB lower post-GC heap, not performance acceptance.
Mixed queries exceed500 ms; no requirement, TASK-009/010, release or milestone gate closes.
Canonical PR CI remains required after local4 runtime/tool failures. See
[performance evidence](../reports/performance-2026-10-27-task-009.md).


## TASK-009 complete-data diagnostic — 2026-10-25

FR-02/03/07 and performance NFR retain all2,951,024rows in approved-source replay and four actual
Worker-ready checks. Complete730file extraction/inventory verification passes. Exact-main hosted
Verify39943753135 passes; supplementary system-Chromium desktop/mobile-emulated UI/a11y66pass.
Local coverage retains two Debian Info-ZIP integration failures (1,434pass); no canonical local
full-suite pass is claimed. Production application code and quality inputs are unchanged.

Complete-search500ms remains unmet in this cloud diagnostic: desktop district/name reach673.2/
598.0ms, emulated district/name964.9/720.7ms, with additional misses and retained1,858ms outlier.
Readiness is105.8–108.4seconds; instantaneous browser PSS3.14–3.33GiB. Shell LCP samples are not
full-data or hosted/physical-mobile acceptance. The negative-intent fixture returns10candidates;
no actual empty-result performance claim follows. Date/source/coverage evidence stays unchanged.
Continue preparation/search-phase profiling; no FR, TASK-009/010, performance, release or milestone
gate closes. See [current report](../reports/performance-2026-10-25-task-009.md).

## TASK-009 lossless search follow-up — 2026-10-23

FR-02/03/07 and the complete-search NFR retain all 2,951,024 records. All55 complete ordered
candidate-vector/count and boundary-page identities match before/after the guarded optimization;
50 focused tests include complete oracle pages and cancellation. Existing quality corpora remain
28/30 synthetic and 98/100 source-sample, without safety failures. Final corrected-observer local
desktop/default and 393x727 observations are below 500ms for 24 samples (max 365.2ms).

FR-08/14 date/source coverage and age-seven warnings remain explicit; FR-07 absence still does
not imply closure. Physical/mobile/hosted performance, controlled load/LCP/memory and final-head
supported verification remain separate. TASK-009 publication/recovery and TASK-010 real 30-day
reliability stay open; TASK-028 stays paused. No requirement or release gate is newly Complete.
See [report](../reports/performance-2026-10-23-task-009-search-follow-up.md) and
[review](../reports/review-2026-10-23-task-009-search-follow-up.md).


## TASK-009 performance evidence update — 2026-10-23

FR-02/03/07 and the complete-search 500ms NFR retain full source coverage in the
[dated diagnostic](../reports/performance-2026-10-23-task-009.md): 195 categories / 2,951,024 rows,
unchanged compact manifest and candidate counts. The bounded checkpoint proposal passes
48 focused tests, including complete 225-page oracle parity and later-boundary cancellation.
Existing quality corpora remain 28/30 synthetic and 98/100 source-sample, with no safety failures.

The complete-data desktop broad/address observations still exceed 500ms. Physical/mobile/
hosted performance, controlled load/LCP and TASK-009 publication/recovery acceptance remain open.
FR-08/14 rendered checks preserve the explicit October 16 collection date, unverified coverage
and age-seven warning; FR-07 absence still does not imply closure. No requirement, task, milestone
or release gate is newly marked complete. TASK-010 remains sequential with actual 30-day history.


_Last updated: 2026-10-22_

## TASK-028 finalized implementation — 2026-10-23

The user explicitly activates TASK-028 and delegates design finalization followed by implementation.
The [finalized design](superpowers/specs/2026-10-22-dashboard-refinement-design.md) and
[implementation evidence](../reports/test-2026-10-23-task-028.md) preserve FR-01–14, baseline
FR-16 and all safety/privacy/date/request contracts. QM-01/02 visual hierarchy and QM-04 finite
feedback are implemented; QM-03 component paths pass 189 tests. QM-05/06 retain media, complete
evidence, long-content, eight widths, 2x text and focus assertions, with current rendered/axe/real
speech verification unavailable. QM-07 has passing static checks/build/search quality and 92,052
code bytes, but full verification fails three unchanged macOS archive-tool incompatibilities and
runtime performance cannot bind a local server. QM-08 [independent source review](../reports/review-2026-10-23-task-028.md)
is Approved with one Minor test-precondition finding; the prepared assertion correction lacks
runtime execution. No acceptance,
whole-FR, milestone or release completion follows. PR37 is merged; its residual changed-loading/
pending-refresh actual-AT evidence stays open separately under the user's sequencing change.

## TASK-027 captured CI corrections — 2026-10-22

PG-10/14/15 and FR-13 continue through the [animation baseline correction](../reports/test-2026-10-22-pr37-animation-baseline.md)
and [loader liveness correction](../reports/test-2026-10-22-pr37-load-liveness.md).
The replay oracle now requires exact initial native starts on stable nodes before sampling its
unchanged global counter. A captured loader wait before any fetch is corrected with two
preferred frame phases, each with a cancellable35ms task alternative; timers do not certify
physical paint or a wall-clock guarantee. Fixed batches and full-snapshot semantics remain.

Focused51tests and8unchanged startup/recovery browser cases pass, as do all49 unchanged lab
gates in the [new performance report](../reports/performance-2026-10-22-pr37-paint-wait.json).
Its152source hashes match; the earlier refresh performance report retains150/152 matching files
and remains historical evidence. Source/test/performance review is Approved;
new exact-head full CI/GitHub review and actual affected AT remain separate delivery gates.
Normal accepted-data AT has a conditional unchanged-behavior bridge; new loading timing speech
is unverified and pending-refresh actual observation remains required. No criterion is waived.

## TASK-027 refresh correction verification — 2026-10-22

The final-review P2 correction is tracked in [current evidence](../reports/test-2026-10-22-pr37-refresh.md)
for FR-13 and PG-07/08/10/15. Exact regressions verify accepted-data paging during a pending and
rejected refresh, plus settled terminal Worker guards; focused32, types/style/build and new-source
all-budget lab performance pass at that checkpoint. Its152 source bindings matched then;
the current loader correction and fresh binding are recorded above. Prior
8ed3ddb acceptance remains checkpoint-only. The independent normal-flow AT bridge is bounded;
changed pending-refresh actual speech remains unverified because the human cannot restart
VoiceOver now. TASK-027 remains active; final acceptance and authorized normal merge await that
observation plus current-head CI/review/conversation closure. No criterion or release gate is waived.

## Usage Rules

- When work starts, change the related row to In progress and add pull request or report links as evidence.
- Implementation alone is insufficient for Done. Related automated and manual verification plus Reviewer confirmation are required.
- Obtain human approval and update the PRD or ADR before implementing a change that alters PRD meaning.
- Do not use `handbook/ko/**` as implementation or release evidence. At each milestone close, track its update-or-review and human-language-review gate through TASK-026.

## P0 Functional Requirements

| Requirement | Summary | Tasks | Verification and evidence | Status |
|---|---|---|---|---|
| FR-01 | Business-name or address input | TASK-011, 014 | TASK-011 pure input validation/projection and fixtures: reports/test-2026-09-05-task-011.md; actual input UI is verified in TASK-014 TASK-014 evidence: TASK-014 actual form/example/Enter and invalid-input integration passed U07; reports/test-2026-09-06-task-014.md. Production integration remains separate. | In progress |
| FR-02 | In-browser search | TASK-011, 012 | TASK-011 input and TASK-012 pure search pass real-engine browser tests in four projects with no query I/O; reports/test-2026-09-05-task-012.md; production data integration pending TASK-014 evidence: TASK-014 U08 actual form privacy sentinels passed across four browser projects; production data integration remains pending. | In progress |
| FR-03 | Name and address candidate ranking | TASK-012, 013 | TASK-012 S01–S10 synthetic ranking/conflict/Top-3 evidence and independent approval: reports/test-2026-09-05-task-012.md; TASK-013 synthetic 28/30 and reviewed 100-target source 98/100 with zero safety failures: reports/test-2026-09-05-task-013.md; UI and production integration remain separate TASK-014 evidence: TASK-014 U05 renders engine ordering and ambiguity without rescoring; production data integration remains pending. | In progress |
| FR-04 | Four display statuses | TASK-007, 014 | Accepted ADR-013 and `reports/test-2026-09-04-task-007.md`: exact mapper, schema V2 integration, 86 unit tests and 100% mapper coverage; TASK-014 result-card UI is verified TASK-014 evidence: TASK-014 U01 four-status card and real-browser submissions passed; production data integration remains pending. | In progress |
| FR-05 | Raw status evidence | TASK-006, 014 | TASK-006 accepted: implementation and synthetic tests preserve raw operating/detailed code/name pairs without mapping; pinned verification and independent review passed; TASK-014 result-card UI is verified TASK-014 evidence: TASK-014 U01 literal raw aggregate/detail evidence and inert HTML component tests passed; production integration remains pending. | In progress |
| FR-06 | Basic information and dates | TASK-006, 014 | TASK-006 accepted: lossless display/lifecycle fields, search-only normalization, full-digest internal identifiers, representative schemas, and missing-value tests passed; TASK-014 UI is verified; production integration remains pending TASK-014 evidence: TASK-014 U02 both original addresses, categories, all eight lifecycle fields and missing-value rendering passed. PR #15 R2–R5 regressions: reports/review-2026-09-06-pr15.md. | In progress |
| FR-07 | Fail-safe uncertainty handling | TASK-007, 012, 015 | `reports/test-2026-09-04-task-007.md`: unknown, partial, contradictory, whitespace, Unicode and empty-stage regressions pass; TASK-012 conflict/ambiguity/name-only separation passes S04–S08 in reports/test-2026-09-05-task-012.md; TASK-014 basic UX is verified; TASK-015 recovery remains pending TASK-014 evidence: TASK-014 U05 conflict/tie/low/medium/empty separation passed; TASK-015 recovery UX remains pending. TASK-015 recovery and actionable empty/low-confidence UI: reports/test-2026-09-07-task-015.md (T15-02/05/06/07). No missing-result or conflict status reclassification. | In progress |
| FR-08 | Data as-of date | TASK-008, 014 | Accepted ADR-014; `reports/test-2026-09-04-task-008.md` V08–V09 verify archive-bound coverage and reject unsupported timestamps; production evidence pending; TASK-014 UI is verified TASK-014 evidence: TASK-014 U03 synthetic/verified/unavailable page/card coverage rendering passed; production source-cut evidence remains pending. Current calibration receipts and failed attempts are mapped in [the daily evidence update](#task-008-quality-calibration-daily-evidence--2026-09-22-to-2026-10-16). | In progress |
| FR-09 | Always-accessible source and disclaimer | TASK-004, 014, 020 | ADR-009 approves a candidate; the source-contract report and `reports/source-permission-manifest-2026-08-28.json` verify permission and provenance across 195 categories; TASK-014 U04 verifies persistent page/card provenance and disclaimer; TASK-020 adds reviewed public source/safety documentation. Production publication remains pending. | In progress |
| FR-10 | Naver and Kakao search links | TASK-016 | [URL encoding, protected new-tab navigation and full verification](../reports/test-2026-09-07-task-016.md); [independent Approved review](../reports/review-2026-09-07-task-016.md) | Complete (Naver compatibility limitation accepted) |
| FR-11 | Responsive mobile and desktop UI | TASK-014, 017 | TASK-017: 320/768/1280px doubled-text reflow, long queries, visible candidate headings and native Chrome200% inspection; see [verification](../reports/test-2026-09-08-task-017.md) in the delivery revision. | Verified; TASK-017 complete |
| FR-12 | No collection of personal or usage data | TASK-019, 020 | Current-code and Actions security reviews are complete; see the [application review](../reports/security-2026-09-09-task-019.md) and [final Actions review](../reports/security-2026-09-18-task-019-final.md). TASK-020 independently reviewed documentation covers browser-only query handling and the external-map click boundary. | Verified (current application, Actions, and public documentation); release pending |
| FR-13 | Preserve previous data after refresh failure | TASK-005, 008 through TASK-010, 015 | TASK-005 independent final approval confirms the fail-closed staged collector, 195-entry schema contract, changed/unchanged outcomes, rejected-body cancellation including cleanup failures, early retrieval-evidence validation, and non-publication boundary; last-known-good replacement and workflow failure injection remain pending TASK-015 internal UI preserves the accepted dataset/results after loader or presentation-validation failure (T15-03/06); reports/test-2026-09-07-task-015.md. TASK-008 quality acceptance is complete; [October 19 local transaction evidence](#task-009-local-publication-acceptance--2026-10-19) covers complete V2 reconciliation and builder preservation. Hosted TASK-009/010 publication/recovery gates remain open. Current calibration receipts and failed attempts are mapped in [the daily evidence update](#task-008-quality-calibration-daily-evidence--2026-09-22-to-2026-10-16). | In progress |
| FR-14 | Warn at seven Seoul calendar days or older | TASK-008, 014, 015 | Current user-approved ADR-015 boundary is age >= 7. PR #15 R1 UI tests cover days 6/7/8, Seoul midnight, focus/visibility and unavailable/rejected dates; reports/review-2026-09-06-pr15.md. V1 historical pipeline semantics remain unchanged; full recovery and production evidence stay gated. TASK-015 preserves >=7 Seoul-day warnings and separates actual browser load time from coverage (T15-03/04/08); reports/test-2026-09-07-task-015.md. Existing PR15 6/7/8-day and clock regressions remain. Production coverage is still gated. Current calibration receipts and failed attempts are mapped in [the daily evidence update](#task-008-quality-calibration-daily-evidence--2026-09-22-to-2026-10-16). | In progress |

TASK-008's FR-13 validation contract is recorded in
`docs/superpowers/specs/2026-09-04-task-008-validation-design.md` and
`reports/test-2026-09-04-task-008.md`. Synthetic V01–V13 verification and full gates passed;
production source-cut/policy evidence and TASK-009 last-known-good publication/recovery remain open.

## P1 Functional Requirements

| Requirement | Summary | Tasks | Start condition | Status |
|---|---|---|---|---|
| FR-15 | Identifier-based share URL | TASK-022 | P0 stable and search terms excluded | Deferred |
| FR-16 | Candidate-list keyboard navigation | TASK-017, 023 | TASK-017 named lists, explicit result focus, forward/reverse evidence and source/map links verified in four browser projects; [verification](../reports/test-2026-09-08-task-017.md). Enhanced selection remains TASK-023. | Baseline verified including assisted AT; TASK-023 pending |
| FR-17 | Regional expansion outside Seoul | TASK-024 | Seoul performance and quality verified | Deferred |

## Non-Functional and Release Gates

| Area | Criterion | Tasks | Evidence | Status |
|---|---|---|---|---|
| Cost | Zero mandatory monthly cost and no payment method | TASK-001, 002, 003, 010, 021 | Dependency, license, static-build, and deployment audit; TASK-002 reports plus TASK-003 dependency-license report and independent Tester PASS / Reviewer APPROVED reports | In progress |
| Search quality | Exact name-and-address Top-3 recall >= 90% | TASK-013, 021 | reports/test-2026-09-05-task-013.md; source 98/100, synthetic 28/30, independent source replay; snapshot scope only | Verified for TASK-013 |
| Refresh reliability | Success rate >= 95% over the last 30 days | TASK-010, 021 | Actions run history | Planned |
| Freshness | As-of date within seven days during normal operation | TASK-008, 015 | TASK-008 helper and staged validator tests pass for reviewed coverage, unknown/stale distinction, and regression checks; production evidence remains unresolved | In progress |
| Performance | Primary/LCP 2.5 s, complete search plus visible page 500 ms, code 300 KB | TASK-018; TASK-021 release gate | [Paginated measurement](../reports/performance-2026-09-08-task-018-paginated.md) and [review](../reports/review-2026-09-08-task-018-paginated.md) | All lab budgets pass; production/release gates remain open |
| Accessibility | Baseline WCAG 2.1 AA, zero critical automated errors | TASK-003, 017, 021 | TASK-003 Vitest/Playwright configuration, `reports/test-2026-08-24-task-003.md` PASS, and `reports/review-2026-08-24-task-003.md` APPROVED establish the automated foundation; product-level automated and manual audit remains pending | In progress |
| Privacy | Zero collection of search terms or behavior | TASK-019, 021 | TASK-019 static/runtime review complete; production and Actions checks retained for release. | Verified (current application); release pending |
| Safety | Zero missing-result-to-closed or new-code auto-mappings | TASK-007, 013, 021 | TASK-007 exact-pair and empty-stage regressions pass; search and release gates remain pending | In progress |
| Recovery | Preserve last known-good data after validation failure | TASK-009, 010, 021 | Failure-injection tests | Planned |
| Documentation | Public setup, deployment, source, disclaimer, and milestone handbook review | TASK-020, 021, 025, 026 | TASK-020 public README, development, data/safety, deployment/recovery, contribution, conduct, security, PR template, and the two issue forms reviewed on 2026-09-18 pass [verification](../reports/test-2026-09-18-task-020.md) and [independent review](../reports/review-2026-09-18-task-020.md). The follow-up README correction and the later minimal security-contact issue form pass local verification only ([tasks/completed.md](../tasks/completed.md)); no independent re-review is claimed for them. Later milestone handbook and TASK-021 release checks remain open. | TASK-020 complete; release gates pending |

## Human Handbook Governance

TASK-025 establishes the separate Korean human-facing handbook and its Pre-M0 explanatory baseline. It does not mark any product FR as implemented. TASK-026 recurs after each milestone's implementation, tests, and role reviews; it records affected handbook files as Updated or Reviewed without change and requires human Korean-language review before final milestone closure.

## Fixed-Copy Verification

The Reviewer verifies that the following meanings remain consistent throughout the product.

- `행정상 영업` (administratively operating) does not mean the business is open at the current moment.
- No matching data does not mean that a business is closed.
- When data refresh is delayed, show the as-of date and recommend additional verification.


## PR #14 regression evidence — 2026-09-05

FR-03/07 and TASK-013 Q07/Q08: reports/review-2026-09-05-pr14.md maps the three review findings
to parser, actual-source candidate and CLI audit-binding regressions. Pinned full verification
passes 455 tests, eight browser tests and two accessibility scans; unchanged corpora retain
28/30 synthetic and 98/100 source Top-3 recall with zero safety failures. No release gate expands.


### TASK-017 activation — 2026-09-08

FR-11, baseline FR-16 and PRD Section 14.3 are active in TASK-017. Static gap audit is complete;
concrete bounded design approval precedes implementation. Existing TASK-014/015/016 verification
is historical evidence, not TASK-017 acceptance. Candidate-list semantics, accessible identity,
status/error/recovery flow, complete keyboard navigation and zoom/reflow verification are pending.
Actual screen-reader observation must be reported separately from automated accessibility checks.
TASK-023 retains later enhanced candidate navigation. No milestone or release gate is closed.

### TASK-017 implementation evidence — 2026-09-08

The activation note above is historical. User approved design; implementation and pinned full
verification now pass 561/56/18 (22 axe scans). Native Chrome200% inspection passes after the
reproduced tall-card focus correction. Actual VoiceOver observation remains pending; do not
mark Section 14.3 fully accepted or close TASK-017 solely from automated tests.


### TASK-017 assisted AT closure — 2026-09-08

The pending manual gate above is historical. [User-assisted VoiceOver evidence](../reports/voiceover-2026-09-08-task-017.md)
records seven passing cases for labels/lists/evidence, repeated and safe result announcements,
errors, retry/recovery, retained data and source/map keyboard navigation. Together with the
reviewed implementation and existing full verification this closes TASK-017 for FR-11,
baseline FR-16 and its Section 14.3 scope. TASK-023 enhancements and production/milestone
gates remain separate. No universal WCAG conformance or untested AT combination is claimed.


## PR #18 review remediation — 2026-09-08

FR-16 / PRD Section 14.3 follow-up: PR #18 duplicate-identity and overlapping-announcement regressions resolved with displayed positions and independent warnings. Pinned full checks 564/56/18 passed; exact tests and manual-evidence limit in [PR #18 review](../reports/review-2026-09-08-pr18.md).


### TASK-018 optimization verification — 2026-09-08

FR-02/03/07/12/13 and PRD 12.2/14.2 continuation is implemented with FR-11/16 preserved.
[Optimized evidence](../reports/performance-2026-09-08-task-018-optimized.md) and
[independent approval](../reports/review-2026-09-08-task-018-optimized.md) record 594/64/18 passing checks
and 4,484 equivalent results. This closes the bounded implementation, not the 500 ms search,
production-data or release acceptance gates. TASK-008 remains on hold.

### TASK-018 result-page acceptance

User-approved 20-item pages preserve FR-03/07/11/16 while satisfying measured PRD 14.2 budgets.
All 24 first-result search cells and 16 applicable navigation groups pass 500 ms; no large-search
cells remain skipped. Correctness 598/68/20 and independent approval support bounded completion.
Earlier rendering-gap notes are historical; full-DOM and production certification are not claimed.

## TASK-009/010 design activation — 2026-09-12

FR-13 publication/recovery and Section 12.3 workflow work is in design. The
[publication specification](superpowers/specs/2026-09-12-task-009-010-publication-design.md)
links AC-009-1 through AC-010-5 to failure-injection, complete-artifact, privacy, hosted deployment
and reliability evidence. These are proposed acceptance checks, not passing results.
TASK-008 remains held, TASK-009 is the sole active task, and TASK-010 follows sequentially.
Production and release statuses remain open; no completion or Actions waiver is recorded.

## Collection-date implementation evidence — 2026-09-12

FR-08/13/14 now have an explicit user-approved collection-date branch with unverified source
coverage, date-basis-matching validation and >=7 Seoul-day collection warnings. FR-13 staging
and deployed-baseline byte binding are implemented, with injected partial-write/lock/corruption
failures preserving previous state. Section 12.3 has daily/manual trusted Actions preparation
and guarded same-run Pages publication; FR-12 has a read-only CI boundary and author security
review. Evidence: [test report](../reports/test-2026-09-12-task-009-010.md) and
[Actions self-review](../reports/security-2026-09-12-task-009-010.md).

Pinned verify passes 636 tests and a11y passes 20. Full verification fails two Windows WebKit
cases reproduced at the unchanged base; hosted runs and recovery, reviewed real-data config,
production performance and independent approval remain open. No requirement is marked Done
from this foundation, and TASK-019 AC-019-8 is not waived. TASK-008's real-data criteria remain held.

## TASK-009/010 approved-runner evidence — 2026-09-12

FR-08/12/13/14: reports/test-2026-09-12-publication-hosted.md records successful actual Ubuntu
PR verification (638 Vitest, 68 browser, 20 accessibility). This closes the local/approved-runner
full-verification gap, not production integration or publication/recovery/reliability gates.
Actual account review and pending remedies are in reports/security-2026-09-12-publication-settings.md;
independent review and TASK-019 AC-019-8 approval remain open.

## TASK-008 resumed source observation — 2026-09-12

FR-08/13/14: the user resumed real-data quality review. Ubuntu filename regression is resolved
and full verification passes 639/68/20 (run 34692123385). Complete archive metrics remain blocked
by CP949 decoder support and intermittent hosted connection failures. See
reports/research-2026-09-12-quality-resumption.md; it includes actual source receipts and the
pending dependency proposal. No production threshold/baseline, source freshness, task completion
or release reliability criterion is inferred from these observations.

### FR-08 / FR-13 decoding and resource evidence — 2026-09-12

Strict CP949 preservation is verified by the exact regression matrix in
reports/test-2026-09-12-cp949.md and Ubuntu 647/68/20. Actual observation decoded 127 categories
without parser errors before heap exhaustion. No complete transformation, quality baseline or
publication acceptance follows from those partial observations. Bounded research inventory
is explicit about validation not running; provider connection failures prevent full replay.

## TASK-008 full-source and bounded processing evidence — 2026-09-12

FR-08/13/14: the approved Ubuntu parser inventory completed all 195 categories (2,939,947 rows;
zero parser errors). The final bounded local producer retains global identity/collision and
quality/date/baseline gates and reproduces all measured metrics and exact bytes. Regression
coverage includes iterator boundaries, multi-flush byte parity, duplicates, incomplete input,
policy/size failures, intermediate/metadata corruption and previous-release preservation.
See reports/test-2026-09-12-bounded-source.md and its linked aggregate/resource/browser evidence.

The actual browser load crashes on the 2.44 GB single asset. Reviewed policy/baseline, 05/06
source-pair treatment, independent release review, protection, deployment,
recovery and thirty-day reliability remain open. No requirement is marked Done from this pass.

Ubuntu source run 34695738766 at fbb2d65 completes all 195 categories and 2,939,947 rows in
910,348 ms at 2,265,876 KiB peak Node RSS with unchanged runner settings and exact local
dataset/validation parity. Full CI 34695740858 passes 668 unit, 68 browser and 20 accessibility
checks. This closes the bounded producer's hosted measurement gap, not the release gates above.


## PR #21 review remediation — 2026-09-13

FR-08/14: collection-mode reload/footer instructions now name the collection date while
retaining unknown source coverage; verified-date instructions retain their existing wording.
FR-13: oversized descriptor and combined-site failures cannot promote a site or replace prior
output. Dataset-level source attribution covers the complete archive and category links remain
unchanged. See [PR #21 review remediation](../reports/review-2026-09-13-pr21.md).
Production size/browser feasibility and TASK-008/009/010 remain incomplete.


## PR #22 bounded FR-13 follow-up

The deployed descriptor now points to the actual digest-addressed dataset file. Real-build
regression verifies each file/hash/length and baseline-reader consumption; path mismatch,
absolute URL and traversal are rejected. Evidence: reports/review-2026-09-13-pr22.md.
This advances AC-009-5 evidence without claiming hosted recovery or overall release completion.


## TASK-008 compact delivery evidence — 2026-09-14

FR-02/03/07/12: Worker-owned projections, unchanged scoring and complete ranked references return
Top-3/full counts/uncertainty and requested pages. Full-source district/name/address/absent oracle
parity, source-corpus 100-query parity and lifecycle tests are linked in
[compact verification](../reports/test-2026-09-14-compact-delivery.md).
FR-08/14: exact raw status/date evidence, collection uncertainty and matching baseline dates persist.
FR-13: manifest/block hashes, versions, references, complete ranges and global IDs fail closed;
staging/build failures preserve prior-good output and copied-site size remains enforced.
Privacy: query/page actions generate no data requests; no persistent database or service is added.
Local source feasibility improves; TASK-008/009/010 and production/release acceptance remain open.


## TASK-008 operational verification — 2026-09-16

FR-02/03/08/12/13/14 and performance NFR: the user activated a bounded continuation covering
actual-source mobile emulation, read-only hosted prerequisites and a quality/bootstrap decision
packet. [Operational evidence](../reports/verification-2026-09-16-task-008-operations.md) links
the separate streams. PR #23 is merged; ordinary hosted `verify:full` passes on its identical
merged tree (755 Vitest, 68 browser, 20 accessibility checks). This supersedes ordinary hosted
CI-pending notes for compact implementation; it does not certify a hosted full-source release.
No requirement or milestone is marked Done. Production performance, quality policy/baseline,
status-pair review, source evidence disposition and TASK-009/010 publication/recovery remain open.


### Operational evidence result — 2026-09-17

The linked actual-source run records 49.24 s readiness, 566.4 ms broad search (target exceeded),
2.956 GB sampled browser-tree RSS and a censored not-ready slow-network observation at 60 s.
Worker CPU throttle coverage and physical/hosted performance remain unverified; shell-window
LCP is not a final-page LCP pass. The original PRD is now accessible and compared. The exact
quality decision packet retains all unknown states and adopts no policy or baseline. Overall
FR and release statuses remain open; these results do not authorize publication.


## TASK-008 reviewed-unverified pair acceptance — 2026-09-17

FR-04/07/13 and V06: the user-approved exact 05/06/category contract permits reviewed
unverified literals without changing any display classification or raw/unknown metrics.
Unlisted, partial or mismatched pairs still require review; malformed contracts reject.
The actual staging/configuration path preserves other validation gates and prior good bytes.
See [design](../docs/superpowers/specs/2026-09-17-task-008-reviewed-pairs.md) and
[verification](../reports/test-2026-09-17-task-008-reviewed-pairs.md).
This bounded change does not mark a whole FR, TASK-008 or release complete. Numerical
policy, allowed empties, baseline and overall operational acceptance remain open.

## TASK-008 quality calibration activated — 2026-09-17

FR-08/13/14: the user selected the completion plan's recommended ownership and activated its
30-Seoul-calendar-day distinct-archive calibration protocol. The first current complete
observation covers all 195 categories and 2,941,453 rows. It retains the same 23 empty categories,
no category-count decrease, and a one-row suspended-status correction from 2026-09-13. See the
[calibration receipt](../reports/calibration-2026-09-17-task-008.md) and
[complete observation](../reports/observation-2026-09-17-bounded-source.json).

This evidence does not select numeric limits, approve empty categories, establish a baseline,
publish data, or close an FR. Those review gates remain open until the interval and independent
final review complete.


## TASK-008 quality calibration daily evidence — 2026-09-18 to 2026-09-21

FR-08/13/14: four further non-publishing daily observations extend the 30-Seoul-calendar-day
calibration interval opened 2026-09-17. Each covers all 195 categories with a distinct archive
hash and retains category-level status corrections, and one category-count decrease on 2026-09-18,
for review. See receipts for [2026-09-18](../reports/calibration-2026-09-18-task-008.md),
[2026-09-19](../reports/calibration-2026-09-19-task-008.md),
[2026-09-20](../reports/calibration-2026-09-20-task-008.md), and
[2026-09-21](../reports/calibration-2026-09-21-task-008.md). The
[2026-09-20 status check](../reports/review-2026-09-20-calibration-status.md) independently
recomputes all four archives', reports', and logs' SHA-256 hashes and confirms the scheduled
refresh's publication failure is separate from these observations.

This evidence does not select numeric limits, approve empty categories, establish a baseline,
publish data, or close an FR. Those review gates remain open until the interval and independent
final review complete.


## TASK-008 quality calibration daily evidence — 2026-09-22 to 2026-10-16

FR-08/13/14: seventeen further complete, distinct-archive, non-publishing observations complete
the approved interval at twenty-two observations beginning 2026-09-17. One additional complete
2026-10-11 receipt has archive bytes identical to 2026-10-10 and therefore does not increase the
independent-observation count. All eighteen complete receipts cover 195 categories; the latest
contains 2,951,024 rows. Receipts retain source,
collection date, archive/dataset/log hashes, status corrections and collision decreases. The
2026-09-23/24/26 summaries now include every collision decrease and count changed categories
across all recorded metrics. The adjacent 2026-09-22 summary likewise counts all metrics.

| Date | Calibration receipt | Complete aggregate evidence |
|---|---|---|
| 2026-09-22 | [Receipt](../reports/calibration-2026-09-22-task-008.md) | [Observation JSON](../reports/observation-2026-09-22-bounded-source.json) |
| 2026-09-23 | [Receipt](../reports/calibration-2026-09-23-task-008.md) | [Observation JSON](../reports/observation-2026-09-23-bounded-source.json) |
| 2026-09-24 | [Receipt](../reports/calibration-2026-09-24-task-008.md) | [Observation JSON](../reports/observation-2026-09-24-bounded-source.json) |
| 2026-09-26 | [Receipt](../reports/calibration-2026-09-26-task-008.md) | [Observation JSON](../reports/observation-2026-09-26-bounded-source.json) |
| 2026-09-27 | [Receipt](../reports/calibration-2026-09-27-task-008.md) | [Observation JSON](../reports/observation-2026-09-27-bounded-source.json) |
| 2026-09-28 | [Receipt](../reports/calibration-2026-09-28-task-008.md) | [Observation JSON](../reports/observation-2026-09-28-bounded-source.json) |
| 2026-09-30 | [Receipt](../reports/calibration-2026-09-30-task-008.md) | [Observation JSON](../reports/observation-2026-09-30-bounded-source.json) |
| 2026-10-02 | [Receipt](../reports/calibration-2026-10-02-task-008.md) | [Observation JSON](../reports/observation-2026-10-02-bounded-source.json) |
| 2026-10-06 | [Receipt](../reports/calibration-2026-10-06-task-008.md) | [Observation JSON](../reports/observation-2026-10-06-bounded-source.json) |
| 2026-10-07 | [Receipt](../reports/calibration-2026-10-07-task-008.md) | [Observation JSON](../reports/observation-2026-10-07-bounded-source.json) |
| 2026-10-08 | [Receipt](../reports/calibration-2026-10-08-task-008.md) | [Observation JSON](../reports/observation-2026-10-08-bounded-source.json) |
| 2026-10-10 | [Receipt](../reports/calibration-2026-10-10-task-008.md) | [Observation JSON](../reports/observation-2026-10-10-bounded-source.json) |
| 2026-10-11 | [Receipt](../reports/calibration-2026-10-11-task-008.md) | [Observation JSON](../reports/observation-2026-10-11-bounded-source.json) |
| 2026-10-12 | [Receipt](../reports/calibration-2026-10-12-task-008.md) | [Observation JSON](../reports/observation-2026-10-12-bounded-source.json) |
| 2026-10-13 | [Receipt](../reports/calibration-2026-10-13-task-008.md) | [Observation JSON](../reports/observation-2026-10-13-bounded-source.json) |
| 2026-10-14 | [Receipt](../reports/calibration-2026-10-14-task-008.md) | [Observation JSON](../reports/observation-2026-10-14-bounded-source.json) |
| 2026-10-15 | [Receipt](../reports/calibration-2026-10-15-task-008.md) | [Observation JSON](../reports/observation-2026-10-15-bounded-source.json) |
| 2026-10-16 | [Receipt](../reports/calibration-2026-10-16-task-008.md) | [Observation JSON](../reports/observation-2026-10-16-bounded-source.json) |

No observation completed on 2026-09-25, 2026-09-29, 2026-10-01, or 2026-10-05 because the
scheduled turns ended before collection began; those gaps do not establish provider failures. The bounded
[2026-10-03 attempt](../reports/calibration-2026-10-03-task-008.md) and
[2026-10-04 attempt](../reports/calibration-2026-10-04-task-008.md) each failed with
`transfer_incomplete` before accepting archive bytes, with zero complete categories. Neither
counts as a distinct observation. Collection resumed successfully on 2026-10-06 through
2026-10-08, but the [same rejection recurred on 2026-10-09](../reports/calibration-2026-10-09-task-008.md).
The third failed attempt also accepted no archive and does not count as an observation. The issue is tracked as
[ISS-003](../memory/known-issues.md#iss-003-repeated-transfer_incomplete-calibration-rejection).
Collection resumed on 2026-10-10 without establishing the recurring mismatch's cause. The
2026-10-11 complete receipt reused identical archive bytes and all metrics remained unchanged.
The 2026-10-12 through 2026-10-16 receipts restored distinct archives. All twenty-one
receipts additionally use a [retained implementation binding](../reports/calibration-2026-10-04-implementation-binding.md).

FR-08/14: `sourceDataAsOf` remains null; provider modified dates and collection instants do not
establish a source as-of date or source freshness. FR-13: all three failed attempts accepted no
archive/dataset and performed no publication or known-good replacement. These are bounded
collector rejection receipts, not hosted publication/recovery or release-reliability evidence.
The approved interval is complete. One exact, unapproved policy/empty-list/baseline proposal is
recorded in the [completion approval packet](../reports/calibration-2026-10-16-approval-packet.md)
and [machine-readable proposal](../reports/task-008-validation-policy-proposal-2026-10-16.json).
No numeric policy, allowed-empty list, initial baseline, source/status rule, FR completion,
deployment, or independent final review is approved by this update. TASK-008 and the separate
TASK-009/010/021 gates remain open.


## TASK-019 actual Actions review — 2026-09-17

FR-12 / Section 14.4 / AC-019-8 now have actual workflow, upstream dependency and authenticated
repository-setting evidence in the [Actions review](../reports/security-2026-09-17-task-019-actions.md)
and [receipt](../reports/security-2026-09-17-task-019-actions-evidence.json). This supersedes the
historical missing-workflow limitation. Review is performed, but security acceptance remains
open for SEC-ACTIONS-01/02. No deployment/environment approval, risk waiver, current dependency
advisory clearance or overall TASK-019 completion is asserted. FR-13 and TASK-009/010/021 retain
quality policy/baseline, protected publication, hosted recovery and release gates.


## TASK-019 authorized remediation — 2026-09-17

FR-12 / Section 14.4 / AC-019-8: the direct upload-action pin is corrected in the task branch and
actual main protection is configured/read back. [Remediation evidence](../reports/security-2026-09-17-task-019-remediation.md)
retains the pending deployment reviewer/environment, unsuccessful full local verification due to
Linux Info-ZIP tests on macOS, and unavailable Ubuntu Docker rerun. Acceptance remains open;
no successful hosted artifact publication/recovery or independent approval is inferred.


## TASK-019 final Actions acceptance — 2026-09-18

AC-019-8 is accepted and TASK-019 is complete within its recorded review scope. PR #25 merged
as 32c1809; its final head d459110 passed Ubuntu full verification and all four actual packaging
fixtures. Reviewed workflows/scripts/lockfile match remote main. The user explicitly retained
main required approvals=0 and last-push approval=false, and authorized deployment self-review.
Created github-pages with internalforces as required reviewer, main branch-only policy and
administrator bypass disabled; fresh API readback verifies all settings. Risk acceptance and
exact evidence are in the [final review](../reports/security-2026-09-18-task-019-final.md).
Earlier active/pending-environment/final-head notes are superseded. Historical application/CVE
assessments remain dated; no new whole-application or independent second review is claimed.
No implementation task is active; TASK-020 remains unactivated. TASK-008 calibration and
TASK-009/010/021 production, publication/recovery and release gates remain open. Only authorized
environment settings and local documentation changed; no source change, commit, push, merge,
workflow dispatch, deployment, publication enablement or handbook access occurred in this pass.


## TASK-008 exact local policy adoption — 2026-10-17

FR-08/13/14: the user delegated the decision to dot, which adopted the complete exact October 16
policy, its 23 allowed-empty IDs and initial collection-date baseline. Configuration and revision
bindings are in `publication/validation-config.json`; all 195 category limits remain unchanged.
The complete retained-archive replay accepted 2,951,024 rows, 726 JSON files and 691,143,712 bytes
under the unchanged 691,319,965-byte cap. Every measured metric equals the reviewed baseline.
Original collection instant and unverified source coverage remain explicit.

[Verification](../reports/test-2026-10-17-task-008-policy-adoption.md),
[aggregate evidence](../reports/validation-2026-10-17-task-008-adoption.json) and
[scoped independent review](../reports/review-2026-10-17-task-008-policy-adoption.md) supersede
historical pending-policy/empty/baseline/accepted-validation statements for the local TASK-008
scope, with the independent Approved verdict. Incomplete-stream rejection, existing-output
refusal, cleanup and all 726 prior-file hashes are verified. The 797/68/20 full check set passes;
the existing validator failure matrix remains unchanged.

No overall FR-13 production publication/recovery, FR-08 source freshness, performance, M1 handbook
or release-completion claim follows. Those requirements retain their current overall status and
owner tasks. TASK-009/010/021 and ISS-003 remain open. No handbook was accessed or modified.


## ISS-003 bounded client recovery — 2026-10-17

FR-08/13/14: current source range/full representation inconsistency is reproduced; historical
numeric attribution remains unavailable. Strict equality/size/hash/ZIP/schema checks remain.
A single fresh acquisition retry after a valid pre-body mismatch and successful non-aborted
cancellation is regression-tested, with numeric evidence retained on success or rejection.
Final pinned813/68/20 plus4 packaging checks pass. The real two-attempt check still rejects
and leaves zero staged files; no provider recovery or freshness assertion is inferred.
[Issue verification](../reports/test-2026-10-17-iss-003.md),
[sanitized evidence](../reports/diagnostic-2026-10-17-iss-003.json), and
[independent review](../reports/review-2026-10-17-iss-003.md) preserve the upstream/source-freshness
blocker. No overall requirement, publication/recovery or release gate is closed by mitigation.


## TASK-008 approved production quality inputs and final replay — 2026-10-18

The user explicitly approved the complete calibrated policy, exact 23 allowed-empty IDs and
2026-10-16 initial baseline as conservative initial criteria. The original proposal remains
historical; current adoption is in `memory/decisions.md` and
[`publication/validation-config.json`](../publication/validation-config.json).

| Requirement / gate | Current evidence and remaining boundary |
| --- | --- |
| Quality calibration | 30 Seoul calendar days, 23 receipts, 22 distinct archives, exact deterministic total/195-category limits; all failures/gaps retained. Explicit approval on 2026-10-18. |
| Complete accepted validation | [Fresh raw-source replay](../reports/validation-2026-10-18-task-008.json): 195 categories, 2,951,024 rows, exact baseline metrics, 726 compact JSON files/691,143,712 bytes; unchanged production parser/stager and exact approved limits. |
| FR-08 date evidence | Original collection instant preserved, collection date 2026-10-16; source coverage remains null/unverified. Accepted collection-date operation is not proof of source freshness. |
| FR-13 staged preservation | [Fresh preservation audit](../reports/preservation-2026-10-18-task-008.json): all 726 accepted files retain the same inventory hash after interruption, existing-output and count-policy rejection; failed candidate and owned scratch absent. Hosted publication/recovery remains TASK-009/010/021. |
| FR-14 warning | Actual release retains the source-coverage warning. Existing seven-Seoul-day/UI clock tests remain unchanged; fresh full verification passes 797/68/20 and independent final review is Approved in the [final report](../reports/test-2026-10-18-task-008-final.md). |

The 79 nonempty zero-count-change categories, initial empty growth review gate and 176,253-byte
compact headroom are explicitly accepted conservative restrictions. No limit relaxation,
status remapping, dependency, source-delivery method, public URL, workflow permission,
publication enablement, hosted recovery, mobile-performance waiver or release is included.
No whole FR or milestone is closed merely by this bounded quality evidence.


TASK-008 final disposition: **Complete**, independently Approved on 2026-10-18. See the
[completion record](../tasks/completed.md#task-008-final-quality-acceptance--2026-10-18) and
[final review](../reports/review-2026-10-18-task-008-final.md). This supersedes earlier TASK-008
waiting/incomplete status only. FR-08/13/14 and freshness/reliability release acceptance retain
source-uncertainty, hosted/publication/recovery and operational evidence boundaries above.


## PR32 validation-evidence review repairs — 2026-10-18

FR-08/13/14: the replay now directly uses the exact adopted config resource ceilings, and the
preservation audit binds an explicitly supplied archive hash/size and separates actual rejection
severity from source-coverage warnings. The actual validator and staging code sets must agree.
The [fresh audit](../reports/preservation-2026-10-18-pr32-remediation.json) rehashes all726 accepted
files unchanged and supersedes only the old receipt's warning-as-reason classification. Historical
raw-replay receipts stay historical. See [regressions and verification](../reports/test-2026-10-18-pr32-remediation.md)
and [independent review](../reports/review-2026-10-18-pr32-remediation.md). No policy, original
collection date, status rule, source-coverage assertion or production/release acceptance changed.


## TASK-009 local publication acceptance — 2026-10-19

Operational continuation: [fresh evidence](../reports/operations-2026-10-19-task-009.md) records
accepted source transfer but blocked unchanged-policy validation (195 categories/2,952,086 rows),
plus exact retained-candidate 730-file package/unpack equality. No hosted gate is closed. The
[approved operational/recovery design](superpowers/specs/2026-10-19-task-009-operational-recovery-design.md)
addresses schedule activation, durable complete backup and current-main trusted restore gaps;
the user selected GitHub Release backup on October 19. The
[detailed execution plan](superpowers/plans/2026-10-19-task-009-operational-recovery.md) was also
approved; local implementation/review is underway. Quality-resolution, hosted verification and
concrete action-time deployment gates remain pending.

FR-13 / AC-009-1 through AC-009-6: the [acceptance report](../reports/test-2026-10-19-task-009.md)
maps staging rejection, complete-byte/metadata binding, baseline reconciliation, candidate cleanup,
full prior-site/source inventory preservation and accepted-Worker retention to exact tests.
Generated `reconciles a complete V2 site baseline through the deployed descriptor` checks the real
builder/reader/loader; `rejects a replacement during V2 baseline reconciliation without bootstrapping`
and 14 parameterized component failures reject changed or semantically incompatible state.
`preserves the previous site and source inventory after a partial build copy failure` and
`preserves an output that appears before final build promotion` verify meaningful child-only
injections and complete path/hash inventories. Existing `rejects missing blocks without accepting
a partial snapshot`, `real Worker protocol accepts only complete data, cancels stale work and
pages without fetches`, and `preserves old data when a different manifest fails and releases it
on leaving compact mode` preserve the FR-02/12/13 lifecycle evidence.

Focused 18/18 passes with independent Task 2 spec/quality review Approved; the unchanged baseline
passes 831/68/20. Final current-tree full verification passes 849/68/20; whole-diff verdict is recorded separately in `reports/review-2026-10-19-task-009.md`.
Original checkout HEAD and all 73 original untracked files are unchanged. Exact numeric policy,
23 allowed-empty IDs, baseline, collection date/null source coverage, status mapping, public URL
and identifier contracts remain unchanged. TASK-008 is complete and PR #32 is merged.

The URL/resource design is now approved, while its executable configuration and hosted successful/failed/
uncertain promotion and reconciliation, recovery and durable artifact retention remain required.
A read-only Pages API 404 is not bootstrap/destination approval. Action-time deployment approval
and fresh protection readback remain mandatory. ISS-003, full-data readiness/mobile/hosted
performance and release boundaries remain open. Local evidence leaves AC-009-4/5 hosted portions,
overall FR-13 and TASK-009 incomplete; TASK-010 stays paused. No milestone/release closes.

## TASK-009 operational recovery local evidence — 2026-10-19

FR-13 and supporting FR-02/08/12/14: approved local production config/schedule hold,
complete current-code snapshot verification, bounded original-tar recovery, current-main
approval/download authority and all-file public reconciliation are implemented. Tasks1–4
spec/quality reviews are Approved; independent Task4 Actions/security review has zero findings.
The [current test report](../reports/test-2026-10-19-task-009-operational-recovery.md) and
[fingerprints](../reports/verification-2026-10-19-task-009-operational-recovery.json) bind final
accumulated tests and local retained-package proof. The complete730-file proof remains local-only
with October16 collection date and null coverage; empty production registry refuses recovery.
AC-009-4/5 actual hosted success/failure/uncertainty, separate deployment outcome, durable asset
adoption/redownload and expired-original-artifact recovery remain open. Current-source rejection,
source/candidate decision, physical/mobile/full-data performance, reliability and release gates
remain; no whole FR/milestone closure, TASK009 completion or TASK010 activation is claimed.

## TASK-009 source rejection and first-source proposal — 2026-10-20

FR-13 and supporting FR-02/08/12/14: [analysis](../reports/research-2026-10-20-task-009-first-publication.md)
and [structured evidence](../reports/analysis-2026-10-20-task-009-source-rejection.json) reproduce
the October 19 production refusal (51 diagnostics in 18 scopes) and reconcile complete
source-row/status deltas. Independent arithmetic confirms all values; no rejected candidate
appears. A hypothetical baseline-only control still rejects nine fixed maxima. Missing prior
source identities do not imply closure; original collection date and null coverage are preserved.
The recommended October 16 source remains a proposal requiring selection/import approval.
This closes only the bounded analysis deliverable, not source acceptance, hosted AC-009-4/5,
overall FR-13, TASK-009/010, performance or release gates. No implementation or policy changed.

## TASK-009 initial source selected; import design proposed — 2026-10-20

FR-13 and supporting FR-02/08/12/14: the user approved the exact October 16 retained source and
unchanged quality criteria; see [decision](../memory/decisions.md#task-009-initial-source-selected--2026-10-20).
The [design](superpowers/specs/2026-10-20-task-009-initial-import-design.md) defines exact
source/observation/quality bindings, a separate inactive source trust root, manual current-main
full import/build, direct-404/protected deployment guards, complete backup-origin continuity and
II-01 through II-10 acceptance evidence. A fresh [builder check](../reports/design-2026-10-20-task-009-initial-import.md)
found no material planning questions. Design and implementation remain unapproved; source
approval alone does not close hosted AC-009-4/5, TASK-009/010, full-data performance or release.

## TASK-009 approved initial-import design and detailed plan — 2026-10-21

FR-13 and supporting FR-02/08/12/14: the user approved the initial-import design with all
quality inputs unchanged. The [detailed plan](superpowers/plans/2026-10-21-task-009-initial-import.md)
maps II-01 through II-10 to seven concrete file/interface/test/review units and separate actual
operational gates. Source/tolerance/date authority, same-run/manual-main/expiry/public-state
guards and successful-backup continuity are explicit. This is plan coverage only; no test,
implementation, source-registry, hosted AC-009-4/5, performance or release criterion is closed.
Upload/deployment remain explicitly withheld; TASK-009 active and TASK-010 paused.

## TASK-009 initial-import local execution — 2026-10-21

FR-13 and supporting FR-02/08/12/14: the approved initial-import Tasks 1–6 are implemented and
independently Approved, including separate Actions/provenance security review. Task 7 actual
retained-source proof passes 195 categories/2,951,024 rows, exact full baseline metrics and
complete 730-file tar/unpack equality. Compact/site caps pass; accumulated verification passes
1,366 Vitest  / 68 browser  / 20 accessibility checks plus 96 Node tests. Actual CLI damaged/occupied
failures, coherent measured +1 rejection, October 23 Seoul midnight warning and full preservation
rehashes pass. Independent Task 7 scoped spec/quality review is Approved; final independent whole-diff review is Approved for local technical delivery. Evidence is recorded in
[test](../reports/test-2026-10-21-task-009-initial-import.md),
[verification](../reports/verification-2026-10-21-task-009-initial-import.json),
[review](../reports/review-2026-10-21-task-009-initial-import.md) and
[security](../reports/security-2026-10-21-task-009-initial-import.md).

II-01–09 cover immutable source/config authority, bounded exact transport/full production
staging, historical date/midnight warning, atomic preservation, manual same-run current-main
preparation/deploy guards, full original-source packaging and exact two-path backup continuity.
They supply local evidence only. II-10 and hosted AC-009-4/5 remain open; TASK-009 stays active,
TASK-010 stays paused. Existing PRD, quality, source-coverage, full-data performance, physical/mobile,
30-day reliability, publication/recovery and release gates are unchanged. Neither registry is
active and no remote operation or milestone/handbook closure is claimed.


## PR #34 final-review guard correction — 2026-10-21

FR-13 / II-06/07 / AC-009-4/5: the local current-main, actual24-hour-expiry and fresh-run
contracts now have executable workflow-boundary regressions for both network waits and exact
first-attempt admission. The [final-review record](../reports/review-2026-10-21-pr34-final.md)
maps exact test names, RED/GREEN, unchanged quality hashes, independent review and subsequent
CI/integration readback. It preserves the historical195-category/730-file raw proof with two
explicit guard/test differences among178 code bindings. Hosted publication/public equality,
backup/recovery and release acceptance remain open; main integration cannot close II-10 or
activate TASK-010, either registry, publication or recurrence.

## TASK-009 waiting disposition — 2026-10-22

FR-13 and supporting FR-02/08/12/14 retain local implementation/verification evidence; II-10
and hosted AC-009-4/5 remain open. The user authorized explicit materials/action-time-approval
waiting status outside the active implementation slot. TASK-008 is complete; no implementation
task is active. TASK-010 remains paused and TASK-021 gated. This supersedes historical task
activation/calibration guidance only; it closes no product requirement or hosted/release gate.
See [owners, evidence and resumption conditions](../reports/status-2026-10-22-task-009-waiting.md).

## Proposed Prism Glass redesign — 2026-10-22

The user selected the visual direction and requested a design-only delivery. Proposed TASK-027
is bound to the [Prism Glass specification](superpowers/specs/2026-10-22-prism-glass-dashboard-design.md):
PG-02/03 preserve FR-01/02/03/07; PG-04/05/06 preserve FR-04/05/06/08/09/14; PG-07/08 preserve
FR-07/13 and complete paginated results; PG-09/10/11/12 cover FR-11, baseline FR-16 and
accessibility; PG-13 preserves FR-02/10/12; PG-14 preserves performance budgets; PG-01/15
require reference comparison and final verification/review. Enhanced FR-16 remains TASK-023.

This is prospective coverage, not new implementation or verification evidence. No requirement
status changes, release acceptance, source/status/public-interface change or deployment follows
from visual selection. The generation's photos, history, favorites, share controls and additional
fields are excluded from the product scope. Existing dated verification remains scoped as recorded.

## TASK-027 activation handoff — 2026-10-22

The user authorized TASK-027 activation on main integration of the local-state handoff. PG-01
through PG-15 remain prospective acceptance under the retained Prism Glass design, covering
FR-01 through FR-14, baseline FR-16 and accessibility/performance NFRs. Begin with detailed
design confirmation and planning. No product requirement is newly verified or closed by this
administrative activation. TASK-009/II-10/hosted AC-009-4/5 remains awaiting materials and
approval outside the active slot; TASK-010 paused, TASK-021 gated. See [active task](../tasks/active.md).

## TASK-027 detailed design approved and implementation planned — 2026-10-22

The user approved the detailed design after execution intake. The self-reviewed
[four-task implementation plan](superpowers/plans/2026-10-22-task-027-prism-glass.md) maps every
PG-01–15 criterion to shell, evidence, inspection/recovery and browser/performance verification
work. This is prospective implementation coverage; no FR or NFR is newly verified or closed.
Plan review and execution-method confirmation precede product changes. TASK-009 remains waiting,
TASK-010 paused and TASK-021 gated, with no publication or release authorization.


## TASK-027 implemented verification checkpoint — 2026-10-22

Checkpoint8ed3ddb implements the approved presentation scope. The [test report](../reports/test-2026-10-22-task-027.md)
links every PG01–15 criterion to exact component/browser regressions, current source-bound manual
zoom, final capture/contrast and unchanged-budget performance evidence. FR01–14/baselineFR16
preserve their prior policy owners; no pipeline, Worker, source/status or URL contract changed.
Pinned1,423tests/static/build/bothquality pass; strictdefaultfull exits1(91/92WebKitstartup),
while approved serial92/92browser+20/20accessibility pass without retries/flakes. ActualVoiceOver
output and strictdefaultPG15 remain open; independent scoped/final code quality is Approved, while final task acceptance is Request Changes. Therefore
TASK027 is not moved to completed and no milestone, publication, handbook or release gate closes.


## TASK-028 proposed visual and motion follow-up — 2026-10-22

The user requested less AI-styled presentation and animation in a future improvement. The
[proposed design](superpowers/specs/2026-10-22-dashboard-refinement-design.md) and
[plan](superpowers/plans/2026-10-22-dashboard-refinement.md) map QM01–08 to preserved
FR01–14/baselineFR16 and accessibility/performance NFRs: hierarchy/materials(Task2), accepted
state/interruption feedback(Task3), current media/AT/zoom/oracle/budget evidence(Task4), and
design approval/prior acceptance/active-slot authority(Task1). This is prospective coverage,
not a new verification result or approved replacement for TASK027's design. TASK028is unactivated;
TASK027PG10/15 and all operational/release boundaries remain open. Commit/push/PR authorization
for reviewed TASK027does not authorize merging, deployment or follow-up implementation.


## TASK-027 final acceptance — 2026-10-22

The source8ed3ddb PG-01 through PG-15 presentation scope is accepted after the preserved scoped
and whole-branch code reviews, unchanged-budget lab performance, fresh canonical hosted
Verify39757243712 (1,423/92/20 plus101 packaging), and actual human-assisted VoiceOver search,
inspection/return and page/range observations. [Manual evidence](../reports/manual-2026-10-22-task-027-voiceover-final.md)
and [independent acceptance](../reports/review-2026-10-22-pr37-final-acceptance.md) disposition the
prior I1/PG-15 and I2/PG-10 gaps; older checkpoints above remain historical. All152 measured
source hashes remain current. TASK-027 is recorded in completed work; final evidence-head
CI/review and authorized protected integration remain delivery checks.

FR-01 through FR-14 and baselineFR-16 retain their existing policy owners and safety invariants.
No whole milestone/handbook, production/full-source, physical-mobile, hosted/publication/recovery
or release criterion is closed. TASK-023 enhanced navigation stays separate. TASK-028's QM01-08
mapping remains prospective, with no design/execution/active-slot approval inferred.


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
