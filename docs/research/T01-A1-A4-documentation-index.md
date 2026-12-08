# CLOE — T01-A1 to T01-A4 Documentation Handoff

## 1. Scope and Control

Bachelor's thesis research documentation, reviewed 2026-12-08. The primary handoff location is `CLOE-Study-Runner: handoff/`. Main CLOE research and processing were inspected at `75b5c636076b6190a24b87e2541fffba9fa79216`. Companion Git checkout was inspected at `35b25e1564f3ff590843f2fafdacfbdbb2c821e2`. `Study-Runner` is the separately located full runnable layout used for the API, frontend, stimuli, and database inspection. No separate Git revision was available for that directory.

## 2. Document Inventory and Status

| Handoff file | Sections | Purpose and evidence coverage | Verdict | Suggested destination within main CLOE |
|---|---:|---|---|---|
| `T01-A1-literature-methodology-review.md` | 17 | Historical search record, 15-source evidence matrix, integrity checks, ocular limitations and design traceability | IN PROGRESS | `docs/research/T01-A1-literature-methodology-review.md` |
| `T01-A2-research-questions-hypotheses.md` | 15 | Research question, hypothesis and endpoint specifications with testability and future intervention separation | PASSED WITH DOCUMENTED LIMITATIONS | `docs/research/T01-A2-research-questions-hypotheses.md` |
| `T01-A3-experimental-conditions.md` | 18 | Actual conditions, stimuli and session workflow, allocation verification and pilot criteria | PASSED WITH DOCUMENTED LIMITATIONS | `docs/research/T01-A3-experimental-conditions.md` |
| `T01-A4-measurement-validation-plan.md` | 19 | Data dictionary, study-record inventory, proposed synchronization/analysis and main quality-gate audit | IN PROGRESS | `docs/research/T01-A4-measurement-validation-plan.md` |
| `T01-A1-A4-documentation-index.md` | 7 | File map, consistency findings and verification appendix | Handoff index | `docs/research/T01-A1-A4-documentation-index.md` |
| Existing `T01-A5-study-runner-evidence-for-CLOE.md`, v1.1 | 24 | Protocol Review and Documentation, previous full implementation review | Existing PASSED WITH DOCUMENTED LIMITATIONS | `docs/research/T01-A5-study-runner-evidence.md` |

A2 and A3 pass their documentation objectives with stated limitations. A1 retains the prior search/sign-off gate and specific source rechecks. A4 has a completed plan with an open cross-clock/quality validation gate. The audit established no formal experimental endpoint results.

## 3. Recording Inventory and Evidentiary Boundary

The operator confirms testing five people. Five gaze-linked sessions have 20 distinct task CSVs, four per session, with 94,423 rows. Identical sets in two locations represent one corpus. Usable flag counts and sampling intervals are described in A4. SQLite contains six completed sessions, 24 task results, 72 item responses and 24 TLX records, plus 769 events. Gaze acquisition is logged for the additional session's four tasks, with no matching files in the two inspected recording directories. Its origin is unverified and it is excluded from the reported five-person count. Formal study designation and consent provenance remain open. No individual outcome rows or identifying paths are included.

## 4. Cross-Document Consistency and Discrepancies

| Topic | Consistent interpretation across A1–A5 | Action or boundary |
|---|---|---|
| Task naming | Current A2 is Research Questions and Hypotheses, A3 is Experimental Conditions, A4 is Measurement and Validation Plan and A5 remains Protocol Review and Documentation | Retain historical `T01-A2-experimental-protocol.md` as a draft and add a cross-reference when integrating |
| Four/eight trials | Implemented four trials, one per C-L, C-H, R-L, R-H with A/B alternatives. Main protocol draft has eight and uses native editor/browser plus proposed practice, baselines, breaks and caps. | Approve a definitive design version. Condition identifiers in runner refer to its actual fixtures. |
| Flow | Register with name/consent, task start (optional acquisition), code or document presentation, three answers, then six ratings and repeat | Document source-hidden questions and past open-text claims as version differences |
| TLX | Six discrete positions, scaled to 0–100 by ×20, unweighted arithmetic mean of six components; API allows any integer 0–100 | Four historical assessments are off-grid. Four tasks have answers outside current choices. Protocol lineage requires reconciliation. |
| People versus records | Five people reported and five gaze-linked sessions verified; six DB sessions retained | Keep the additional DB record distinct. Avoid implying that a sixth participant was tested. |
| Gaze measurement | File association verified. Render synchronization, baseline, calibration error and session-level quality thresholds are unverified. | A4 adds an explicit temporal contract and observed raw flag counts. Do not equate 60 Hz with onset accuracy. |
| Readiness wording | A5 v1.1 executive/verdict wording distinguishes completed testing from future readiness. Some A5 tables still use BLOCKED for pilot launch or prerequisites. | At next approved A5 revision, label those entries as gates for additional authorized collection and formal study readiness. A5 was not edited in this audit. |
| Literature | A1 updates Tang et al. methodology and confirms S2/S4/S5 integrity concerns | Historical matrices retain their extraction history and can reference this supplemental audit. |
| Evidence and hypotheses | Software tests and physical captures support feasibility and data availability. Hypotheses and formal workload effects remain unvalidated. | Assess Phase B in a separate study after qualifying Phase A. |

## 5. Verification Ledger

Working roots refer to the repositories identified in §1. Bracketed expressions below indicate inline PowerShell variables or payload descriptions. Data inspection used no application startup against the retained database.

| Command / check | Working directory | Exit | Result and supporting evidence |
|---|---|---:|---|
| `rg --files` with research, README, test, source and artifact filters | `CLOE`, companion root inventory using relative paths | 0 on successful scans | Located protocol/literature artifacts and distinct runner/configuration layouts |
| `git -c safe.directory=<main> log -10 --format='%h %s'`, `rev-parse HEAD`, and `status --short` with same scoped option | `CLOE` | 0 | Main reviewed revision, research commit and clean initial worktree |
| `git -c safe.directory=<checkout> -C ../CLOE-Study-Runner log -3 --format='%H %as %s'` | `CLOE` | 0 | Initial commit, bulk app and recording addition inspected |
| `Get-Content` for prior search and screening logs; `Import-Csv docs/research/T01-A1-evidence-matrix.csv` | `CLOE` | 0 | Prior log, matrix and recorded candidate decisions inspected |
| `rg -n` source searches and `Get-Content` for models, processing policies and relevant documentation | `CLOE` with relative companion paths | 0 on successful inspections | Source boundaries, types and tested quality behavior; see A3 §18 and A4 §19 |
| `$env:CLOE_TOBII_ENABLED='0'; & ../.venv/Scripts/python.exe -B -m pytest -p no:cacheprovider -q` | `Study-Runner/backend` | 0 | 9 passed, 1 Starlette TestClient deprecation warning; temporary fixture DB and simulated collector |
| `& ../Study-Runner/.venv/Scripts/python.exe -B -m pytest -p no:cacheprovider -q backend/tests/test_quality_gate.py backend/tests/test_quality_window_integration.py backend/tests/test_window_oculomotor.py backend/tests/test_recording_boundaries.py` | `CLOE` | 0 | 43 passed; selected main processing/quality tests, no experimental outcome test |
| Multiline PowerShell here-string via stdin to `& .venv/Scripts/python.exe -B -` | `Study-Runner` | 0 | Open SQLite URI `mode=ro`; integrity ok, user_version 1, zero foreign-key violations; verify JSON uniqueness, eight fixture IDs, 24 distinct cell orders over 48 slots, assignment replay, condition/position coverage, off-choice and off-grid counts and six-dimension mean; compare CSV shape, counts, flags, links and baseline fingerprints |
| Targeted DOI/title and source verification | Web academic/publisher sources | — | A1 §12 reports direct findings and access limitations; native database census NOT EXECUTED |
| Frontend and standalone Git checkout suites | Same configurations as A5 | — | NOT EXECUTED for this handoff. A5 reports 2 passing frontend tests and 5 passing / 4 failing standalone checkout tests. |
| Live acquisition, external synchronization and formal hypothesis testing | — | — | NOT EXECUTED |
| Post-transfer readback (Python headings and checksums, scoped Git status and diff) | `CLOE` and `CLOE-Study-Runner` | See delivery readback | Compare expected section counts, evidence paths, file hashes, A5 checksum and scope of Git changes |

For reproduction of the aggregate audit, group sessions by status and tasks by stimulus and position, recompute order using `assignment(index)`, compare historical options with current definitions, and recompute each Raw TLX as the six-value mean. Use recording parent session and encoded position/stimulus solely for an internal join. Read stop payload counts and SDK flag/time fields with `csv.DictReader`. Output aggregate results only. The audit confirmed pre-existing fingerprints of SQLite and both raw recording corpora. Content was read without changing source or study data.

## 6. Open Work and Closure Sequence

1. Confirm with the supervisor whether a bounded narrative review is acceptable or execute the archived native database plan. Recheck S1 quantitative details and hardware, S7–S13 selected claims, S15 full-text/bibliographic details and any publication updates. S16 identity, hardware and instrument are already refreshed.
2. Approve current or revised trial count, stimuli/scoring, target participants, instrumentation, baseline, timing, hypotheses and analysis goals. Freeze the runnable release and register provenance.
3. Document consent and authorization scope for the existing five-person testing, decide its formal designation, verify data governance, and resolve the additional record and four unavailable CSVs where possible.
4. Execute browser/recording rehearsals and known-target calibration; validate synchronization, quality gates and missingness against a repeatable manifest. Qualify the actual participant dataset and characterize version differences.
5. For formal evaluation, justify precision/sample needs, measure demand contrasts and eligible signal properties, then evaluate the adaptive intervention separately. Close T01-A after supervisor signs off on the research-design criteria actually required for the milestone. Report formal experimental validation independently.

## 7. Integration Instructions

Copy the five new Markdown documents to the suggested paths after reviewing the diff. Copy or link the existing A5 report separately by its reviewed version. Keep historical main-project documents, and add links to the current A2 title and condition/measurement specifications in the main research index if one is maintained. Use the repository-qualified evidence paths as locators. Do not transfer raw recordings, private keys, identity data or the deployment database. Suggested documentation-only commit message is `docs(research): add T01-A1–A4 methodology audit and handoff index`.