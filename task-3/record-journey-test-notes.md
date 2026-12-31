# Task 3 Subtask 5 — Record journey test notes

## Scope

Reviewed the simulated student directory, student profile, attendance page, shared sample JSON, learning-level and periodic-assessment sections, and educator-observation view.

All records are fictional. No real child information is used.

## Journey and sample-record checks

| Simulated record | Attendance entries | Learning and assessment data | Observation display |
|---|---|---|---|
| SIM-001 | December 2026: 2 Present, 1 Absent; 3 recorded; 66.7% attendance | Kannada, English and Mathematics each have a Period 1 placeholder; date and result are unavailable. Starting/ending level values remain unavailable. | One clearly labelled sample placeholder observation under General development. |
| SIM-002 | December 2026: 1 Present, 0 Absent; 1 recorded; 100.0% attendance | Starting/ending levels unavailable; no periodic assessment entries. | The “Not recorded” placeholder is suppressed; empty state is shown instead. |
| SIM-003 | December 2026: 0 Present, 0 Absent, 1 Not recorded; 0 recorded; rate not calculated | Starting/ending levels unavailable; no periodic assessment entries. | Empty state; no observation is presented as a result. |
| SIM-004 | No attendance entries; 0 recorded; rate not calculated | Starting/ending levels unavailable; no periodic assessment entries. | Empty state. |

## Attendance total checks

- SIM-001, December 2026: Present = 2, Absent = 1, Recorded = 3, Rate = 2 / 3 = 66.7%.
- SIM-001, academic year 2026–2027: same totals because the sample contains no other attendance months for that student/year.
- SIM-002, December 2026: Present = 1, Absent = 0, Recorded = 1, Rate = 100.0%.
- SIM-003, December 2026: one Not recorded entry; it is excluded from the recorded total and attendance rate.
- SIM-004, academic year 2026–2027: no entries; rate remains “—”.

## Navigation and usability fixes

- Added an Attendance link to each loaded student profile, passing that student's UID to the attendance page.
- Attendance now opens with the same student selected and includes a return link to that student's profile.
- When a student/year has no attendance entries, the month selector now asks the user to choose a month rather than assuming January.
- Unrecorded observation placeholders are not rendered as saved observations; the empty state is shown instead.
- Existing subject labels remain Kannada, English and Mathematics. Period 1 is explicitly marked as a placeholder awaiting SparkL confirmation.
- Unavailable level values and assessment results remain labelled as unavailable rather than being inferred.

## Assumptions requiring confirmation

1. SparkL staff should confirm the official learning-level names and any skill-grade rules before real values or calculations are introduced.
2. SparkL staff should confirm the official assessment-period names, assessment dates and result format. “Period 1” in the sample is only a placeholder.
3. Staff should confirm the academic-year calendar and whether attendance should be assigned to academic years using the current field.
4. Educator observation categories follow the task brief; staff should confirm whether a subject is required for each category and any note-retention/access rules.
5. New observation entries are stored in browser local storage for this prototype only. They are not shared with other educators, devices or a server.

## Validation limitation

The sample JSON and attendance calculations were checked against the displayed rules, and source/navigation paths and missing-data handling were reviewed. A live interactive browser session was not available, so clicking through the rendered pages and submitting the form in a browser remains a manual verification step. Do not treat this source-level check as a completed browser acceptance test.
