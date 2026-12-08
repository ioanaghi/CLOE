# T01-A4 — Recorded Gaze Verification Addendum

## 1. Scope and verdict

**IN PROGRESS.** The offline audit verified trial linkage, timestamp integrity within the available files, and sensitivity to a pre-existing engineering quality policy. Participant-level calibration and alignment to rendered task boundaries remain unverified. These checks support engineering feasibility. They do not validate cognitive workload measurement.

Reviewed main CLOE commit `1087c662768c05036e5261860685505855007242` and the local runnable `Study-Runner` artifacts described in `docs/research/T01-A4-measurement-validation-plan.md` and `docs/research/T01-A5-study-runner-evidence.md`. The operator reports five tested people. The additional SQLite session has unverified provenance.

## 2. Recording linkage and calibration

All **20 available files** matched distinct task rows using the session directory, task position, and stimulus code. Every matched task had successful start and stop metadata, and the CSV sample count matched its stop payload. The earlier fingerprint check established the duplicate corpus in the companion Git checkout. This review analyzed the runnable copy once. Four additional task rows have acquisition metadata reporting 8,614 samples in total, with no matching files in the inspected locations. The sixth database session remains outside the participant count.

The joined Tobii payloads expose acquisition status, model, nominal frequency, segment and sample count. Neither the inspected payloads nor the CSV inventory provided a session-linked calibration result, validation target errors, display geometry or recalibration log. Main CLOE's earlier engineering milestone records a developer-confirmed calibration, with no quantitative accuracy. Its calibration cannot be assigned to these five sessions. [Main hardware feasibility record](../../experiments/M0-01-hardware-feasibility.md)

## 3. Timing diagnostics

| Metric | Observed result |
|---|---|
| Device intersample interval, min / median / max | 16,654 / 16,655 / 34,053 µs |
| SDK system intersample interval, min / median / max | 16,548 / 16,655 / 34,074 µs |
| Non-increasing timestamps | 0 in either stream within files |
| Device intervals >25 ms | 62 of 94,403 adjacent pairs across all 20 files |
| SDK system span minus device span, per-file min / median / max | −0.264 / −0.089 / +0.187 ms |
| Server Tobii event interval minus device sample span, per-file min / median / max | +0.247 / +0.363 / +0.379 s |

The span comparison uses first and last samples and the server's logged acquisition start/stop events. It tests agreement in elapsed duration across domains. It cannot estimate a clock offset or individual boundary errors. Browser-visible stimulus and question onsets remain unverified. The positive server/sample-span differences make duration interchangeability unsuitable, and gaps must be retained for temporal processing.

## 4. Offline window quality sensitivity

Applied the main CLOE implementation once per file using 1 s windows and 0.5 s steps on device timestamps. Left-right fusion required finite coordinates and a valid gaze-point flag, and permitted one-eye fallback. Most windows overlap. A window was considered complete for this engineering check when wholly inside the first-to-last sampled timestamp span. That proxy does not certify continuous sampling or stimulus visibility. All 40 incomplete edge windows were ineligible. Threshold order is usable gaze among observed samples, nominal sample coverage, then usable samples relative to the nominal count of 60 per window.

| Engineering policy | Eligible | Unknown | Files with zero eligible windows |
|---|---:|---:|---:|
| Lenient sensitivity (.70, .70, .60) | 3,078 | 78 | 0 |
| Main CLOE M0.3 reference (.80, .80, .70) | 3,063 | 93 | 0 |
| Strict sensitivity (.90, .90, .80) | 2,785 | 371 | 0 |

At the reference setting, eligible/unknown counts were C-L 574/15, C-H 828/17, R-L 660/38 and R-H 1,001/23. Unknown windows include incomplete spans or failures of one or more sample/validity conditions. Reason counts overlap. These are counts of overlapping recording-time windows, weighted toward longer recordings. They should not be used as independent observations or interpreted as evidence that HIGH and LOW differ in workload. The thresholds are engineering sensitivity settings. Participant-level exclusion and workload-analysis rules require separate approval.

## 5. Verification and closure

PowerShell `rg --files`, `rg -n` and `Get-Content` were used to inspect calibration references, collector fields, processing functions and the stored engineering policy. The targeted recording audit ran a Python here-string through `& ../Study-Runner/.venv/Scripts/python.exe -B -` from the main CLOE root, exit 0. It opened `Study-Runner: cloe.sqlite3` in SQLite URI `mode=ro`, parsed CSVs via `csv.DictReader` and computed aggregates using `combine_gaze`, `extract_window_features`, `is_within_recording_bounds` and `evaluate_quality`. Nominal coverage was observed rows / 60, and usable nominal coverage was usable rows / 60. No row-level data or identifiers are reproduced. The SQLite hash after inspection matched the previous audit.

| Acceptance item | Status | Evidence needed to progress |
|---|---|---|
| File-to-task linkage | VERIFIED for 20 files | Establish provenance of the extra session and locate or account for four unavailable files. |
| Calibration quality | TO VALIDATE | Recover participant-session calibration/validation logs if available. Otherwise record new known-target accuracy, precision, coverage and display metadata prospectively. |
| Temporal alignment | TO VALIDATE | Run a supervised browser/Tobii rehearsal with independently verified visible markers and measure mapping errors against the planned endpoint tolerance. |
| Quality policy | VERIFIED for offline sensitivity | Approve study-stage exclusion rules and assess calibration, synchronized boundaries and missingness before participant-level analysis. |
| Workload validity | NOT EXECUTED | Establish authorized provenance and version consistency, then proceed to exploratory analyses under a defined plan. |

The previous **52 passing software tests** document technical checks. The present analysis adds direct recording evidence without replacing live calibration or synchronization validation.
