# T01-A1 — Literature and Methodology Review

## 1. Document Control

CLOE — Cognitive Load Occlusion Engine | Bachelor's thesis | Review 2026-12-08 | Version 1.0 | **IN PROGRESS**. Main CLOE reviewed at `75b5c636076b6190a24b87e2541fffba9fa79216`; companion `CLOE-Study-Runner` at `35b25e1564f3ff590843f2fafdacfbdbb2c821e2`. The runnable `Study-Runner` directory has no independent Git revision. Evidence labels distinguish source support (SUPPORTED), recorded observations (OBSERVED), direct verification (VERIFIED), source behavior (IMPLEMENTED), plans (PROPOSED), pending tests (TO VALIDATE), unavailable evidence (NOT INSPECTED) and dependencies preventing closure (BLOCKED).

## 2. Research Objective

Determine which eye-tracking indicators are defensible candidates for studying workload in controlled desktop activities, which measurement references anchor interpretation, and which published designs transfer to CLOE. Establish a separate evidentiary basis for evaluating adaptation after the sensing work. The research question concerns useful evidence under specified conditions, with no universal eye-based workload threshold assumed.

## 3. Theoretical Background

Cognitive load concerns demands on limited cognitive resources, especially working memory in cognitive-load theory. Mental workload in HCI covers demands and effort relative to available resources, including the operator's perceived pace, performance and frustration. Intended task difficulty is an experimental design attribute. Fatigue is a developing state affected by time and rest. Visual effort includes searching, tracking or decoding visual material. Each may affect behavior and physiology through overlapping mechanisms. The same nominal difficulty can produce different perceived workload across experience levels. [Sweller, 1988](https://doi.org/10.1207/s15516709cog1202_4) · [NASA TLX](https://www.nasa.gov/human-systems-integration-division/nasa-task-load-index-tlx/)

Remote optical eye tracking provides non-invasive sampling of gaze and pupil signals. Fixation and saccade statistics are derived using segmentation assumptions. Pupil signals also respond to light and arousal, and blinking reflects factors such as task type, tracking loss and fatigue. Treat these signals as contextual indicators. Triangulate with task-level self-report, performance and planned manipulations. [S2–S3, S5–S6, S14–S15 in §17]

## 4. Literature Search Methodology

The main CLOE search log dates the prior A1.3–A1.4 pass to 2026-11-19. It used scholarly web discovery and publisher/PMC records, including ACM DL, IEEE Xplore and PubMed domain-filtered queries. Historical dynamic searches for `"eye tracking" "cognitive load"` in ACM and IEEE and a PubMed query combining eye tracking/pupillometry, workload and blink/pupil/fixation did not yield accessible native result sets. Query identifiers Q01–Q25 preserve search terms and outcomes. Database counts, full exports, deduplication and comprehensive screening remain unavailable. The 2026-12-08 review used exact-title/DOI and source-specific targeted searches for integrity and transferability. This was a targeted audit of an existing narrative shortlist. [R1]

The historical selection prioritized peer-reviewed ocular/workload experiments, independent assessments, desktop or adaptive UI studies, and methodological guidance. Abstract-only sources were bounded to accessible claims. The proposed native-database pass uses title/abstract or title/abstract/keywords searches as supported, adds adaptation and programming strings, records query-specific counts and exports, deduplicates by DOI/title/year and logs full-text exclusions. Its proposed historical date bounds and language restrictions are described in R1. That pass remains NOT EXECUTED.

## 5. Study Selection and Evidence

The historical shortlist contains **19 tracked candidates**, comprising 15 included sources, one excluded work (S4, retracted) and three deferred works. The three deferred sources concern adaptive menus (D01, incomplete methods access), specialist operations (D02, restricted evidence and weak desktop transfer) and physiology-adaptive visualization (D03, insufficient source detail). These are counts of manually tracked candidates. The original source log preserves their locators and rationales. Selection remains vulnerable to indexing, publication, terminology and reviewer bias. S16 now has primary full-text support for selected methods. S1 was gated on the fresh PMC access attempt. [R1, S16]

## 6. Comparative Evidence Matrix

The findings below are study-specific. “Prior extraction” identifies details inherited from the project evidence matrix where fresh full-text access or re-extraction was incomplete. A dash denotes an inapplicable field. Reference identifiers resolve in §17.

| Study | Year | Experimental task | Hardware | Eye-tracking metrics | Independent assessment | Finding and verification basis | Limitations and relevance |
|---|---:|---|---|---|---|---|---|
| S1 Andrzejewska et al. | 2020 | C++ logical and syntax error comprehension | Eye tracker, model not reverified | Mean fixation duration and saccade amplitude | Correctness, time and difficulty report | Prior extraction reports longer fixations and smaller saccades for logical-error work | Fixed progression and different task operations. Use as a coding precedent, not a directional rule. |
| S2 Wu, Zhang and Zheng | 2024 | Visual tracking and laparoscopic simulation, repeated trials | Tobii Pro Nano at 60 Hz | Original and adjusted pupil size | NASA-TLX and task performance | Primary Results §4.2 reports distinct correlation values, audited in §12 | Different task groups, repetition and visual demands. Supports acquisition feasibility and cautious association testing. |
| S3 Krejtz et al. | 2018 | Forward/backward counting under fixed gaze | EyeLink 1000 at 500 Hz | Microsaccade rate/magnitude and baseline-related pupil measures | Modified TLX and arithmetic errors | Original article links some pupil and microsaccade measures to demand under controlled fixation | Restricted gaze, high frequency and controlled lighting prevent direct Nano transfer. |
| S5 Dunn et al. | 2024 | Reporting guideline | Device dependent | Acquisition, calibration, quality and processing metadata | — | Publisher guideline and correction inspected | Reporting adequacy and workload-feature validity are separate. |
| S6 Biondi et al. | 2023 | Auditory n-back with a secondary task | 60 fps webcam, 60 Hz Gazepoint per prior extraction | Blink rate | Response times and demand rating | Webcam blink-rate agreement did not imply equivalent demand sensitivity. Publisher record and prior extraction. | Different camera, tracker and task. Validate detection before interpreting demand effects. |
| S7 Weber et al. | 2023 | Gaze-adaptive Visual Studio prototype | Gaze tracker plus IDE logging, exact tracker not reverified | Gaze to predict relevant panels | Qualitative user feedback and adaptation events | Author record and prior PDF extraction support the value of unobtrusiveness and override | Small prototype studies and task-context adaptation. No causal inference about CLOE workload. |
| S8 Yanez et al. | 2025 | Adaptive visualization review | Heterogeneous | Varied input and adaptation pipelines | Performance and qualitative methods in reviewed work | Prior extraction identifies possible disruption from dynamic change | Review scope differs from desktop comprehension. Separate sensing, triggering and UI effects. |
| S9 Findlater and Gajos | 2009 | Adaptive GUI evaluation framework | — | — | Performance, satisfaction and interaction impacts | Prior author-record verification supports reporting user, task and algorithm context | Framework rather than empirical CLOE analogue. |
| S10 Gajos et al. | 2008 | Predictability and accuracy manipulation in adaptive UI | — | — | Satisfaction, use and performance | Prior author abstract reports benefits from accuracy and predictability in tested settings | Full method and exact effects require recheck. Measure control and predictability in Phase B. |
| S11 Darejeh et al. | 2026 | Interface workload assessment review | Varied | Fixation, pupil and other measures | Performance and self-report across reviewed studies | Prior extraction records instrument-use frequencies | Frequency of instrument use conveys adoption only. Avoid interpreting review counts as CLOE search totals. |
| S12 Sun and Liao | 2025 | HoloLens maze tasks with adaptive rest | HoloLens 2 and skin conductance sensing | Gaze for interaction, electrodermal signal for trigger | NASA-TLX and completion time | Prior extraction describes change in physiological proxy and a completion-time cost | AR plus rest differs from desktop occlusion. Measure intervention cost alongside benefit. |
| S13 Medeiros et al. | 2021 | Ordered Java comprehension tasks | EEG and gaze for code regions | Gaze regions and EEG-derived measures | Modified TLX and answer quality | Prior extraction reports some EEG discrimination across tasks | Fixed order, different language and sensing modality. Use as multimodal precedent only. |
| S14 Chen et al. | 2023 | Arithmetic, name-list search, walking and conversation | Pupil Labs wearable with 60 Hz eye cameras | Pupil change and blink rate | Perceived effort and completion time | Publisher full text supports task-dependent associations and describes 19 analyzable eye datasets | Similar camera rate does not equate devices or processing. Analyze CLOE families separately. |
| S15 Jin et al. | 2023 online | Perceptual and cognitive demand manipulation | Full-text hardware not reverified | Blink frequency and duration, pupil and ERP | NASA-TLX and task performance per prior abstract extraction | Demand-source dependence reported in abstract | Confirm final issue year, sample, hardware and methods before detailed claims. |
| S16 Tang et al. | 2024 | Validate and repair generated Java code with provenance manipulation | Tobii Pro Fusion at 60 Hz and IDE logging | Token-based fixation duration/time and short transitions | Six NASA-TLX items, task behavior and interview | Original paper §III–V reports higher effort and longer fixation measures in the provenance-informed group | Mostly CS students, specific task and segmentation definitions. No direct demand prediction transfer. |

## 7. Eye-Tracking Indicators

| Indicator | Interpretive constraint | CLOE disposition |
|---|---|---|
| Pupil diameter and baseline-adjusted change | Luminance, distance, arousal, gaps, off-axis geometry and baseline choice can dominate variation. Use within-participant differences and a stable same-luminance reference. | Raw pupil and validity available in runner CSVs. A comparable neutral baseline and correction procedure are TO VALIDATE. |
| Fixation duration and rate | Observable values depend on threshold, display geometry, AOI, usable time and visual search strategy. Counts require exposure or valid-time normalization. | Main CLOE has engineering candidates. Qualify against known targets and sensitivity tests. |
| Ordinary saccade candidates | Temporal resolution and velocity threshold affect segment classification. Normalized displacement differs from visual angle. | Candidate summaries only after calibration and gap-aware processing. |
| Blink rate and duration | Missing gaze can reflect head motion, occlusion or device loss. Blink duration needs credible onset/offset evidence. | Raw dropout is a quality measure. Validate any blink algorithm against independently annotated events. |
| Multimodal measurement | Physiological features may share confounds and offer complementary evidence only under a defined reference. | Combine task-level TLX, accuracy/time and eligible eye summaries. No EEG or webcam channel verified in the runner. |

## 8. Experimental Methodology Comparison

Mental arithmetic under fixation offers control over scanning and luminance but limited ecological similarity. Visual search tests perceptual demand directly and can change fixation counts regardless of workload. Code tasks recruit program tracing and language knowledge, whereas document questions recruit retrieval, integration and recall. The runnable study uses synthetic document comprehension as a non-programming context. The source disappears before reading questions, while C++ and questions remain visible together, creating a memory and display difference. Compare HIGH–LOW within each family, then estimate family interactions. Collect both perceived workload and task performance because compensatory effort may preserve accuracy.

Desktop adaptation changes the stimulus itself and can introduce distraction, hidden information, anticipation and performance cost. Use Phase A static UI for measurement qualification and a separate Phase B comparison with workload, performance, interruption and undo metrics. [S1–S3, S7, S10, S12–S16]

## 9. Hardware Applicability

The nominal 60 Hz interval is 16.67 ms. Existing runner events report Nano 60 Hz and the audited streams have a 16,655 µs median device interval. Sampling rate establishes approximate temporal resolution; calibration accuracy, valid coverage and render-clock precision require their own checks. S3 used 500 Hz and discusses the limitations of low sampling frequency for short microsaccades. Exclude microsaccades and precise short-event peak velocities from the planned primary measurements. Gaze positions, validity and pupil channels are available. Aggregate pupillometry and fixation candidates are technically plausible under suitable calibration, illumination and segmentation. Device/system timestamps require explicit mapping to external task markers. [S3, S5; A5 §9; Tobii timing link in §17]

## 10. Limitations and Research Gaps

Small published samples and context-specific manipulations limit precision and transfer. Task order, light, age or physiology, fatigue, prior knowledge, display contrasts, question visibility and gaze quality can distort apparent associations. Repeated samples within a person are dependent. Treat pooled correlations as descriptive of the source design. No shortlisted evidence establishes a generalizable diagnostic cutoff or the benefit of CLOE's proposed occlusion. The search did not establish a comprehensive reading-specific evidence base. Add primary screen-reading or comprehension work with task-level outcomes and calibrated acquisition.

## 11. Implications for CLOE

Use one contrast per task family and document experience and language before claiming transfer. Analyzable pupil records require synchronous task windows and appropriately recorded baselines. Fixation and movement candidates may describe visual strategy. Establish quality gates before association testing and report whether exclusions differ across demand or family. Treat adaptive usefulness as a separate outcome with performance and control constraints.

The operator reports five tested people, consistent with five gaze-linked sessions and twenty recordings. Six complete rows exist in the database, including one additional session of unverified provenance. These observations support recording feasibility and prioritization of quality checks. They supply no evidence that the hypotheses or the workload manipulation succeeded. [A5 §§9, 21]

## 12. Scientific Integrity Audit

- **S2 VERIFIED discrepancy.** Abstract reports `r = .513, p < .001` as pupil–TLX. Results §4.2 and Figure 3 assign `.513` to original versus adjusted pupil, `.312, p < .001` to original pupil versus TLX, and `.103, p = .11` to adjusted pupil versus TLX. Cite Results with explicit variables and source discrepancy. Pooled correlation from mixed tasks does not identify a causal or participant-level effect. [MDPI original](https://www.mdpi.com/2076-3417/14/24/11975)
- **S4 VERIFIED retraction.** Article DOI `10.3758/s13428-021-01762-8` was retracted. The notice DOI is `10.3758/s13428-023-02285-0`, published online in November 2023 and indexed in a 2024 issue. Preserve the exclusion and cite the notice for status only. [Publisher notice](https://link.springer.com/article/10.3758/s13428-023-02285-0)
- **S5 VERIFIED correction.** The distinct guideline DOI is `10.3758/s13428-023-02187-1` (2024 issue). Author correction `10.3758/s13428-024-02438-9` adds funding information. It remains applicable as a reporting guideline. [Guideline](https://doi.org/10.3758/s13428-023-02187-1) · [Correction](https://doi.org/10.3758/s13428-024-02438-9)
- **S16 metadata update.** Tang, Chen, Ning, Bansal, Huang, McMillan and Li, IEEE VL/HCC 2024, DOI `10.1109/VL/HCC60511.2024.00015`. Sections III–IV document Fusion 60 Hz hardware and a six-dimensional NASA-TLX. Follow the published version rather than assuming the preprint has identical details. [Author-hosted proceedings PDF](https://www.nztang.com/assets/files/papers/tang_vlhcc24.pdf)
- **Open verification.** Re-open S1 publisher full text for hardware and numeric claims. Verify detailed S7 effects and hardware, S8 and S11 review counts against originals if cited, S9–S10 methods beyond author abstracts, S12–S13 quantitative outcomes, and S15 final bibliographic year and full methods. Confirm remaining DOI/version and correction histories before submission. This pass did not rerun every historical extraction.

## 13. Research Decisions and Traceability

| Finding | Source | Design implication | Actual implementation | Status and remaining validation |
|---|---|---|---|---|
| Different program comprehension operations affect eye metrics | S1, S13, S16 | Compare similarly presented tasks and track skill | Two C++ demand levels in runner | IMPLEMENTED; independently review keys and pilot manipulation |
| Candidate effects depend on task and stimulus | S2, S14–S15 | Within-family contrasts with matched presentation and baseline | Two families, with distinct question presentation | IMPLEMENTED assignment; TO VALIDATE matching and baseline |
| Workload reference should be independent of ocular estimate | L1, S2, S6 | Collect perceived workload and performance | Six adapted TLX items, three scored questions | VERIFIED arithmetic; TO VALIDATE instrument and versions |
| Report calibration, validity, and preprocessing | S5 | Adopt documented acquisition and exclusions | Raw validity and timestamps, engineering quality policies in main CLOE | IMPLEMENTED partially; session QA absent |
| Short events require sufficient sampling | S3, L2 | Exclude microsaccades | No qualified runner microsaccade feature | SUPPORTED scope constraint |
| Accuracy, control and interruption matter | S7, S9, S10, S12 | Separate Phase B intervention and test effects | Runner remains static | PROPOSED efficacy evaluation |

## 14. Acceptance Criteria

| Criterion | Status | Evidence / remaining action |
|---|---|---|
| Reconstruct search and screening honestly | VERIFIED for shortlist | Preserve original logs, candidates and date. |
| Include every retained study with evidence level | VERIFIED for reporting | §6 covers 15 included sources. Some details remain inherited. |
| Resolve flagged provenance and correlation issues | VERIFIED | §12 provides original and corrected or retracted source links. |
| Reproducible native database discovery with saved exports and decisions | TO VALIDATE | Execute and archive the planned scope or obtain supervisor agreement on a narrative scope. |
| Supervisor accepts evidence coverage and recording interpretation | TO VALIDATE | Review transfer limits and approve citations and search scope. |

## 15. Verification Results

PowerShell `Import-Csv docs/research/T01-A1-evidence-matrix.csv` and `Get-Content` for the search/screening files ran in `CLOE`, exit 0. Scoped Git log and HEAD queries ran in main CLOE and for the runner checkout, exit 0. Targeted external verification outcomes are in §12. S1 fresh PMC full text was inaccessible. Native database census and comprehensive citation chasing were NOT EXECUTED. The recording counts were reproduced by the read-only verification documented in the handoff index.

## 16. Final T01-A1 Verdict

**IN PROGRESS.** The bounded literature and methodology audit is documented and the principal scientific integrity concerns were reviewed directly. Historical closure requires a reproducible native database search or approval of a bounded narrative scope, plus supervisor review and the targeted source follow-ups in §12.

## 17. References

- R1. `CLOE: docs/research/T01-A1-search-log.md`, `T01-A1-screening-decisions.csv`, `T01-A1-evidence-matrix.csv` and `T01-A1-literature-review.md` in the same directory.
- A5. `CLOE-Study-Runner: handoff/T01-A5-study-runner-evidence-for-CLOE.md`, v1.1. Implementation paths include `Study-Runner: backend/app/assignment.py`, `backend/app/main.py`, `backend/app/tobii_worker.py` and `frontend/src/main.tsx`.
- S1. [Andrzejewska et al., program comprehension](https://doi.org/10.1007/978-3-030-52240-7_5)
- S2. [Wu, Zhang and Zheng, workload and pupillary responses](https://doi.org/10.3390/app142411975)
- S3. [Krejtz et al., pupil diameter and microsaccades](https://doi.org/10.1371/journal.pone.0203629)
- S4. [Holmqvist et al., retracted article](https://doi.org/10.3758/s13428-021-01762-8) and [retraction notice](https://doi.org/10.3758/s13428-023-02285-0)
- S5. [Dunn et al., reporting guideline](https://doi.org/10.3758/s13428-023-02187-1)
- S6. [Biondi et al., camera blink detection](https://doi.org/10.1049/ccs2.12088)
- S7. [Weber, Thiel and Mayer, adaptive IDE](https://doi.org/10.1145/3603555.3603571)
- S8. [Yanez et al., adaptive visualization review](https://doi.org/10.1111/cgf.15271)
- S9. [Findlater and Gajos, adaptive GUI design and evaluation](https://doi.org/10.1609/aimag.v30i4.2268)
- S10. [Gajos et al., accuracy and predictability](https://doi.org/10.1145/1357054.1357252)
- S11. [Darejeh et al., usability workload review](https://doi.org/10.1177/00187208261427867)
- S12. [Sun and Liao, adaptive AR feedback](https://doi.org/10.1017/dsj.2025.10040)
- S13. [Medeiros et al., EEG in code comprehension](https://doi.org/10.3390/s21072338)
- S14. [Chen, Epps and Paas, diverse task loads](https://doi.org/10.1111/bjep.12577)
- S15. [Jin et al., perceptual and cognitive demands](https://doi.org/10.1080/00140139.2023.2223785)
- S16. [Tang et al., generated-code validation](https://www.nztang.com/assets/files/papers/tang_vlhcc24.pdf)
- L1. [NASA instrument overview](https://www.nasa.gov/human-systems-integration-division/nasa-task-load-index-tlx/) and [Hart, 2006 retrospective](https://www.nasa.gov/wp-content/uploads/2026/01/hfes-2006-paper.pdf)
- L2. [Tobii Nano device information](https://www.tobii.com/products/discontinued/tobii-pro-nano) and [Tobii SDK timestamps](https://www.developer.tobiipro.com/commonconcepts/timestamp-and-timing.html)