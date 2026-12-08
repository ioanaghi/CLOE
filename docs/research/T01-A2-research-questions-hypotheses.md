# T01-A2 — Research Questions and Hypotheses

## 1. Document Control

CLOE — Cognitive Load Occlusion Engine | Bachelor's thesis | Review 2026-12-08 | Version 1.0 | **PASSED WITH DOCUMENTED LIMITATIONS** for question and hypothesis specification. Main source `CLOE` at `75b5c636076b6190a24b87e2541fffba9fa79216`; companion checkout `CLOE-Study-Runner` at `35b25e1564f3ff590843f2fafdacfbdbb2c821e2`. Full runnable `Study-Runner` is an unversioned working directory. Paths below use these root names. Literature support (SUPPORTED), recorded evidence (OBSERVED), direct verification (VERIFIED), source behavior (IMPLEMENTED), plans (PROPOSED), pending evidence (TO VALIDATE), unavailable evidence (NOT INSPECTED) and blockers (BLOCKED) refer to different evidence levels.

The historical main file `T01-A2-experimental-protocol.md` is retained as a protocol draft and historical source for Phase A/B. The present task identifier means Research Questions and Hypotheses. The hypotheses below refine the draft for the observed four-trial runner. They were formulated after historical data collection and carry no claim of preregistration. [E1, E5]

## 2. Research Problem

Determine whether quality-controlled eye-tracking features offer information about workload-related changes within participants during short desktop activities. Then determine, in a distinct later controlled experiment, whether reversible adaptive simplification can reduce perceived workload while preserving performance and user control. An association in a static interface establishes a candidate sensing relationship. It does not show what happens when the adaptive interface changes the stimulus. [E1, E6]

## 3. Research Objectives

1. Estimate the within-family HIGH–LOW contrast in task-level workload and characterize speed/accuracy.
2. Estimate within-participant differences and workload associations for a small set of prespecified ocular features.
3. Quantify whether contrasts and usable data coverage differ between programming and document comprehension.
4. Evaluate sensitivity of estimates to calibration, quality gating, exclusion rules and individual variability.
5. Define design prerequisites and outcome constraints for a later static-versus-adaptive comparison.

The causal unit for a demand manipulation is the assigned stimulus within a participant. Correlational ocular analyses describe conditional association. Separate task family, task position, variant and individual proficiency where supported by design and sample size. [E1–E4]

## 4. Research Questions

| ID | Question | Scope |
|---|---|---|
| RQ1 | Within each family, does intended HIGH demand produce higher perceived workload, and how do accuracy and duration change? | Static Study Runner with a frozen instrument and stimuli |
| RQ2 | Does a prespecified ocular feature differ by demand, and does it covary with independently measured TLX within people? | Phase A, gaze alignment and validated windows required |
| RQ3 | Does the HIGH–LOW contrast in the primary ocular feature depend on task family? | Phase A, matched windows and family-specific interpretation |
| RQ4 | How do plausible acquisition degradations and quality exclusions change feature stability and analyzable coverage? | Main pipeline stress tests plus synchronized Phase A data |
| RQ5 | Can reversible adaptive CLOE reduce workload while preserving task performance and user control against a static comparison? | Future Phase B with a usable intervention |

## 5. Hypotheses

All are PROPOSED. Test H1 first as a manipulation check. Avoid claims of directional physiology across settings. State the primary feature and primary contrasts before collecting an inferential sample.

| Hypothesis | Null and alternative | Measures and proposed method | Key confounding threats |
|---|---|---|---|
| H1, RQ1 | H0 mean paired HIGH−LOW Raw TLX equals zero within a family. H1 positive. | Paired task-level means; prespecify each family contrast and uncertainty. Describe signed accuracy and duration differences as secondary outcomes with two-sided estimates. | Ability, English proficiency, order, version drift and response strategy |
| H2a, RQ2 | H0 median or model-based mean difference in the chosen ocular feature equals zero across demand levels within family. H1 nonzero. Specify a single estimand before analysis. | Candidate valid-pupil median change from matched baseline. Summarize eligible analysis windows at the trial level. Paired contrasts with uncertainty. | Light response, baseline mismatch, device quality and display |
| H2b, RQ2 | H0 within-participant association between the selected ocular feature and TLX equals zero after accounting for family. H1 nonzero. | Participant-centered task summaries or a cautiously specified repeated-measures model. Exploratory accuracy and duration associations reported separately. | Repeated measurements, experience, differential exclusions and chance |
| H3, RQ3 | H0 the ocular HIGH−LOW contrast is equal across code and reading. H1 difference is nonzero. | Within-person difference of differences from comparable windows. Stratify by family if stage matching fails. | Screen layout, source visibility and recall, exposure times and AOIs |
| H4, RQ4 | H0 predefined signal degradation does not increase feature error or reduce eligible coverage versus the reference stream. H1 at least one prespecified outcome deteriorates. | Pair clean and degraded copies of eligible engineering streams. Define task-level coverage and error in native units; inspect decision stability across policies. | Baseline stream quality, dropout geometry, dependency and mode of degradation |
| H5, RQ5 | Superiority H0 adaptive workload difference is zero or worse. Composite success requires lower TLX, performance inside agreed accuracy/time non-inferiority margins, and acceptable control outcomes. | Randomized/counterbalanced static versus adaptive study, prespecified margins, trust/override metrics and intervals. | Learning, novelty, unequal interruption, carryover and adaptation changing the signal |

Use an appropriate decision rule for the H5 composite, including prespecified multiplicity handling for co-endpoints. Accuracy margins are on an interpretable scale such as percentage points; time margins use seconds or a prespecified time ratio. Reversibility and interruption thresholds need user and supervisor review. [E1, E6]

## 6. Operational Definitions

| Term | Definition |
|---|---|
| Intended task demand | L/H stimulus label fixed at design time; stimulus manipulation still requires pilot verification |
| Perceived workload | Trial-level adapted Raw NASA-TLX, arithmetic mean of six 0–100 component values |
| Task performance | Binary item accuracy by versioned key, task sum 0–3 when all items are valid, and browser-measured elapsed time with known timing caveats |
| Ocular feature value | Prespecified statistic derived from quality-eligible gaze or pupil samples for a defined segment |
| Data quality | Clock coverage, calibration/validation, valid gaze or pupil fractions, missingness and maximum gaps |
| Experimental condition | Family × intended demand, indexed C-L, C-H, R-L, R-H; A/B indicates the assigned stimulus within each cell |
| Baseline normalization | PROPOSED participant-level subtraction of median valid pupil diameter in a matched pre-task reference interval, in mm if channel provenance confirms units |
| Valid measurement window | PROPOSED time interval wholly within a verified segment boundary satisfying predeclared timestamps, eligibility and uncertainty requirements |
| Adaptive UI intervention | PROPOSED reversible static-versus-adaptive change to UI presentation with logged triggers, duration, restoration and user override |

## 7. Independent and Dependent Variables

Family and demand are within-subject factors. A/B is assigned per cell as a nested stimulus attribute; each participant normally sees one version. Task order and practice may covary with demand in the retained subset. Position can be used as a covariate for a sufficiently sized design and described in a small dataset. Quality category is an engineering analysis factor and selection process. Independent references are TLX and performance, while workload itself remains latent. Interface mode is reserved for Phase B. Avoid treating data-derived threshold settings as experimentally manipulated difficulty. [E1–E4]

## 8. Measurement Requirements

Behavioral endpoints need stable task versions, scoring keys, visible-onset and end definitions, data completeness and six valid ratings from the chosen format. Eye endpoints require validated calibration, consistent display, explicit synchronization uncertainty, a matched pupil reference or clearly described nonnormalized exploratory analyses, and one quality-aware summary per trial. Preserve participant grouping and segment boundaries. Acquire enough participants for interval precision before estimating interactions or predictors. Adaptive testing additionally needs an intervention build, fixed trigger/fallback rules, matched task conditions, recorded adaptations and agreed success margins. [E1–E4, E6]

## 9. Feasibility and Testability

- **TESTABLE WITH CURRENT STUDY RUNNER DATA** at descriptive and software-verification level. Scores, browser timing and TLX are present and can support completeness checks and restricted exploratory contrasts after provenance review.
- **REQUIRE PILOT VALIDATION** for interpreting H1 as a successful manipulation. Variant plausibility, language/experience restrictions and the adapted rating format must be reviewed.
- **REQUIRE SYNCHRONIZED EYE-TRACKING DATA** for H2 and H3. Task-level file joins already exist. Verified rendered-onset alignment and baselines remain open.
- H4 engineering behavior is testable using main CLOE fixtures. H4 as a human-recording analysis also requires session-level quality metadata and approved provenance.
- H5 **REQUIRES ADAPTIVE UI IMPLEMENTATION** for the frozen study configuration and is **NOT CURRENTLY TESTABLE** with the static runner.

## 10. Existing Data Applicability

The study operator reports testing five people. Five gaze-linked sessions contain 20 task recordings. The database contains six complete sessions, zero retained incomplete rows, 24 task results, 24 TLX records and 769 events. The additional session's provenance remains unverified. Four task answers fall outside current choices and four TLX tasks contain off-grid values. These counts may overlap. All recorded means recompute. File linkage is adequate for restricted feasibility review. The unidentified recording protocol versions and small sample preclude a confirmatory hypothesis verdict. Short segments or technical failure should be represented explicitly rather than silently removed. [E4–E5]

## 11. Hypothesis Traceability Matrix

| ID | RQ | Variables | Evidence required | Available data | Validation method | Status |
|---|---|---|---|---|---|---|
| H1 | RQ1 | Demand, family, TLX, accuracy/time | Frozen protocol and eligible paired tasks | Measures available; version anomalies | Paired family contrasts and manipulation check | Exploratory only / TO VALIDATE |
| H2a | RQ2 | Demand, baseline-adjusted pupil | Synchronization, baseline, validity | 20 linked gaze files; reference unverified | Aligned trial aggregation and paired contrasts | TO VALIDATE |
| H2b | RQ2 | Ocular feature, TLX, performance | Eligible ocular and independent assessments | Both sources available, commensurability unverified | Within-person association with grouped uncertainty | TO VALIDATE |
| H3 | RQ3 | Demand × family on ocular feature | Comparable stages, adequate participant sample | Family identified, stage alignment unverified | Difference of differences | TO VALIDATE |
| H4 | RQ4 | Quality perturbation, eligibility/error | Reference stream and predefined corruptions | Main fixtures and quality policy | Paired degradation checks and sensitivity | Engineering tests VERIFIED; human-data application TO VALIDATE |
| H5 | RQ5 | UI mode, workload, performance, control | Controlled intervention and matched static arm | Static runner baseline only | Separate randomized study | PROPOSED |

## 12. Threats to Validity

A prominent internal threat is the alignment of stimulus code, layout, timing and reasoning with condition. Reading hides material when questions open, introducing recall demands. Code proficiency and reading literacy may shift difficulty and response time. Small realized sequence and variant imbalances can obscure demand effects. Visual luminance and head position affect pupil values. Preserve the person as the sampling unit and do not inflate sample size by counting task windows independently. Use quality-range sensitivity checks and report family-specific exclusions. For a future predictive model, split by participant and preserve held-out batches when feasible. For Phase B, log failures and user override directly. [E1–E4, E6]

## 13. Acceptance Criteria

| Gate | Objective check | Status |
|---|---|---|
| A2-D1 | Each research question maps to an estimand, measure, data prerequisite and test method | VERIFIED in §§4–11 |
| A2-D2 | Historical protocol title and four/eight-trial difference documented | VERIFIED in §1 and E1–E5 |
| A2-P1 | Freeze primary outcomes, sample/precision aim, variant and order rules before inferential collection | TO VALIDATE |
| A2-P2 | Approve definitions, alignment and intervention separation with supervisor | TO VALIDATE |
| A2-E1 | Analyze eligible observations against prespecified hypotheses with uncertainty, deviations and missingness | TO VALIDATE |

**Verification.** Runnable isolated tests ran with acquisition disabled, 9 passed. The privacy-safe read-only audit replayed assignments and TLX values with zero mean errors. Selected main pipeline tests passed 43/43. Exact terminal commands and exit codes are recorded in the handoff index. Confirmatory analyses were NOT EXECUTED.

## 14. Final T01-A2 Verdict

**PASSED WITH DOCUMENTED LIMITATIONS.** Research questions, hypotheses, testability and operational outcomes are specified. The design and thresholds require supervisor approval and prespecification before confirmatory collection. Existing participant testing is recorded, and its outcomes do not serve as confirmed hypotheses.

## 15. References

- E1. `CLOE: docs/research/T01-A2-experimental-protocol.md`, `docs/research/T01-A2-session-run-sheet.md` and `docs/research/T01-A2-task-matrix.csv`.
- E2. `Study-Runner: backend/app/assignment.py`, `backend/app/main.py` (`create`, `submit`, `tlx`), `frontend/src/main.tsx` and `frontend/src/RatingScale.tsx`.
- E3. `CLOE: backend/processing/quality_gate.py`, `backend/processing/window_oculomotor.py`, `experiments/M0-04-oculomotor-features.md`.
- E4. `Study-Runner: cloe.sqlite3`, `recordings/` and `stimuli/stimuli.json`, reviewed at aggregate level.
- E5. `CLOE-Study-Runner: handoff/T01-A5-study-runner-evidence-for-CLOE.md`, v1.1 and five-person operator clarification.
- E6. [NASA TLX](https://www.nasa.gov/human-systems-integration-division/nasa-task-load-index-tlx/) · [Dunn et al. reporting guideline](https://doi.org/10.3758/s13428-023-02187-1) · [Chen et al. task-dependent measures](https://doi.org/10.1111/bjep.12577) · [Weber et al. adaptive IDE](https://doi.org/10.1145/3603555.3603571).