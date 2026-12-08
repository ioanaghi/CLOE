# T01-A4 — Measurement and Validation Plan

## 1. Document Control

CLOE — Cognitive Load Occlusion Engine | Bachelor's thesis | Review 2026-12-08 | Version 1.0 | **IN PROGRESS**. Main source `CLOE` commit `75b5c636076b6190a24b87e2541fffba9fa79216`; `CLOE-Study-Runner` checkout `35b25e1564f3ff590843f2fafdacfbdbb2c821e2`. Full runnable `Study-Runner` is a local directory without independent Git metadata. SUPPORTED denotes literature/specification support, OBSERVED recorded evidence, VERIFIED checked behavior, IMPLEMENTED source behavior, PROPOSED a future plan, TO VALIDATE unresolved validation, NOT INSPECTED unavailable evidence and BLOCKED a required dependency.

## 2. Measurement Objectives

Collect behavioral and subjective information independently of eye-tracking features. Determine whether valid sensor signals can be matched to the actual task exposure, support robust ocular summaries and show task-level associations with workload or performance. Estimate analyzable coverage and report uncertainties before interpreting associations. Keep adaptive efficacy as a separate outcome under a separate protocol. [E3, E6, L1–L3]

## 3. Measurement Architecture

Study Runner captures browser responses, browser monotonic elapsed values, server UTC events and Tobii worker records. FastAPI coordinates recording boundaries, SQLAlchemy writes SQLite, and the researcher route exports relational data as a ZIP. The worker appends flattened raw samples to separate CSVs. Main CLOE has its own acquisition and offline processing branches. Current evidence does not establish a deployed Study Runner-to-main processing pipeline. [E1, E2, E4, E5]

### Relational and export data dictionary

| Database entity or export | Fields and semantics | Provenance and constraints |
|---|---|---|
| `participants` → `participants.csv` | `id` → `participant_id` UUID, `created_at` UTC | Pseudonymous key |
| `identities`, excluded | `participant_id`, `name` | Direct identity linkage in SQLite; no published output |
| `sessions` → `sessions.csv` | `id` → `session_id`, `participant_id`, `created_at`, `completed_at`, `status`, `assignment_index`, `assignment_seed` | Completion nullable; `in_progress` / `complete`; token hash stays in DB |
| `assignment_slots`, excluded | Integer allocation `id` | Retained after session deletion, index equals allocated ID minus one |
| `tasks` → `task_results.csv` | `id` → `task_id`, `session_id`, `stimulus_id`, one-based `position`, `status`, `started_at`, `completed_at`, `elapsed_ms`, `reading_ms`, derived `questions_ms` | State progresses pending → started → questions (reading only) → tlx → complete. Task `completed_at` is answer submission time. |
| Task JSON → `question_responses.csv` | `task_id`, one-based `question_index`, `answer`, `correct` | `answers_json` and `scores_json`; correctness 1 or 0, missing if no key for an item |
| Task JSON → `nasa_tlx.csv` | `task_id`, `mental`, `physical`, `temporal`, `performance`, `effort`, `frustration`, `raw_tlx` | `tlx_json` is nullable until submission |
| `events` → `events.csv` | `id` → `event_id`, `session_id`, `task_id`, `event_type`, `timestamp_utc`, `elapsed_ms`, `payload_json` | Server event timestamp. Elapsed is browser supplied for applicable events; zero defaults on others. |
| `metadata.json` | `experiment_version`, `assignment_seed`, `protocol`, `task_definitions` | Current definitions read at export, no per-session frozen manifest |
| Tobii raw CSV, separate | Device and SDK system timestamps and flattened binocular gaze, origin, pupil and validity channels | File/segment association through directory, task position, stimulus and event metadata |

All six exported CSVs plus JSON metadata were checked in an isolated synthetic test. Missing fields are blank in CSV. `backend/app/models.py` and `backend/app/main.py:export` govern actual schema; the historical `DATA_DICTIONARY.md` still describes some older response behavior. [E1–E3]

## 4. Existing Data Sources

| Source | Location | Quantity or coverage | Status |
|---|---|---|---|
| Behavior and outcomes | `Study-Runner: cloe.sqlite3` | Six complete sessions, zero retained incomplete rows, 24 scored tasks, 72 item responses | VERIFIED aggregate |
| Workload | Same SQLite | 24 task-level assessments, four with off-grid source values | VERIFIED arithmetic; version unverified |
| Events | Same SQLite | 769 timestamped records | VERIFIED aggregate |
| Tobii raw gaze and pupil | `Study-Runner: recordings/` and `CLOE-Study-Runner: recordings/` | Same 20 file contents across five linked sessions, 94,423 rows | VERIFIED association and schema |
| Main processing evidence | `CLOE: data/processed/degradation/`, processing source, tests and M0.3/M0.4 logs | Engineering files and test fixtures | IMPLEMENTED and selected behavior VERIFIED; cohort linkage NOT INSPECTED |
| Research export | API-generated in-memory ZIP | Member set observed in synthetic test | VERIFIED synthetic; saved historical ZIP not identified by A5 |
| Calibration, neutral baseline and shared timing reference | Session evidence | No verified session-linked records located | NOT INSPECTED / TO VALIDATE |

## 5. Behavioral Measurements

Three scored questions describe task performance. Define numerator as correctly scored items and denominator as scorable items; report missingness separately. The current API enforces three allowed options, then uses case-folded lookup. Historical answers outside the option sets prevent unqualified cross-version performance comparisons. Report errors per item only with authorized, consistent scoring provenance. Accuracy, speed and error type answer different questions. Three items give a coarse score and can have ceiling effects.

Browser `performance.now()` measures whole elapsed activity after the start response, including page/network costs. The reading transition stores elapsed at question opening. `questions_ms` is a nonnegative difference where both durations exist; it is stage duration rather than per-item latency. Reload resets the reference, so apparent duration can be artificially short. Events include `task_start`, `document_open`, `document_scroll`, `questions_open`, `answers_submitted`, `tlx_submitted`, `tobii_start` and `tobii_stop`. Scrolls are best effort and do not establish fixation or attention. [E1–E3]

## 6. NASA-TLX Measurement

After each task the UI requires mental, physical and temporal demand, effort, frustration and performance. Choose one of six positions 0–5, transformed in the UI to 0, 20, 40, 60, 80 or 100. Most dimensions anchor Very low/Very high; performance anchors Perfect/Failure and higher values indicate poorer perceived performance. Its prompt currently mentions insecurity. The backend accepts all integers from 0 to 100 and averages the six equally. The result is a discrete adaptation using Raw TLX scoring with no pairwise weights. Describe the adaptation and test interpretation of the performance prompt, rather than representing it as the original format. All 24 stored means recomputed and four records include off-grid dimensions. Potential former instrument versions and direct API submissions are possible sources, but the evidence cannot identify them. Preserve per-item data and freeze comparable scoring before analysis. [E1–E3, E6, L1]

## 7. Eye-Tracking Measurements

| Measurement | Classification and method | Limits |
|---|---|---|
| Binocular gaze coordinates and eye origins | RAW, separate gaze points in display/user coordinates and origin coordinates including trackbox | Accuracy depends on calibration, posture and device configuration |
| Pupil diameter and pupil validity | RAW pupil values and validity per eye; retain each eye and resolve units against SDK | No synchronized reference baseline verified; illumination, gaze angle and physiology matter |
| Gaze-point validity | RAW per-eye flags; separately distinguish invalid position and missing sample | Field flag does not certify target accuracy |
| Fixation candidate characteristics | Main engineering uses velocity/segmentation and window summary logic | Detection thresholds and window truncation affect counts/durations; validation on known targets required |
| Ordinary saccade candidate characteristics | Main engineering derives velocity and runs with thresholds in normalized display units per second | Do not interpret as calibrated degrees/second without geometry. Avoid fine peaks and short events. |
| Blink-related indicators | PROPOSED independently validated offline blink detection | Invalid-sample runs alone are ambiguous; never code all invalid samples as blinks |
| Missing-sample ratio, validity and window features | Main engineering compares expected/observed and usable denominators with quality logic | Requires verified exposure boundaries and consistent timestamp/gap policies |
| Microsaccades and short velocity peaks | Excluded from primary design at nominal 60 Hz | A 16.67 ms cadence limits short-event representation; comparative source used 500 Hz |

Engineering features can characterize processing behavior. No feature is validated here as an estimator of perceived workload. [E2, E4, L2–L4]

## 8. Temporal Synchronization

All available files match internal task associations by session directory, position and stimulus prefix, and all sample counts match successful stop-event metadata. CSV raw device and SDK system timestamps are in µs relative to clock-specific origins. Server UTC and browser `performance.now()` have different meanings. Acquisition starts before visible stimulus delivery, and the browser stop action is not identical to actual end of exposure. Worker start/stop events and SDK mapping between device and SDK system domains do not establish a browser-to-recording mapping. No shared visible-onset marker, offset estimate or verified cross-process residual was found. [E1–E3, E6, L3]

**Proposed synchronization contract.**

1. Allocate pseudonymous `session_id`, `task_id`, `segment_id` and restart counter centrally. Store a manifest with version, task position, stimulus, boundaries and hashes independent of filename.
2. Emit explicit markers for first presented stimulus, reading/questions transition, submitted response and actual collector boundaries. Store per-marker browser monotonic time and time origin, server receipt monotonic/UTC, worker SDK system sample or marker timestamp, sequence number and uncertainty. Use post-render browser instrumentation and validate visible onset independently, for example with an optical reference in a lab rehearsal.
3. Repeatedly bracket SDK-system-to-server and browser-to-server associations with round trips. Estimate affine mappings (offset and drift) with low-latency pairs, log round-trip intervals and estimate asymmetric-delay bounds. Report holdout residual error and separate any sleep/reload/clock-adjustment segment. Retain the raw clocks.
4. Prespecify tolerances by endpoint. A provisional engineering target for coarse task aggregation is 95% independent onset/end errors within 100 ms and explicit failure beyond the uncertainty budget. That figure is a proposed test target, not a measured capability. Subsecond fixation-synchronization requirements require a tighter justified tolerance.
5. Reject window or stage assignments that cross an uncertain timing margin, map to overlapping segments, or are missing required markers. Roundtrip metrics alone cannot prove rendered onset; test across task starts, transitions, reloads and varying machine load.

## 9. Data Quality and Exclusion Rules

The read-only flag inventory in the 94,423 retained gaze rows found 90,472 rows with both gaze-point flags valid, 1,300 with exactly one valid, and 2,651 with neither valid. Left and right valid pupil flags occurred on 91,093 and 91,151 rows respectively. These are sample-weighted raw flag counts. Some validity policies additionally require finite, on-display values and verified timing, so these numbers do not describe the quality gate. The device-time interval median was 16,655 µs, with zero nonpositive within-file increments. This does not quantify missing-sample rate or gap tails. [E2, E6]

`QualityPolicy` in main CLOE optionally sets minimum gaze availability, nominal sample ratio and usable nominal ratio, and by default requires a complete window. `evaluate_quality` returns `UNKNOWN` with reasons for absent data, unverified/partial coverage, missing configuration or failing/invalid metrics, otherwise `ELIGIBLE`. `window_oculomotor` suppresses usable features for UNKNOWN. The runner records raw flags and collector status. It has no equivalent window-level quality gate. [E2, E4]

**PROPOSED rules.** Check unique keys, expected task/question counts and rating completeness at ingestion. Distinguish invalid gaze flags among observed samples from missing samples relative to expected time coverage. Compute valid fractions per eye, both/either and by feature type. Apply separate interval, calibration and max-gap requirements. Preserve interruption and partial-session reasons, mark missing TLX or scores as missing, and include eligible behavioral outcomes even when gaze fails for a task. Decide whether one-eye fallback is admissible and record the source. Never convert unusable gaze to a demand class or impute across large gaps. Derive and justify thresholds from calibration and rehearsals before inferential analysis; report eligibility and sensitivity by participant, condition and order.

## 10. Data Processing Pipeline

1. **Acquire.** Runner task CSV and SQLite events already exist. Preserve raw immutable inputs in a governed location.
2. **Validate samples and intervals.** Use main CLOE validity/fusion, gap and recording boundaries. Ensure a calibrated clock mapping and schema adapter before applying them to these sessions.
3. **Extract candidate features.** Main window extraction defaults to 1 s windows and 0.5 s steps in `extract_window_features`. Velocity and segmentation engineering exists. Separate pupil extraction and baseline adjustment remain proposed for this integration.
4. **Gate and aggregate.** In implementation the quality decision can precede usable oculomotor extraction. Integrate gate decisions with aligned within-task/stage windows, exclude UNKNOWN, then reduce eligible windows to one exposure-normalized trial summary. Document whether metrics are weighted by usable time.
5. **Compare independent outcomes.** Join trial TLX and performance once, using the session-task manifest. Analyze within family and participant, and report availability and uncertainty.

No merged participant-level research pipeline output was verified for the five tested people. The main repository's acquisition and degradation/quality outputs constitute separate engineering evidence. [E2, E4–E6]

## 11. Independent Workload Validation

TLX measures retrospective perceived task workload and is an independent subjective reference. It is not continuous ground truth. Accuracy tracks correctness; a participant may preserve it through compensatory effort. Elapsed time combines reasoning/UI and presentation factors. Error patterns can help distinguish misunderstanding from demand manipulation only if scoring and stimulus versions are stable. Treat assigned LOW/HIGH as intended demand and verify with family-specific outcomes. Appropriate within-participant baselines can reduce physiological scale differences, while mismatched luminance and uncertain start times can introduce bias. Avoid interpreting correlation or an isolated ocular feature as workload diagnosis. [E1–E3, E6, L1–L4]

## 12. Statistical Analysis Plan

| Step | Proposed procedure |
|---|---|
| Freeze eligibility and scope | Confirm formal study designation/authorization, four/eight-trial decision, instruments, scoring versions and provenance. Define primary unit (participant), measures, exclusions and precision aim before use in confirmatory work. |
| Describe retained and analyzable data | Counts, reasons, ordered completeness, median/IQR or mean/SD with range, and cohort flow. Report distributions by family, demand and variant and technical failure patterns. |
| Manipulation check | Compute HIGH−LOW TLX per person and family. Show paired values internally, central difference, raw-scale effect and interval. Compare accuracy and task duration separately with attention to floors, ceilings and skew. |
| Ocular analysis | With synchronized data, prespecify one primary ocular statistic such as median pupil change for a comparable validated stage. Compare paired changes and examine participant-centered TLX associations with family held explicit. Report raw units and uncertainty. |
| Repeated-measures options | When justified by adequate participant count, use a parsimonious model with participant intercept and family × demand. Consider order and skill only when supported by data and design. Item accuracy may warrant a binomial model with item structure. Avoid elaborate random effects with sparse data. |
| Missingness and sensitivity | Report missingness by stage, demand and family. Compare complete-pair and eligible-outcome summaries; evaluate quality and timing threshold sensitivity. Keep assumptions explicit and never replace unobserved values with zero. |
| Alternate variants and replication | Estimate strand/variant effects under balanced assignment when sample size permits. If building a predictor, split by participant and preserve test data independently; overlapping windows remain correlated. |
| Adaptive evaluation | Separate protocol with static comparator, paired performance margins, user-control outcomes, interruption and efficacy estimates. |

With five tested people, plots with individual identifiers removed and descriptive engineering summaries are appropriate under approved data handling. Participant-level interval or exact permutation methods require compatible assumptions and can be coarse or unstable at this sample size. Use exact randomization only if the assignment design supports the proposed permutation. Treat exploratory associations as hypothesis-generating, avoid significance claims, and avoid using 20 trial files or thousands of gaze samples as independent sample size. No empirical workload effect was calculated here. [E6]

## 13. Privacy and Ethics

Identifiers are pseudonymous in the operational tables and joined to direct names in SQLite. Current recording paths contain sanitized names and identifier fragments. The reported recording snapshot is tracked in the companion Git checkout. Export omits the identities table and raw gaze, yet answers, generic event payloads, timestamps, pseudonyms and combinations may remain identifying. Researcher access uses a configured shared key and the design is local loopback. Relational deletion leaves gaze files and allocation records; separate withdrawal, backups and Git-history procedures require approval. Checkbox registration is implemented. An institutionally approved consent form, retention schedule and approvals applicable to these sessions were not verified. Prioritize restricted custody, role-specific access, minimal data collection, documented consent version and approval verification before additional collection or sharing. Do not copy raw data into the thesis repository. [E1–E3, E6]

## 14. Existing Recordings and Data Availability

The operator reports five tested people. Twenty CSVs correspond to four tasks in each of five sessions. Data duplicated across two local roots count once. Six complete rows and 24 completed tasks exist in SQLite. The additional session has four collector events of each start/stop type and no matching CSVs in the two inspected directories. Historical classifications, deployed builds, external calibration metadata, a neutral reference and any uninspected recording locations remain open. No session-level linkage to main CLOE-derived feature files was established. Case-level data, identifying recording paths and protected keys are omitted from this documentation. [E6, E7]

## 15. Threats to Measurement Validity

| Type | Threat | Control and validation |
|---|---|---|
| Construct | Workload, effort, visual demand and fatigue are partly overlapping | Independent workload/performance references and predeclared family contrasts |
| Reliability | Small item count, variant and performance wording effects | Independent item review, freeze format and report reliability limitations |
| Temporal precision | Render/receipt offsets, drift, reload and short events | Marker contract, measured residuals and no across-segment interpolation |
| Calibration | Position/light and tracker drift bias gaze/pupil | Per-person target validation, log screen distance and re-check after disruption |
| Ecological validity | Short read-only code and source-hidden reading differ from everyday work | Constrain interpretation; re-evaluate in realistic tasks later |
| Between-person variability | Skill, pupil scale and pace differ | Paired design and individual trajectory/sensitivity review |
| Family comparability | Distinct appearance, memory demands and area exposure | Stage matching and within-family analysis |
| Instrumentation error | Dropouts or low-quality windows can be condition-dependent | Log eligible denominators and QC sensitivity by group |

## 16. Requirements Traceability

| Requirement | Source | Implementation/evidence | Validation method | Status | Action |
|---|---|---|---|---|---|
| Stable record relationships | E1, E7 | SQLite IDs, reproduced schedule joins | Read-only integrity and replay | VERIFIED | Adopt pseudonymous manifest |
| Valid independent outcomes | E1, E3, L1 | TLX/score/timing exist; historical grid/choice deviations | Arithmetic and frozen version check | PARTIALLY VERIFIED | Resolve version and approve form |
| Gaze acquisition | E2, E6 | 20 available CSVs and start/stop metadata | Row shape/count and flag audit | VERIFIED for retained files | Reconcile four unavailable recordings |
| Cross-clock alignment | E2, L3 | Device/system, server/browser values available | Measure visible-boundary residuals against common reference | TO VALIDATE | Implement measurement contract |
| Quality-aware processing | E4, E5 | 43 selected tests passed | Engineering failure modes and live known-target checks | VERIFIED engineering only | Connect to participant tasks and freeze policies |
| Formal statistics | E6 | Five-person testing and proposed plan | Scope approval and preregistered or prespecified analysis | PROPOSED | Confirm provenance, precision and missingness |
| Governed transfer | E1, E2, E6 | Shared key, direct names in local data | Review access, consent and withdrawal across all stores | TO VALIDATE | Obtain institutional review and restrict custody |

## 17. Acceptance Criteria

| Gate | Objective decision | Status |
|---|---|---|
| A4-D1 | Publish data dictionary, evidence counts and independent reference definitions | VERIFIED |
| A4-D2 | Distinguish raw signals, main engineering outputs and unvalidated indicators | VERIFIED |
| A4-I1 | Demonstrate a complete join, checksum/manifest and timestamp uncertainty within approved endpoint tolerance | TO VALIDATE |
| A4-I2 | Verify known-target calibration, predefined quality/exclusion policy and reasoned handling of partial sessions | TO VALIDATE |
| A4-E1 | Supervisor approves eligibility, sources, data scope, estimands, precision and planned analysis | TO VALIDATE |

**Verification.** Read-only SQLite integrity returned ok, version 1 and zero foreign-key violations. TLX means and gaze stop sample counts matched. Nine runner tests and 43 selected main processing tests passed. Exact commands and conditions appear in the handoff index. Live calibration, optical onset, formal association tests and a joined research export were NOT EXECUTED.

## 18. Final T01-A4 Verdict

**IN PROGRESS.** A self-contained measurement plan, data dictionary and structural review are complete. Synchronized timing, common evidence custody and quality-policy validation for participant sessions remain open. Existing physical recordings and passing processing tests provide distinct supporting evidence. Formal workload validation and adaptive efficacy are still pending.

## 19. References and Evidence Index

- E1. `Study-Runner: backend/app/models.py`, `backend/app/database.py`, `backend/app/main.py` (`record`, `event`, `submit`, `tlx`, `export`, `delete`) and `backend/tests/test_flow.py`.
- E2. `Study-Runner: backend/app/tobii.py`, `backend/app/tobii_worker.py`, `backend/tests/test_tobii.py`, `frontend/src/main.tsx` and `frontend/src/RatingScale.tsx`.
- E3. `Study-Runner: docs/DATA_DICTIONARY.md`, `docs/FUTURE_TOBII_INTEGRATION.md`, `docs/VALIDATION.md`.
- E4. `CLOE: backend/processing/gaze_processing.py`, `backend/processing/invalid_gaze_processing.py`, `backend/processing/gaze_velocity.py`, `backend/processing/movement_segmentation.py`, `backend/processing/window_features.py`, `backend/processing/quality_gate.py`, `backend/processing/window_oculomotor.py`, `backend/processing/quality_window_integration.py` and `backend/processing/recording_boundaries.py`.
- E5. `CLOE: experiments/M0-03-gaze-processing.md`, `experiments/M0-04-oculomotor-features.md`, `experiments/M0-05-controlled-data-collection.md`, `data/processed/degradation/`.
- E6. `CLOE-Study-Runner: handoff/T01-A5-study-runner-evidence-for-CLOE.md` v1.1 and five-person operator clarification; `CLOE: docs/research/T01-A2-experimental-protocol.md`.
- E7. `Study-Runner: cloe.sqlite3`, `Study-Runner: recordings/`, `CLOE-Study-Runner: recordings/`, read-only aggregate evidence.
- L1. [NASA instrument](https://www.nasa.gov/human-systems-integration-division/nasa-task-load-index-tlx/) · [Hart, 2006 retrospective](https://www.nasa.gov/wp-content/uploads/2026/01/hfes-2006-paper.pdf).
- L2. [Dunn et al. reporting guideline](https://doi.org/10.3758/s13428-023-02187-1) · [Krejtz et al. high-frequency fixed-gaze experiment](https://doi.org/10.1371/journal.pone.0203629).
- L3. [Tobii SDK clocks](https://www.developer.tobiipro.com/commonconcepts/timestamp-and-timing.html) · [Tobii Nano device information](https://www.tobii.com/products/discontinued/tobii-pro-nano).
- L4. [Chen et al. diverse task loads](https://doi.org/10.1111/bjep.12577) · [Wu et al., Results §4.2](https://doi.org/10.3390/app142411975).