# T01-A3 — Experimental Conditions

## 1. Document Control

CLOE — Cognitive Load Occlusion Engine | Bachelor's thesis | Review 2026-12-08 | Version 1.0 | **PASSED WITH DOCUMENTED LIMITATIONS** for implementation documentation. Main commit `75b5c636076b6190a24b87e2541fffba9fa79216`, runner checkout commit `35b25e1564f3ff590843f2fafdacfbdbb2c821e2`. The complete local implementation is `Study-Runner`, with no independent Git revision. IMPLEMENTED describes code, VERIFIED direct inspection/checks, OBSERVED available results, SUPPORTED cited guidance, PROPOSED a design option, TO VALIDATE pending evidence, NOT INSPECTED unavailable evidence and BLOCKED a missing dependency.

## 2. Experimental Design

The runnable design is a static-interface within-subject 2 × 2 factorial structure with family (C++ or document comprehension) and intended demand (LOW or HIGH). Each participant receives one task from each of C-L, C-H, R-L and R-H. Each cell has two possible A/B stimuli. Variant is assigned within a cell, so an individual completes four tasks. The design supports within-family comparisons and an exploratory family interaction. It does not expose every participant to both versions. Demand labels denote intended reasoning differences. [E1–E4]

The historical main CLOE draft uses eight trials covering both variants, VS Code and controlled browser pages, and proposes practice, baselines, time caps and breaks. The implemented runner uses a shared browser application, four trials and embedded code/DOCX displays. The README calls the C++ files replacement fixtures; original T01-A2.1 materials were unavailable during development according to that document. Preserve the main draft as history and agree the definitive protocol separately. [E4–E6]

## 3. Study Runner Implementation Overview

React/Vite provides participant and researcher workflows. FastAPI uses a session-token header for participant actions, one researcher-key header for administration, SQLAlchemy/SQLite for state and outcomes, JSON stimulus definitions, C++ text and python-docx-rendered materials. Optional Tobii recording starts a separate worker per task. The verified Git chronology is initial commit `801f8bc`, bulk application `cf24c98` on 2026-11-24, and recording addition `35b25e1` on 2026-11-25. This history cannot establish the exact implementation deployed for each retained run. The flattened Git checkout lacks the full runnable frontend/stimuli layout. [E1–E6]

## 4. Participant Workflow

```mermaid
flowchart TD
    W[Welcome and name plus consent] --> S[Create session and assign four ordered tasks]
    S --> B[Begin activity]
    B --> A[Start optional acquisition and return stimulus]
    A --> C[C++ with visible questions]
    A --> R[Read document]
    R --> Q[Open questions and hide document]
    C --> Y[Submit three answers]
    Q --> Y
    Y --> T[Stop acquisition, score answers and display TLX]
    T --> H[Submit all six ratings]
    H -->|Tasks remain| B
    H -->|Task four complete| D[Session complete]
```

| Stage and trigger | Participant or researcher action | System action and persisted evidence | Timing and source |
|---|---|---|---|
| Welcome | Read study introduction, enter name and select consent | UI gate; no registration until submission | Approximate duration text only; E2 `App` |
| Register | Submit registration | Validate, generate UUIDs/token, store identity and four pending tasks | UTC creation and retained assignment metadata; E1 `create` |
| Ready | Read short instructions and begin when ready | Active task selected by position; optional collector starts before response | UTC task/event timestamps; E1 `active`, `start`, E2 `action` |
| Code | Inspect code and visible questions | Serve syntax-highlighted read-only code | Single browser elapsed timer; E1 `state`, E2 `highlight` |
| Reading | Scroll and select Continue to questions | Render text, optionally log scrolls, hide document, persist reading stage | `questions_open` with browser elapsed; E1 `event`, E2 `openQuestions` |
| Answer | Select one option per question and submit | Validate choices, stop collector, persist answers/scores/end time and enter TLX state | Browser elapsed and server timestamps; E1 `submit` |
| Reflect | Select one of six positions on all six items | Store dimension values and mean, finish task | UTC event; no dedicated TLX duration; E1 `tlx`, E2 `RatingScale` |
| Transition | Continue to next ready screen | Next incomplete task becomes current | Self-paced; no scheduled break timer; E1 `active` |
| Finish | Acknowledge completion | Mark session complete after fourth TLX; clear local browser credentials on Finish | Server completion UTC; E1 `tlx`, E2 `App` |
| Review and export | Researcher opens dashboard or exports ZIP | List pseudonymous records or produce structured research files | Request time only; E1 `research_sessions`, `export` |

An API failure can leave the task awaiting action. Reload can resume persisted state via the browser token, but the web clock and unsaved responses are page-local. Collector interruption may leave an activity started with no live worker. [E1, E2, E5]

## 5. Programming Tasks

The participant inspects a line-numbered C++ listing which explicitly contains a logical error. Three four-option items ask for observed program output, identification of the incorrect logic and the correction. The UI provides no correctness feedback. C++ is presented as text and is never executed by the runner. The answer key is a backend JSON file with accepted strings per item; exact option membership gates submission, then case-folded string matching yields item correctness. The fixture tests ensure exactly one keyed option per item. Independent semantic review is still required. [E1–E4]

| ID | Demand | Code presented and reasoning | Completion and limitations |
|---|---|---|---|
| C-L-A | LOW | Nine-line counter loop over integer values; sequential reasoning and a boundary at zero | Identify what the loop actually counts and how the logical boundary departs from its stated purpose |
| C-L-B | LOW | Nine-line parity counter; use modulo and trace a single counter | Odd and even inputs are equally frequent. The output count alone cannot identify the predicate mismatch. |
| C-H-A | HIGH | Thirteen-line streak and score program; reset, bonus criterion and accumulated hits | Track several branches and interacting state variables. Time and error difficulty have not been independently established. |
| C-H-B | HIGH | Twelve-line balance and alert program; sequential adjustments and alert threshold | Track balance, alert count and update order. Equality at the threshold is part of the reasoning. |

LOW uses a single state variable and common predicates. HIGH uses coupled state updates and branching. Code length and visual density also vary. Existing trials do not establish A/B equivalence or isolate reasoning depth from these differences. [E3, E5]

## 6. Reading and Document Tasks

The four files are synthetic experimental materials, identified as such by the README and UI. `public_stimulus` extracts nonempty DOCX paragraphs and identifies headings by paragraph style. The frontend displays headings and text in a scrollable panel, then switches to three four-option questions. Pages, embedded layout, and formatting are not reproduced from Word. The transition records reading elapsed and the document disappears. This introduces recall demands. Scoring uses the same keyed option mechanism as code. [E1–E4]

| ID | Topic and structure | Words | Questions and intended demand |
|---|---|---:|---|
| R-L-A | Shared calendar, rules and review | 136 | Identify the resource, who removes cancelled reservations, and the review timing; direct retrieval |
| R-L-B | Shared equipment list, booking rules and review | 136 | Identify the resource, who removes cancelled bookings, and the review timing; direct retrieval |
| R-H-A | Notifications and review, competing update strategies | 146 | Identify a lower-interruption strategy, its cost under frequent updates, and paired comparison outcomes |
| R-H-B | Caching and freshness, opposing delay/staleness consequences | 152 | Identify a retrieval strategy, cost under rapid change, and paired outcomes for comparison |

Word counts are whitespace-delimited DOCX XML counts including headings, independently reported in A5. The longer HIGH materials differ in topic and familiarity as well as inference requirements. Control or measure those properties before interpreting a workload difference. [E3–E5]

## 7. Experimental Condition Matrix

| Cell | Family | Intended demand | Alternative variants | Per session | Same outcomes |
|---|---|---|---|---:|---|
| C-L | C++ | LOW | C-L-A / C-L-B | 1 | Three scored choices, elapsed time, Raw TLX |
| C-H | C++ | HIGH | C-H-A / C-H-B | 1 | Same as C-L |
| R-L | Reading | LOW | R-L-A / R-L-B | 1 | Same outcomes with reading and derived question-stage duration |
| R-H | Reading | HIGH | R-H-A / R-H-B | 1 | Same as R-L |

Both families can generate task-linked gaze when collection is enabled. Publication of answer keys and individual responses is excluded from this handoff. [E1–E5]

## 8. Randomization and Counterbalancing

`assignment(index)` shuffles all 24 permutations of the four conditions using seed 240117. For `cycle,row = divmod(index,48)` the order is `orders[row % 24]`. Four A/B choices come from `Random(240117 + cycle*24 + row%24)`. Rows 24–47 invert the choices of the corresponding earlier row. Each 48-slot block yields two applications of each order, 24 occurrences per variant within each cell and 12 placements per position for each cell. The database allocates via a retained `AssignmentSlot`; sessions store seed and zero-based index. Replaying all retained schedules matched storage. The design balances allocated full blocks. Attrition, deletion and stopping before a block ends affect realized positions. For a small future study, consider a prespecified balanced subset or document observed residual imbalance with the current schedule. [E1, E5, E7]

## 9. Timing and Session Duration

The UI estimate and config value are about 40 minutes. There is no enforced task cap, fixed break, idle timeout or pause-adjusted duration. Browser `performance.now()` measures elapsed after the start request and resets on page reinitialization. Render and network delays can enter the measure. Reading duration uses the browser-clock event at opening questions. Export derives `questions_ms` from elapsed minus reading time with a zero floor. This is the whole question stage, not per-item reaction time. There is no dedicated TLX duration, break duration or inactivity measure. UTC start, answer-completion and TLX event times can be inspected with server/network caveats. [E1–E2]

Across six retained database sessions, A5 reports administrative duration of 1.23–10.34 minutes (median 6.68), task elapsed duration 4.30–181.63 seconds (median 74.73) and reading elapsed 1.87–118.32 seconds (median 43.42). These are record-level summaries that include the additional database session. They do not estimate supervised participant burden including setup, calibration and breaks. [E5]

## 10. Breaks and Fatigue Management

Ready screens allow voluntary pauses between activities. No scheduled breaks, automatic interruption marks, standardized practice, fatigue screening or formal exit debrief were located in source. Implement an operator procedure for participant comfort, pause/withdrawal, neutral assistance, practice and recalibration. Record interruption reason and stage with consent-compatible fields. Shorten or reschedule the procedure if fatigue or calibration deteriorate. [E2, E6]

## 11. Controlled Variables

| Variable | Implemented control | Proposed validation or control |
|---|---|---|
| Presentation | Shared web shell and consistent styles within a family; code has dark 14px monospace and document uses a light paper panel with 17px serif paragraphs | Fix viewport, scaling, font and brightness; review family luminance and density before ocular comparisons |
| Stimulus version | Current JSON and files | Hash every stimulus, scoring key and report manifest; preserve actual rendered state |
| Order and practice | Seeded full-block assignment; no practice route | Practice both families, log prior exposure and allocation dropouts |
| Expertise and language | English prompts with no proficiency measure | Define target population and brief standardized covariates |
| Physical and environmental settings | Collector logs tracker metadata | Fixed seat, screen, lighting and device validation; record deviations |
| Human supervision | Researcher interface and generic instructions | Script neutral assistance and interruptions, and check comprehension |

[E1–E4, E6]

## 12. Existing Experimental Session Evidence

The operator confirms testing five people. Five gaze-linked sessions contain four recordings each. The database retains six complete sessions, zero incomplete sessions and 12 retained assignment slots. The additional session has four collector start/stop pairs and no matching files in the two inspected directories. Its origin remains unverified. A retained-zero incomplete count cannot characterize withdrawals or deleted sessions. The formal designation of the five-person exercise is still unverified. [E5, E7]

| Cell | DB A/B | Gaze A/B | DB counts by position 1/2/3/4 |
|---|---:|---:|---:|
| C-L | 5 / 1 | 4 / 1 | 4 / 1 / 1 / 0 |
| C-H | 3 / 3 | 3 / 2 | 0 / 1 / 2 / 3 |
| R-L | 2 / 4 | 2 / 3 | 0 / 3 / 1 / 2 |
| R-H | 4 / 2 | 3 / 2 | 2 / 1 / 2 / 1 |

All 24 retained tasks have answers, correctness and TLX. Four contain historical answers outside current choices and four TLX records have off-grid entries. Attribution to a specific earlier version remains unverified. Both inspected recording folders reproduce the same 20 contents and 94,423 rows. [E5, E7]

## 13. Pilot Validation Strategy

1. Confirm with the operator whether the existing five-person testing can be documented under the intended pilot designation and authorized data use. Preserve provenance and note version deviations.
2. Run an independent stimulus review of all items. Require agreement on correct options and trace all code outputs by hand or in a safe fixture check. Revise any ambiguous item before freezing.
3. Rehearse registration, recording, interrupted acquisition, resume, scores and export with synthetic data. A provisional engineering gate is two consecutive complete rehearsals with all expected files, tasks, answers and six ratings per task, plus one observable recovery path.
4. For authorized participant pilot analysis, record task clarity, assistance, burden, subjective ratings, scores and timing. Review observed floors/ceilings by item and family-specific HIGH–LOW contrast. A provisional flag is universal or near-universal success/failure on multiple items. Review signals with uncertainty in a small pilot rather than testing superiority.
5. Tabulate actual task position, variant and dropout by reason. Define planned scheduling and acceptable duration before formal collection. Confirm instrument format, permit rest and reassess screen/lighting, calibration and recording completeness on exit.

## 14. Risks and Confounders

Reasoning depth is confounded with display density, topic familiarity and memory burden. Differential code experience and English reading skill can affect approach, performance and scanning. Small retained counts mean position and family/demand can co-vary. Brightness, calibration, head posture and fatigue can affect gaze quality independently of workload. Observe and mitigate ahead of recruitment, then document deviations and report sensitivity rather than assuming these differences average out. [E2–E6]

## 15. Experimental Procedure Reproducibility

Archive an approved four/eight-trial decision, criteria, task manifest and allocation policy; source and dependencies; rendered screen setup; practice/calibration/withdrawal scripts; consent version; dataset manifest and common-clock verification; and scoring rules accessible only to authorized staff. Keep the approved analysis plan independent of retrospective version reconstruction. The current export includes current definitions at export time, so it cannot substitute for a frozen manifest. [E1, E5, E6]

## 16. Acceptance Criteria

| ID | Requirement and evidence | Status |
|---|---|---|
| A3-D1 | Eight unique stimulus IDs, four cells, two variants and reproducible four-task flow | VERIFIED by code, suite and dataset replay |
| A3-D2 | Instructions, timing, design deviations and evidence correctly documented | VERIFIED at source level |
| A3-P1 | Agree four/eight-trial configuration, independent item review, complete research release and standard setup | TO VALIDATE |
| A3-P2 | Authorized pilot shows acceptable task clarity, no unresolved material ambiguities and measurable burden | TO VALIDATE |
| A3-E1 | Prespecified within-family contrasts and equivalent variants under frozen procedures | TO VALIDATE |

**Verification.** Source inspection covered the four C++ fixtures, JSON definitions, stored task order and render/response paths. Runnable pytest returned nine passes and the read-only condition/variant replay matched every stored session. See the handoff index for commands, directories and outcomes. Full-browser and live tracker rehearsals were NOT EXECUTED in this audit.

## 17. Final T01-A3 Verdict

**PASSED WITH DOCUMENTED LIMITATIONS.** Current conditions and assignment are verified at the software and record level. The research-grade design requires protocol approval, independent key review, variant/condition validation and reproducible deployment. Five-person testing establishes existing participant experience and recording availability.

## 18. References and Implementation Evidence

- E1. `Study-Runner: backend/app/assignment.py`, `backend/app/models.py`, `backend/app/main.py` (`create`, `active`, `state`, `start`, `event`, `submit`, `tlx`, `export`), `backend/app/stimuli.py` (`public_stimulus`).
- E2. `Study-Runner: frontend/src/main.tsx`, `frontend/src/style.css`, `frontend/src/RatingScale.tsx`.
- E3. `Study-Runner: stimuli/stimuli.json`, `stimuli/cpp/`, `stimuli/reading/`, `backend/answer_keys.json` (restricted contents), `backend/tests/test_stimuli.py`, `backend/tests/test_assignment.py`.
- E4. `Study-Runner: README.md`, `docs/EXPERIMENT_PROTOCOL.md`, `docs/VALIDATION.md`.
- E5. `CLOE-Study-Runner: handoff/T01-A5-study-runner-evidence-for-CLOE.md` v1.1 and five-person operator clarification; checkout commits in §3.
- E6. `CLOE: docs/research/T01-A2-experimental-protocol.md`, `docs/research/T01-A2-session-run-sheet.md` and `docs/research/T01-A2-task-matrix.csv`.
- E7. `Study-Runner: cloe.sqlite3`, `Study-Runner: recordings/` and `CLOE-Study-Runner: recordings/` (read-only audit). [NASA instrument overview](https://www.nasa.gov/human-systems-integration-division/nasa-task-load-index-tlx/) · [Dunn et al. reporting guideline](https://doi.org/10.3758/s13428-023-02187-1).