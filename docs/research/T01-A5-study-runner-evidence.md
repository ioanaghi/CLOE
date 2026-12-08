# T01-A5 — Experimental Platform Implementation, Protocol Review and Documentation

## 1. Document Control

| Field | Value |
|---|---|
| Project | CLOE Study Runner |
| Thesis | CLOE — Cognitive Load Occlusion Engine |
| Task ID | T01-A5 — Protocol Review and Documentation |
| Review date | 2026-12-08, Europe/Bucharest |
| Version | 1.1 |
| Source repository | `CLOE-Study-Runner` Git checkout and adjacent runnable `Study-Runner` working directory |
| Reviewed commit | `35b25e1564f3ff590843f2fafdacfbdbb2c821e2` for the checkout. The runnable directory has no independent Git metadata. |
| Evidence status | Source inspection, isolated software tests, read-only aggregate data audit, and protocol comparison |
| Overall status | **PASSED WITH DOCUMENTED LIMITATIONS** for T01-A5 documentation. Readiness for a future formal study remains unverified. |
| Intended destination | `CLOE/docs/research/T01-A5-study-runner-evidence.md` |

`SUPPORTED` denotes a finding within the scope of a cited specification or publication. `OBSERVED` denotes a recorded or measured fact. `VERIFIED` denotes direct inspection or a successful check. `IMPLEMENTED` denotes behavior present in code. `PROPOSED` denotes a planned method or control. `TO VALIDATE` denotes a pending check or study. `NOT INSPECTED` denotes unavailable or unexamined evidence. `BLOCKED` denotes a dependency that prevents acceptance. Feasibility additionally uses `PARTIALLY VERIFIED` for mixed evidence.

## 2. Executive Summary

The runnable prototype implements a four-activity, within-participant workflow covering C++ and document comprehension at two intended demand levels. It persists assignments, answers, scores, questionnaire ratings and events, and optionally collects binocular Tobii data. The runnable copy passed nine backend tests and two frontend tests, TypeScript checking, and Vite bundling. Four backend tests failed in the Git checkout because its layout cannot resolve required stimulus and key inputs.

The retained database contains six complete sessions, 24 scored task results and 24 TLX records. Twenty gaze files matched 20 tasks across five sessions. Both recording directories contain the same 20 file contents. All 24 tasks have collector start and stop metadata, but the inspected directories contain four fewer task recordings. Four TLX records contain off-grid values and four historical tasks have answers outside the current options. The remaining records also lack a frozen per-session protocol manifest. The study operator reports testing with five people. The five gaze-linked sessions are consistent with that account. The sixth database session is an additional record of unverified provenance and is excluded from the reported participant count. [E9–E10] These observations establish software and data provenance bounds without establishing study validity.

## 3. Relationship Between CLOE and CLOE Study Runner

CLOE's Phase A protocol asks whether gaze data of adequate quality can be acquired and whether prespecified features covary with intended demand and perceived workload. Phase B proposes a separate comparison between static and adaptive interfaces. The runner implements static data collection appropriate for investigating Phase A, subject to protocol reconciliation. The main repository contains separate acquisition and processing work. Its prior engineering logs do not establish device calibration or synchronization for the runner sessions. [E1, E5, E8]

The main draft specifies eight trials across both variants per cell, native editor and local browser tasks, baselines, practice, breaks and a proposed time limit. The runner presents four trials, uses its own browser UI for both activities and assigns one variant per cell. Its reading task uses local DOCX text. The four-trial protocol and the main eight-trial draft need an explicit version decision before recruitment. [E1–E4, E8]

## 4. Research Motivation and Objectives

A separate runner isolates standardized stimulus delivery, consent gating, assignment and outcome collection from the adaptive interface. Two families permit testing whether apparent workload associations transfer beyond a single visual and reasoning context. Code comprehension depends on syntax and program tracing. Document comprehension depends on reading, recall and interpretation. Their gaze patterns can differ even under identical perceived workload. Estimate demand effects within family and test family-by-demand effects before interpreting cross-family similarities. These are design rationales and proposed analyses. No development meeting record establishing author intent was identified. [E4, E8]

## 5. Requirements and Scope

The reviewed scope covers registration, ordered activity delivery, A/B assignment, correctness scoring, task-level workload ratings, event persistence, research administration, export and optional gaze acquisition. The audit compares source, local data and main protocol documentation. Evidence supports current software behavior and historic recording structure. Dataset approvals, participant classification, measurement validity, phase-specific scientific outcomes and adaptive-interface efficacy require separate evidence. [E1–E9]

## 6. Development Methodology

Git records an initial README commit `801f8bc` on 2026-11-24, a bulk application commit `cf24c98` the same day and a recording commit `35b25e1` on 2026-11-25 adding 20 files. This is the recoverable chronology. Sections 7–8 describe implementation in dependency order. The sequence of local design iterations, authorship of individual changes and exact deployed versions used for the retained sessions are unverified. Historical documents refer to free-text answers and a previous TLX control. Current implementation uses fixed choices for both. [E2, E3, E6, E7]

The evidence hierarchy was actual source and runtime checks for functionality, read-only record inspection for observations, and protocol documents for intended behavior. Tests used temporary or in-memory relational storage and simulated acquisition. Historical validation notes were reviewed alongside fresh checks. [E6, E9]

## 7. System Architecture

```mermaid
flowchart LR
    P[Participant browser] --> F[React and Vite]
    R[Researcher browser] --> F
    F -->|HTTP JSON and ZIP| A[FastAPI]
    A -->|SQLAlchemy| D[(SQLite)]
    A --> S[Stimulus JSON, C++ and DOCX]
    A --> K[Private answer keys]
    A --> C[Tobii collector]
    C -->|Subprocess control| W[SDK worker]
    W -->|Gaze subscription| T[Tobii tracker]
    W --> G[(Gaze CSV files)]
```

The Vite development proxy forwards `/api` to loopback port 8000, and the backend allows loopback frontend origins on port 5173. SQLite is the application store. The optional worker separates the SDK interpreter from the application environment. Session state and recording files have different persistence boundaries. The runnable directory provides the complete layout depicted here. [E1–E5]

## 8. Step-by-Step Implementation Documentation

### 8.1 Initial Project Setup

The React 18/TypeScript frontend uses Vite, Tailwind/PostCSS and Vitest. Python requirements include FastAPI, SQLAlchemy and python-docx. The README describes Python and Node environments, loopback startup and an optional separate SDK interpreter. The review used the existing Python 3.10.11 environment and verified the runnable bundle. The Git checkout flattens the backend into `app/`, while `database.ROOT` still walks two parents and the scorer expects `backend/answer_keys.json`. This layout prevents a standalone checkout from executing the full workflow. [E1, E2, E6, E7]

### 8.2 Backend Architecture

`app.main` owns API routing, validation and state transitions. `session_for` authenticates a session, `active` selects its first unfinished task and `record` appends an event. Participant routes are `GET /api/config`, `POST /api/sessions`, `GET /api/sessions/{sid}` and four POST subroutes under `/api/sessions/{sid}/` named `start`, `events`, `submit` and `tlx`. Research routes are `GET /api/research/sessions`, `DELETE /api/research/sessions/{sid}`, `GET /api/research/stimuli` and `GET /api/research/export`. The prototype uses request validation and 401, 404, 409, 422 and collector 503 responses. Tests cover selected authorization and state failures. Missing assets produced file errors in the standalone checkout. [E1, E6, E7]

### 8.3 Frontend Architecture

`App` switches among registration, start prompt, activity, TLX, completion and researcher views. `api`, `refresh` and `action` implement calls, error propagation and state refresh. Credentials remain in browser local storage until the user finishes or a 404 invalidates the saved session. Answer selections and TLX values are component state. Reload can resume persisted state while losing unsubmitted responses and resetting the elapsed-time reference. `RatingScale` owns the six-choice controls. Component testing and bundling passed. Full browser navigation, accessibility and display consistency remain unverified. [E2, E6, E9]

### 8.4 Database and Persistence

`Participant` stores a UUID and creation time, `Identity` stores the linked name, and `StudySession` stores token hash, lifecycle status and assignment provenance. `Task` stores activity position, state, timing and JSON values. `Event` stores event type, task/session join fields, server UTC and timing/payload values. `AssignmentSlot` retains allocations after deletion. `database.get_db` scopes SQLAlchemy sessions. Startup initializes SQLite schema version 1 and rejects non-SQLite, unknown versions and unversioned populated databases. No automated migration, backup or recovery process is implemented in this code. The database integrity check passed. [E1, E6, E9]

### 8.5 Participant Registration

`create` requires a nonblank name and affirmative consent, generates participant and session UUIDs and returns a random resume token while persisting its SHA-256 digest. It creates the identity, session and four tasks in the registration transaction. Names are directly readable through the identity table and embedded in gaze directory and file naming. Operational records use linkable pseudonyms. The consent checkbox gates registration, while the schema lacks consent text version, standalone consent timestamp, and separate gaze-consent state. Evidence of completed institutional consent procedures was unavailable. [E1, E2, E5, E9]

### 8.6 Experimental Task Assignment

`assignment(index)` shuffles all 24 permutations of C-L, C-H, R-L and R-H with seed 240117. It divides the retained zero-based allocation index into blocks of 48, selects the order by row modulo 24, and draws four variants with a seed derived from the base seed, block and order. The second occurrence of each order complements each variant. A full allocation block has each order twice, each condition in each position 12 times, and 24 A and 24 B appearances per condition. Each participant sees every condition once. The seed/index are stored and all retained schedules replayed. Early stopping, deletions and incomplete blocks can distort the realized distribution. Retention explains why slot count and session count can differ, but individual slot dispositions remain unknown. [E1, E6, E9]

### 8.7 C++ Task Implementation

The frontend displays read-only code with line numbers and basic syntax highlighting. Each task asks for program output, identification of a logical error and a correction. The LOW fixtures trace single counters for positive or even values. The HIGH fixtures introduce coupled state or multiple updates through streak and score, or balance and alerts. Four code files span 9–13 lines. The runner neither compiles submitted code nor accepts edits. A participant submits one of four fixed options for each of three questions. `submit` requires membership in the option list, then compares stripped answers case-insensitively with backend-held accepted strings to produce per-item scores. Fixture tests verify uniqueness of keyed choices. Semantic correctness still requires independent review. For example, the C-L-B input has equal counts of odd and even values, so the printed count alone cannot expose its parity error. The README identifies the code as replacement stimuli. [E1, E2, E4, E6]

### 8.8 Document Comprehension Tasks

`public_stimulus` extracts nonempty DOCX paragraphs and recognizes headings by style name. The browser renders these as headings and paragraphs, with no Word dependency on the participant machine. It does not reproduce original pagination or layout. The reading panel can emit scroll events before the participant opens the questions, which hides the document and switches the persisted task state. This changes the demand toward recall as well as comprehension. The same scoring process applies, with four options per question. `questions_open` writes reading duration. `submit` stores overall elapsed time and export derives combined question-stage time. A scroll position records an interaction. [E1, E2, E4]

| Stimulus | Content and observed size | Intended manipulation |
|---|---|---|
| R-L-A | Shared calendar, 136 words | Retrieve directly stated details |
| R-L-B | Shared equipment list, 136 words | Retrieve directly stated details |
| R-H-A | Notifications and review, 146 words | Reason about trade-offs and appropriate comparison outcomes |
| R-H-B | Caching and freshness, 152 words | Reason about trade-offs and appropriate comparison outcomes |

Word counts are whitespace-delimited DOCX XML counts including headings. Topic familiarity, document length, vocabulary and inferential depth vary together. Equivalent A/B difficulty and matched visual demand remain `TO VALIDATE`. [E4, E9]

### 8.9 NASA-TLX Integration

After answer submission, all six dimensions appear on a single questionnaire screen. Mental, physical and temporal demand, effort and frustration use Very low to Very high. Performance uses Perfect to Failure, with the current prompt asking about insecurity. This wording can shift the item toward confidence. The participant chooses 0–5, which the UI transforms to 0, 20, 40, 60, 80 or 100. Backend `Ratings` permits any integer 0–100 per dimension. `tlx` stores each dimension and the arithmetic mean, then completes the task and, after task four, the session. This is a six-choice adaptation using unweighted Raw TLX scoring. Its granularity and wording differ from the official form. The older documentation describes an explicitly confirmed slider state. Four historical records are incompatible with values produced by the current UI alone, and all stored means reconcile. Their origin cannot be attributed to an earlier UI from this evidence. [E1–E3, E6, E9, L1–L2]

### 8.10 Data Recording and Event Tracking

`start` starts the optional worker before refreshing to the activity and records `task_start`, `tobii_start`, and for reading `document_open`. These marks precede confirmed render. `event` stores reading transitions and permitted interaction payloads. Scroll sends are best effort and can fail silently. `submit` validates answers and stops the collector before persisting scores, recording the stop and advancing to TLX. Recording therefore may include request and render delays before the stimulus and time at submission. The worker flattens tuple components and writes gaze rows with SDK timestamps and validity. Device acquisition state lives in server memory. Restart or unsuccessful stop can leave a started task with no recoverable worker. There is no common-clock marker or render acknowledgement. [E1, E2, E5]

### 8.11 Researcher Dashboard

Research access uses a configured shared key in a request header. The dashboard lists pseudonymous sessions, status and creation time, stimulus position and status, elapsed time, question scores and TLX mean. It browses the stimulus inventory without editing it. Deletion removes the relational session, identity, participant, tasks and events, and preserves tracking files and allocation slots. There is no independent participant management, role model, access audit or configuration editor. [E1, E2, E6]

### 8.12 Results Export

`export` produces an in-memory ZIP with UTF-8 CSV files for participants, sessions, task results, item responses, TLX and events, plus `metadata.json` with version, seed, protocol name and current definitions. Join fields are participant, session and task IDs. Question-stage time is the nonnegative difference between elapsed and reading time. Current stimulus metadata is read at export, so it cannot identify each historical session's inputs. The export excludes the identity table and raw gaze. The test verifies the exact member set, omission of a test name and a known TLX mean. Historical answer and generic event fields still need disclosure review. Pseudonyms and timestamps remain linkable. [E1, E3, E6, E9]

## 9. Existing Experimental Recordings

### 9.1 Available Data Inventory

The study operator confirms testing Study Runner with five people. The audit independently verified five gaze-linked sessions with four recordings each. The formal designation of this exercise as a pilot or a formal study is unverified. The additional database-only session is classified as **EXISTING RECORDING — STUDY STATUS UNVERIFIED**. [E9–E10]

| Data category | Storage location | Format | Available records | Verification status |
|---|---|---|---|---|
| Participants and restricted identities | `Study-Runner/cloe.sqlite3` | SQLite | 6 participant rows and 6 identity rows | OBSERVED counts only |
| Sessions and retained allocations | Same | SQLite | 6 sessions, 12 allocation slots | VERIFIED status and replay |
| Activity results | Same | SQLite / JSON | 24 tasks, 72 answer entries and 72 score entries | VERIFIED cardinality and scoring replay |
| Workload ratings | Same | SQLite / JSON | 24 task-level assessments | VERIFIED arithmetic. Four off-grid records. |
| Behavioral and acquisition events | Same | SQLite / JSON | 769 timestamped rows | VERIFIED event counts, UTC parse and task linkage |
| Raw binocular gaze | `Study-Runner/recordings/` and `CLOE-Study-Runner/recordings/` | CSV | 20 distinct file contents, 94,423 rows across 5 sessions | VERIFIED identical content sets and task linkage |
| Existing persisted results export | Runnable directory, excluding dependencies and raw recordings | ZIP, CSV, JSON | No saved results export identified in the checked paths | NOT INSPECTED outside those paths |
| Export generated in a simulation | In-memory API test output | ZIP of six CSVs and JSON metadata | One tested synthetic four-activity export | VERIFIED in test |
| Consent forms, calibration, display settings and clock-alignment evidence | Session-level companion artifacts | Unestablished | No supporting artifact identified in the inspected runner directories | NOT INSPECTED |
| Main CLOE acquisition evidence | `CLOE/data/`, `CLOE/experiments/` | Separate project artifacts | Reviewed only for project context | NOT INSPECTED for session-level linkage |

### 9.2 Recorded Session Overview

Six retained sessions were complete and zero retained sessions were incomplete. This snapshot cannot establish historical completion or withdrawal rates. All sessions contain four tasks. The registration-to-completion spans were 1.23–10.34 minutes, median 6.68. Browser elapsed intervals were 4.30–181.63 seconds, median 74.73. Reading-stage intervals were 1.87–118.32 seconds, median 43.42. These administrative and browser intervals are descriptive. The six rows count database sessions. The study operator reports five people tested. The origin of the additional database record and uninterrupted timing are unverified. [E9–E10]

| Condition | SQLite A/B | Available gaze files A/B |
|---|---:|---:|
| C-L | 5 / 1 | 4 / 1 |
| C-H | 3 / 3 | 3 / 2 |
| R-L | 2 / 4 | 2 / 3 |
| R-H | 4 / 2 | 3 / 2 |

### 9.3 Data Completeness

All tasks have answers, scores, TLX, start/end timestamps and elapsed times. Twelve have reading durations. All 769 event rows have a UTC timestamp. Event counts are 24 each for task start, answers submitted, TLX submitted, Tobii start and Tobii stop, plus 12 each for document open and questions open, and 625 scroll events. Every event joined to its task and session. No duplicate session/position pairs, non-four-task sessions, or reading durations exceeding elapsed duration were found. Twenty of 24 tasks have available gaze. Four tasks in one session have successful stop metadata totaling 8,614 reported samples, with no corresponding files in either inspected directory. The cause remains unknown. [E9]

### 9.4 Data Quality and Limitations

SQLite returned `integrity_check = ok`, schema version 1 and zero foreign-key violations. Current keys reproduce historical per-item scores, but four task records contain answers outside current choices. Four workload records contain at least one off-grid dimension. Counts can overlap and are reported separately. Without frozen inputs, pooled outcome comparisons would risk mixing incompatible protocols. No correctness or workload effect was estimated.

The 20 CSVs have one common header with device/system timestamps, gaze positions and origins, pupil diameters and field validity for each eye. Row counts range from 258 to 10,905. All rows had the expected field count and per-file device timestamps increased. Observed invalid gaze-point flags totaled 3,330 left and 3,272 right, from 94,423 rows per eye. These marginal counts do not quantify binocular usable time or fixation quality. Median device interval was 16,655 µs. Gap tails, pupil validity and calibration error were outside the completed checks. [E5, E9, L4]

### 9.5 Relationship to Eye-Tracking Data

Recorded start payloads report Tobii Pro Nano at 60 Hz for all 24 tasks. All 20 inspected CSVs matched the database on session directory, task position and stimulus ID, and their row counts matched stop payload sample counts. This verifies file association. SDK system time, server UTC and browser monotonic time still require an explicit mapping and measured error. File association and nominal rate do not establish synchronization at stimulus onset or at reading/question transitions. No live tracker run was executed during the audit. [E5, E8, E9, L3–L4]

## 10. Technical Validation and Testing

| Check | Result | Scope |
|---|---|---|
| Runnable backend pytest | 9 passed, 1 Starlette TestClient deprecation warning | Counterbalancing, stimulus/key coverage, complete simulated API flow and export, retained slots and fake worker lifecycle |
| Standalone checkout pytest | 5 passed, 4 failed, 1 equivalent warning | Missing expected stimulus/key inputs affect complete flow, deletion/slot export and two stimulus tests |
| Frontend Vitest | Initial sandbox launch failed before collection. Approved retry passed 2/2. | Arithmetic and discrete rating component |
| TypeScript and Vite | Type check passed and Vite bundled 31 modules to a temporary directory | Compile/bundle checks |
| Dependency consistency | `pip check` passed | Installed runnable Python environment |
| Data integrity, replay and file audit | Read-only checks completed with differences described in §9 | Storage structure and artifact linkage |
| Full browser/researcher rehearsal, live calibration, restart fault injection, rendered timing accuracy | NOT EXECUTED | Required before operational pilot acceptance |

Historic `VALIDATION.md` reports four passing tests and blocked frontend validation, and describes older inputs. The current source and fresh checks supersede those claims for this review. `tests/test_tobii.py` tests a fake SDK stream and checks setup errors, so it cannot establish physical device behavior. [E3, E6, E9]

## 11. Experimental Protocol Description

1. **Prepare the station.** The current README documents loopback startup with a researcher key and optional separate SDK interpreter. The proposed study procedure additionally requires ethics clearance, frozen fixtures and scoring, fixed display/lighting, calibration with independent validation, and a dry run.
2. **Register and instruct.** Explain voluntary participation, recording scope, withdrawal and data retention using the approved materials. The current app requires a name and a consent checkbox before allocating activities. A standardized practice activity is proposed outside the runner.
3. **Run four assigned trials.** Begin one activity at a time. If enabled, acquisition starts before the stimulus is delivered. Participants inspect C++ or read the document and then answer three questions. Code and its questions share the screen. Reading answers follow removal of the document. The current session is self-paced.
4. **Submit and rate.** Submit answer choices, end acquisition, then complete six subjective workload ratings. Repeat for all four conditions. Record deviations, interruptions, breaks, recalibrations and any off-protocol help using the prepared run sheet.
5. **Debrief and verify.** Confirm complete/incomplete status, item and questionnaire counts, acquisition files and associations, and any quality exclusions. Export under researcher access and retain only approved material. Explain withdrawal and debrief as agreed in the approved protocol.

`PROPOSED` run-sheet controls include scheduled rest, tracker calibration, standardized practice, consent version records, independent gaze checkpoints, data retention and withdrawal procedures. Reconcile this workflow with the main CLOE draft before labeling any run as a pilot or formal session. [E1–E5, E8]

## 12. Feasibility Assessment

| Area | Assessment | Evidence and condition for progression |
|---|---|---|
| Application startup and operation | PARTIALLY VERIFIED | Python API starts inside TestClient and frontend bundles. Standalone Git layout fails four tests. Live loopback/browser rehearsal remains untested. |
| Frontend/backend communication | PARTIALLY VERIFIED | Proxy and API contract inspected. TestClient bypasses browser, proxy and rendering. |
| Database persistence | VERIFIED | SQLite readback, schema integrity and isolated lifecycle passed. Backup/restore and concurrent operation remain untested. |
| Task execution and scoring | PARTIALLY VERIFIED | Complete simulated API flow and fixture checks. Independent content review and end-user rehearsal outstanding. |
| Data collection and recordings | PARTIALLY VERIFIED | Existing linked gaze and application data. Four missing gaze files and invalid flags require disposition. |
| Timing accuracy | PARTIALLY VERIFIED | UTC and browser fields exist. Reload, rendering and device clock alignment remain unresolved. |
| NASA-TLX collection | PARTIALLY VERIFIED | Six items and raw mean checked. Historical off-grid values, wording and scale acceptance remain unresolved. |
| Error handling | PARTIALLY VERIFIED | Expected auth/state errors and simulated detector setup failures. No live interruption or recovery trial. |
| Data export | PARTIALLY VERIFIED | Synthetic ZIP tested. Operational export disclosure review and restore exercise pending. |
| External acquisition integration | PARTIALLY VERIFIED | Collector source and historical trial associations verified. No common timing reference with the main CLOE acquisition pipeline. |
| Live tracker calibration and signal validation | NOT INSPECTED | Physical rehearsal and session-level calibration logs unavailable. |
| Task allocation | VERIFIED | Deterministic block properties and retained schedule replay verified. Consistent realized balance remains a recruitment and analysis issue. |
| Session duration and burden | PARTIALLY VERIFIED | Historical administrative intervals available. About 40 minutes in UI is a fixed estimate. Supervised pilot must measure setup, practice, rest and completion separately. |
| Task clarity, learning and fatigue | PROPOSED | Use neutral instructions, practice and scheduled breaks. Conduct comprehension and burden checks with the target population. |
| Researcher supervision | PROPOSED | Assign a trained operator and record deviations and assistance. |
| Readiness for another participant study | PARTIALLY VERIFIED | Resolve approved protocol, access/consent, reproducibility, browser/device rehearsal and handling of missing data. |

**Hardware.** The expected device is the USB-connected Tobii Pro Nano at nominal 60 Hz. At this rate adjacent nominal samples are about 16.67 ms apart. Sampling interval does not establish accuracy, sensor latency or clock alignment. Before data collection, record system, SDK and tracker versions, display geometry, viewing distance and environmental settings. Calibrate per participant, independently validate against known targets, and repeat validation after tracking or posture changes. Specify acceptable calibration error, both/either-eye eligibility, maximum gaps and minimum usable fraction before evaluating gaze endpoints. Observe device and SDK system times, and validate a mapping to the rendered trial markers with repeated start/end tests and drift estimates. Report invalid samples and gaps by task and condition. Treat fixation metrics as algorithm-dependent and qualify ordinary saccade measures with sensitivity checks. Exclude microsaccade detection and fine saccade dynamics from 60 Hz endpoints. Aggregate gaze only over verified windows. No gaze feature by itself is sufficient to classify cognitive workload. [E5, E8, E9, L3–L4]

## 13. Risk Register

Ratings are qualitative engineering judgments (L low, M medium, H high). Residual ratings assume the indicated mitigation works. These ratings are independent of observed frequencies.

### Observed conditions or implementation deficiencies

| ID | Description | Probability | Impact | Mitigation | Detection | Residual risk | Evidence |
|---|---|---|---|---|---|---|---|
| O01 | Realized A/B imbalance | H | M | Allocate to auditable schedules and report retained distributions | Cross-tab by order, condition and variant | M | §9.2, E1 |
| O02 | Missing gaze files despite successful stop | M | H | Record manifest checksums and verify copy/readback at exit | Reconcile file inventory and sample counts | M | §9.3 |
| O03 | Invalid gaze samples | H | H | Calibrate, validate and apply predeclared validity/gap rules | Validity flags, missingness and usable windows | M | §9.4 |
| O04 | Identifiable gaze paths and tracked raw files | H | H | Use pseudonym-only filenames, restricted storage, separate linkage and institution-approved remediation | Review tracked tree, export and withdrawal rehearsal | M | E5, E7, §9 |
| O05 | Consent audit information absent in schema | H | H | Capture approved version, scope and timestamp in restricted records | Compare participant records against approved materials | L | E1, E2 |
| O06 | Software/input drift | H | H | Freeze signed-off instructions and manifest including UI revision and scoring files | Validate against frozen choice and TLX schemas | M | §9.4, E3 |
| O07 | Inaccurate timing after reload or around rendering | M | H | Record stimulus-visible events and mark interrupted intervals | Reload tests and independently observed onset | M | E1, E2 |
| O08 | Undetected clock offset or drift | M | H | Record common markers and set analysis-specific timing tolerance | Compare start/end residual error over repeats | M | E5, §9.5 |
| O09 | Scoring key or item design may fail to discriminate | M | H | Independent semantic key review and pilot item analysis | Replay expected answers and measure item discrimination | M | §8.7, E4, E6 |
| O10 | Browser and deployment inconsistencies | H | M | Package reproducibly and test production layout and target viewport | Clean environment and participant/researcher walkthrough | L | §10, E7 |

### Anticipated risks

| ID | Description | Probability | Impact | Mitigation | Detection | Residual risk | Evidence |
|---|---|---|---|---|---|---|---|
| A01 | Intended LOW/HIGH may fail to separate demand | M | H | Match stimuli within families and predefine manipulation check | Family-specific TLX and performance contrasts | M | E4, E8 |
| A02 | Learning and repeated exposure | M | M | Neutral practice, complementary variants and sequence model | Position, exposure and carryover diagnostics | M | E1, E8 |
| A03 | Fatigue or sleepiness | M | H | Scheduled breaks and burden checks | Run sheet, alerts and late-task trend | M | E8 |
| A04 | Programming experience changes difficulty | H | H | Measure proficiency and limit or stratify recruitment | Screen and estimate proficiency interaction | M | E4, E8 |
| A05 | English proficiency alters reading and TLX | H | H | Consistent language criteria, reviewed plain wording and practice | Screening and comprehension probe | M | E2, E4 |
| A06 | TLX response bias or misunderstanding | M | M | Neutral instructions, anchors and private responses | Pilot debrief and response distributions | M | §8.9, L1–L2 |
| A07 | Calibration degrades during task | M | H | Validate between blocks and after repositioning | Target validation and validity drift | M | E8 |
| A08 | Lighting or brightness drives pupil variation | M | H | Fix display and illumination, record deviations and baseline | Setup records and pupil/illumination checks | M | E8 |
| A09 | Session interruption stalls collector | M | H | Defined abort/segment behavior and supervised recovery | Simulated restart and tracker loss | M | E5 |
| A10 | Database/export loss | M | H | Access-controlled backup, independent manifest and restore exercise | Restore test and export checksum verification | L | E1, §9.3 |
| A11 | Missing answers or ratings after interruption | M | H | Completion gate, explicit dropout state and planned missing-data analysis | Compare expected vs observed responses and log all interruptions | M | E1, §9.2 |

## 14. Confounding Variables and Controls

The existing controls listed below describe the code or audited evidence. Suggested controls require pilot or protocol verification.

| Variable | Mechanism and possible distortion | Control and present coverage | Remaining validation |
|---|---|---|---|
| Participant experience | Familiarity with experiments reduces novelty and latency | Standard orientation and capture previous study exposure. No runner measure. | Compare first-time and experienced participants. |
| Programming proficiency | Experts chunk C++ differently and may show lower load at both demands | Brief C++ screen and family-specific analysis. No runner measure. | Inspect ceiling/floor and proficiency interactions. |
| Reading proficiency | Faster decoding reduces reading time independently of reasoning | Short matched comprehension screen. No runner measure. | Verify reading outcomes across ability levels. |
| Subject familiarity | Knowledge of caching or similar concepts eases inference | Record familiarity after task and match topics. Current topics differ. | Pilot variant-level topic effects. |
| Language proficiency | Changes parsing speed and TLX interpretation | Predefined English proficiency and standardized instructions. Current stimuli are English. | Verify understanding and burden. |
| Document length | More words increase exposure and potential fixation counts | Match lengths or predefine exposure normalization. LOW 136 each, HIGH 146–152. | Check length effect and model sensitivity. |
| Text complexity | Vocabulary and sentence structure can mimic demand | Match readability while retaining reasoning manipulation. No measured equivalence. | Review readability and comprehension. |
| Visual complexity | Code density, colors and question display drive scan patterns | Fix viewport/layout and quantify visual properties. Two different renderers are implemented. | Measure family/demand visual differences. |
| Screen brightness | Pupil diameter reacts to display luminance | Fix and log monitor configuration. No session evidence. | Check reproducibility and pupil baseline. |
| Ambient illumination | Light changes evoke pupil response unrelated to workload | Consistent lighting and deviation log. No session evidence. | Recheck baseline stability. |
| Time pressure | Hurried ratings and response trade-offs respond to time limits | Same approved pacing instructions. Runner offers self-paced tasks. | Test caps or absence of caps in pilot. |
| Task order | Carryover and fatigue correlate with assigned position | Deterministic full blocks. Observed retained subset is small. | Review realized balance and model position. |
| Repeated exposure | Familiarity lowers difficulty and allows memory shortcuts | One variant per cell per session. No evidence of repeat-enrollment tracking. | Record prior exposure and decide exclusions. |
| Motivation | Effort and persistence vary with engagement | Standard scripts, incentives and break policy. No measure in runner. | Use neutral debrief and inspect disengagement. |
| Fatigue | Late-session fatigue alters behavior and ocular features | Order allocation partially addresses sequence. Breaks are external. | Measure session burden and decline across trials. |
| Sleepiness | Arousal affects gaze and subjective responses | Brief appropriately approved baseline self-report. No runner measure. | Define handling for low alertness. |
| Posture | Eye distance and angle affect validity and pupil geometry | Standard seat and distance with accommodations. No session evidence. | Validate tracking after posture changes. |
| Eye-tracking quality | Differential missingness can bias condition-level features | SDK validity is retained. No in-runner quality gate. | Prespecify quality thresholds and sensitivity analyses. |
| Device configuration | Scaling and sampling settings affect exposure and feature estimates | Freeze SDK, tracker, display and browser settings. Model and nominal rate logged. | Record geometry/software and repeat cross-device checks if relevant. |

Code and reading should be compared chiefly through within-family demand contrasts. The reading task hides the source before questioning while code remains visible. Whole-trial gaze features therefore mix different task stages and response affordances. Match exposure windows where defensible and analyze reading and answering stages separately when markers are validated. [E2, E4, E8]

## 15. Methodological Validity Assessment

| Dimension | Assessment and action |
|---|---|
| Construct validity | Demand labels encode intended manipulation. Raw TLX reflects retrospective perceived workload at task level. Correctness and duration capture task performance, which can reflect skill, speed–accuracy trade-offs and strategy. Gaze features may reflect visual search, lighting or fatigue. Test convergence across prespecified outcomes and report disagreements. [E4, E8, L1–L4] |
| Internal validity | Within-participant contrast and order counterbalancing help, with residual variant imbalance and family-specific UI, familiarity, exposure and timing confounds. Freeze conditions, track deviations and prespecify family-by-demand and order analyses. [E1, E2, E8, E9] |
| External validity | The retained data lack verified recruitment and study classification. Short English synthetic materials and selected equipment constrain generalization to natural desktop tasks and other populations. [E4, E8, E9] |
| Ecological validity | A read-only debugging exercise and sequential document questions represent bounded comprehension activities. They differ from everyday editing, navigation and multitasking. Document those boundaries when discussing CLOE deployment. [E2, E4] |
| Reliability | Deterministic assignment and score arithmetic are reproducible. Inter-variant reliability, calibration stability, questionnaire granularity and temporal feature robustness require testing. [E6, E8, E9] |
| Reproducibility | Preserve versioned stimulus bytes or controlled hashes, scoring keys, configuration, acquisition clock metadata, analysis code and release layout. Current ZIP describes definitions at export time, and the standalone checkout is incomplete. [E1, E7] |

Use task-level TLX as an outcome or task-level reference. Repeating a task rating across gaze windows does not create independent labels or continuous cognitive-load ground truth. Treat windows within a participant as correlated. For predictive work, separate participants between train and test, preserve held-out acquisition batches where feasible, and establish generalization and uncertainty independently of intervention testing. Phase B should separately compare adaptive and static conditions, measure workload, performance, interruptions and override outcomes, and include a fail-safe to restore normal display under uncertain sensing. [E8, L1–L4]

## 16. Acceptance Criteria

### A. Protocol documentation complete

| ID | Requirement | Evidence | Verification method | Status | Remaining action |
|---|---|---|---|---|---|
| D01 | Describe versioned scope, architecture, lifecycle and actual files | §§1–8 | Cross-check implementation and history | VERIFIED | Retain alongside main protocol |
| D02 | Inventory recordings with aggregate quality and provenance limitations | §9 | Read-only checks and privacy review | VERIFIED | Resolve unknown study status separately |
| D03 | Define feasibility, risks, confounds, validity and decision gates | §§12–17 | Review criteria and traceability | VERIFIED | Supervisor review for institutional adoption |
| D04 | Explicitly reconcile planned vs observed workflow in documentation | §§3, 11, 18, 19 | Compare main draft to implemented workflow | VERIFIED | Approve the chosen experimental design before recruiting |

### B. Pilot-ready

| ID | Requirement | Evidence | Verification method | Status | Remaining action |
|---|---|---|---|---|---|
| P01 | Approve one protocol and attach reproducible release, scoring rules and consent version | E3, E7, E8 | Supervisor sign-off and clean installation | BLOCKED | Fix layout and resolve four/eight-trial decision |
| P02 | Confirm institutional requirements, pseudonymous recording and full withdrawal handling | E1, E5, E7 | Review approval records and rehearse removal across stores | BLOCKED | Resolve raw file naming, access, retention and deletion |
| P03 | Two consecutive supervised synthetic end-to-end sessions produce all expected response/TLX rows, valid exports and a usable completion state | E6 | Browser run sheet and ZIP/schema readback | TO VALIDATE | Execute rehearsal with approved stimuli and a recoverable failure |
| P04 | Approved calibration, signal quality and alignment thresholds pass live tracker dry runs | E5, E8 | Practice target validation, known marker comparisons and per-file manifest | TO VALIDATE | Agree thresholds, measure error and verify gap policy |
| P05 | Independent reviewers agree on all item keys, instructions and anchored TLX format | E4, E6 | Document review of all 24 items plus rating walk-through | TO VALIDATE | Resolve ambiguities and freeze form |
| P06 | Supervision, pause/withdrawal, backup/restore and interruption checklist tested | §§11–13 | Simulate loss/reload/withdrawal and recover complete files from backup | TO VALIDATE | Prepare an operator run sheet and rehearse |

### C. Experiment validated

| ID | Requirement | Evidence | Verification method | Status | Remaining action |
|---|---|---|---|---|---|
| V01 | Approved pilot establishes tolerable burden and adequate outcome completeness against thresholds set in advance | §12 | Analyzed supervised pilot logs and exclusions | TO VALIDATE | Set targets and execute approved pilot |
| V02 | HIGH–LOW contrast meets prespecified manipulation criterion within families and variant differences stay within justified bounds | §§14–15 | Analyze task-level TLX, performance, and variants with uncertainty | TO VALIDATE | Prespecify criteria and acquire suitable data |
| V03 | Gaze outcomes meet usable-window and timing standards without unexplained differential loss | §§9, 12 | Grouped quality summary, clock-alignment evidence and sensitivity analysis | TO VALIDATE | Collect eligible data and run written analysis |
| V04 | Formal inference uses justified sample size, frozen protocol, documented exclusions and reproducible analysis | E8 | Independent rerun from approved data and code | BLOCKED | Complete pilot and finalize analysis plan |
| V05 | Adaptive efficacy is evaluated in a distinct experiment | E8 | Static/adaptive comparison with performance and control metrics | PROPOSED | Complete Phase A and design Phase B |

## 17. Requirements Traceability Matrix

| Requirement | Implementation / evidence | Verification | Acceptance link |
|---|---|---|---|
| Consent and session creation | E1 `Registration`, `create`, `session_for`; E2 | API gate tested, formal consent unknown | D01, P02 |
| Reproducible assignments | E1 `assignment`, `AssignmentSlot`; E9 | Full-block test and recorded replay | D01, P01 |
| Code and reading delivery | E1 `public_stimulus`, E2, E4 | Fixture and simulated API tests | D01, P03, P05 |
| Score and TLX capture | E1 `submit`, `Ratings`, `tlx`; E2 | Arithmetic, choice shape, recorded discrepancies | P03, P05, V02 |
| Persistence and recording | E1 `record`, E5, E9 | Integrity and sample count match; timing unverified | D02, P04, V03 |
| Research access and export | E1 `researcher`, `delete`, `export`; E2 | Synthetic ZIP/delete tested | P02, P03, P06 |
| Protocol and readiness | E3, E7–E9, §§11–16 | Documentation delivered; pilot gates open | D03–D04, P01–P06 |
| Workload and adaptive validity | E8, §§12–16 | Proposed empirical checks | V01–V05 |

## 18. Implemented vs Proposed Functionality

| Area | IMPLEMENTED | PROPOSED / TO VALIDATE |
|---|---|---|
| Trial flow | Four embedded browser tasks and post-task ratings | Approved choice of four or eight trials, training, baseline and timed rest or cutoff |
| Measurement | Binary item accuracy, browser/server timing, six discrete TLX items | Independent item validation, matched variants and exact onset timing |
| Recording | Optional task-level SDK worker and CSVs | Recorded calibration and reproducible external-clock alignment |
| Research administration | Key access, list, export and relational deletion | Versioned consent, full governance and recording lifecycle |
| Analysis and intervention | Data collection inputs for Phase A | Workload estimation, robust quality gating and controlled Phase B efficacy study |

## 19. Known Limitations

The Git checkout lacks the full runnable layout. Five-person testing was reported by the operator. Formal study designation, consent documentation and protocol version remain unverified. The recordings that were found have direct identifiers in their filenames. Four logged task recordings remain unavailable. Browser timing resets on reload, and raw capture boundaries precede or extend beyond rendered task presentation. Session resume does not reconstruct the worker or unsaved answers. Gaze deletion is separate from application session deletion. Current stimulus metadata is mutable, the 40-minute estimate is unvalidated, and timed enforcement, per-item timing and a researcher configuration editor are absent from inspected code. [E1–E9]

## 20. Future Integration with Main CLOE

Transfer this report to the main research documentation. For data integration, establish a governed handoff using pseudonymous session, task, position and segment keys and controlled custody of identifiers. Record experimental protocol and asset versions, sample schema, measured clock mappings, display configuration, validity definitions and exclusions. Write an adapter from the runner's exported task boundaries and gaze schema to the main pipeline, and check independently against known markers before extracting features. Preserve task family and stage at analysis time. Keep workload estimation on static UI separately from decisions to change the interface. [E1, E5, E8, L4]

## 21. T01-A5 Final Review Verdict

**PASSED WITH DOCUMENTED LIMITATIONS.** The documentation audit is complete at the evidence available. Implementation was verified in the runnable workspace through source inspection, API simulation, frontend tests and build checks. The Git snapshot cannot reproduce the full workflow on its own. Existing evidence comprises six completed database sessions and 20 associated gaze files spanning five sessions, with unresolved version and completeness differences.

The documented four-activity workflow is technically feasible for a supervised dry run in the runnable layout. Five-person testing has already taken place according to the study operator. Readiness for a future formal study remains unverified pending an approved protocol, consent and data governance evidence, reproducible deployment, full browser/device rehearsal and calibrated timing and quality procedures. [E10] Methodological risks and confounds are documented with proposed controls and objective gates, and empirical mitigation remains open. Formal validation requires pilot outcomes, frozen procedures, a prespecified analysis and suitable participant data. The verdict applies to T01-A5 documentation only. [E1–E9]

## 22. Recommendations and Next Steps

1. Reconcile the four-trial runner with the eight-trial main protocol and approve one version, including language, practice, timing, TLX wording and breaks.
2. Resolve custody of identity-bearing recordings, document consent and retention, verify deletion and backups, and classify historical data only after reviewing provenance. Reconcile the four unavailable gaze files before considering historical analysis.
3. Package the full release layout with assets and private key provisioning. Freeze sources, scoring, dependency versions and manifest. Review all items independently.
4. Execute the synthetic full-browser rehearsal and live eye-tracker dry run. Verify calibration, rendered markers, clock alignment, recovery and manifest readback.
5. Obtain approval for a supervised participant pilot. Use its feasibility data to refine stimuli, workload manipulation and formal analysis, then separately plan the Phase B adaptive-interface evaluation.

## 23. References and Evidence Index

Paths use the named source roots and remain meaningful after transfer.

| ID | Evidence |
|---|---|
| E1 | `Study-Runner/backend/app/main.py` (routes, inputs, transitions, persistence and export), `Study-Runner/backend/app/models.py`, `Study-Runner/backend/app/database.py`, `Study-Runner/backend/app/assignment.py`, `Study-Runner/backend/app/stimuli.py` |
| E2 | `Study-Runner/frontend/src/main.tsx` (`App`, `labels`, `api`, `refresh`, `action`, `openQuestions`), `Study-Runner/frontend/src/RatingScale.tsx`, `Study-Runner/frontend/src/style.css`, `Study-Runner/frontend/vite.config.ts`, `Study-Runner/frontend/package.json`, `Study-Runner/frontend/tsconfig.json` |
| E3 | `Study-Runner/README.md`, `Study-Runner/backend/README.md`, `Study-Runner/backend/requirements.txt`, `Study-Runner/docs/ARCHITECTURE.md`, `Study-Runner/docs/DATA_DICTIONARY.md`, `Study-Runner/docs/EXPERIMENT_PROTOCOL.md`, `Study-Runner/docs/VALIDATION.md`, `Study-Runner/docs/FUTURE_TOBII_INTEGRATION.md` |
| E4 | `Study-Runner/stimuli/stimuli.json`, `Study-Runner/stimuli/cpp/`, `Study-Runner/stimuli/reading/`, `Study-Runner/backend/answer_keys.json` (restricted contents), `Study-Runner/scripts/generate_fixtures.py` (fixture provenance, not executed) |
| E5 | `Study-Runner/backend/app/tobii.py` (`Collector.start`, `Collector.stop`, `safe_name`), `Study-Runner/backend/app/tobii_worker.py` (`main`, subscription and CSV callback) |
| E6 | `Study-Runner/backend/tests/test_assignment.py`, `Study-Runner/backend/tests/test_flow.py`, `Study-Runner/backend/tests/test_stimuli.py`, `Study-Runner/backend/tests/test_tobii.py`, `Study-Runner/frontend/src/app.test.ts`, `Study-Runner/frontend/src/RatingScale.test.tsx` |
| E7 | `CLOE-Study-Runner/app/`, `CLOE-Study-Runner/tests/`, `CLOE-Study-Runner/recordings/`, commits `801f8bc`, `cf24c98`, `35b25e1` |
| E8 | `CLOE/docs/research/T01-A2-experimental-protocol.md`, `CLOE/docs/research/T01-A2-session-run-sheet.md`, `CLOE/docs/research/T01-A2-task-matrix.csv`, `CLOE/experiments/M0-01-hardware-feasibility.md` |
| E9 | `Study-Runner/cloe.sqlite3`, `Study-Runner/recordings/`, `CLOE-Study-Runner/recordings/`, aggregate checks in §§9–10 and §24 |

| E10 | Study operator clarification in the T01-A5 review conversation confirming testing with five people. No identities or individual data are reproduced. |

- **L1** NASA Human Systems Integration Division. Official assessment overview and original instrument. [NASA Task Load Index](https://www.nasa.gov/human-systems-integration-division/nasa-task-load-index-tlx/)
- **L2** Hart, S. G. (2006). Review of weighted and unweighted scoring use. [NASA-TLX, 20 Years Later](https://www.nasa.gov/wp-content/uploads/2026/01/hfes-2006-paper.pdf)
- **L3** Tobii. Nominal 60 Hz and fixation-oriented device scope. [Tobii Pro Nano setup](https://connect.tobii.com/s/get-started/nano-get-started?language=en_US)
- **L4** Tobii. Device and SDK system clock semantics. [Timestamps and timing](https://www.developer.tobiipro.com/commonconcepts/timestamp-and-timing.html)

## 24. Appendix — Verification Commands and Results

PowerShell commands below use the working roots listed. `git -c safe.directory=<absolute checkout path>` supplied a command-scoped exception for Git's ownership check. No global setting was changed. Aggregate scripts were passed through stdin to the existing Python environment and opened SQLite with URI `mode=ro`. No application startup used the retained database.

| Command or invocation | Working directory | Exit | Result and supporting evidence |
|---|---|---:|---|
| `Get-ChildItem -Force`; `rg --files` with dependency/cache exclusions | `CLOE`, both runner directories | 0 on successful inventory calls | Identified companion roots and candidate source/data paths |
| `git status --short`, `git log -5 --oneline` before setting scoped safe directory | `CLOE` | 128 for Git calls | Git refused inherited ownership. Subsequent scoped queries succeeded. |
| `git -c safe.directory=<checkout> log -20 --format='%h %ad %s' --date=short`; `rev-parse HEAD`; `ls-tree HEAD`; `status --porcelain`; `diff --stat` with the same scoped option | `CLOE-Study-Runner` | 0 | Three milestones, inspected HEAD, tracked tree and clean pre-handoff status |
| `Get-Content` on E1–E8 source and protocol files, `rg -n` for routes, tests and frontend behavior | Relevant source roots | 0 on successful reads | Module/function traceability in §§7–8 and §23 |
| `& ../.venv/Scripts/python.exe -B -m pytest -p no:cacheprovider -q` | `Study-Runner/backend` | 0 | 9 passed, 1 warning |
| `$env:CLOE_DATABASE_URL='sqlite:///:memory:'; & ../Study-Runner/.venv/Scripts/python.exe -B -m pytest -p no:cacheprovider -q` | `CLOE-Study-Runner` | 1 | 5 passed, 4 failed from missing resolved stimulus/key files, 1 warning |
| `npm.cmd test` | `Study-Runner/frontend` | 1 initially, 0 on approved retry | Sandbox denied esbuild config resolution. Retry passed 2 files and 2 tests. |
| `& .\node_modules\.bin\tsc.cmd --noEmit --incremental false` | `Study-Runner/frontend` | 0 | Type checking passed |
| `& .\node_modules\.bin\vite.cmd build --outDir $auditBuild` with a unique temp output directory | `Study-Runner/frontend` | 0 | Built 31 modules and produced HTML/CSS/JS |
| `& .venv/Scripts/python.exe -B -m pip check` | `Study-Runner` | 0 | No broken requirements |
| `@'<aggregate script>'@ \| & .venv/Scripts/python.exe -B -` (multiline here-string) | `Study-Runner` | 0 | Read-only inventory, SQL integrity, stimuli/DOCX structure, JSON arithmetic and gaze schemas |
| Same invocation, replay and timing script | `Study-Runner` | 0 | Schedule/score replay, off-grid checks, UTC parsing, acquisition linkage, and descriptive timing |
| Real device, browser end-to-end and formal experimental tests | — | — | **NOT EXECUTED** |

**Privacy-safe repeat checks.** Run `PRAGMA integrity_check`, `PRAGMA user_version` and `PRAGMA foreign_key_check` through a read-only connection. Group sessions by status and tasks by stimulus ID and status. Count non-null answer, score, TLX, reading and elapsed fields. Check task positions for duplicates, compare stored schedules to `assignment(index)`, and compare each stored rating mean to the sum of its six fields divided by six. For each recording, parse only position and stimulus prefix and use the session-directory name internally to join to the task. Compare the number of CSV data rows to the stop payload count. Read flags and timestamp increments without emitting any filenames or records. A recording corpus fingerprint is SHA-256 of concatenated sorted binary file digests. Both copies produced the same fingerprint. No experimental data rows, personal filenames, identity values, secrets or answer keys are reproduced here.
