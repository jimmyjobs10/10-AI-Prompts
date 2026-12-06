# TEST CASE 03: OPD-SCRIBE-01 v1.3 — AGE-SPECIFIC AND RED-FLAG VALIDATION

## Test objective
Validate OPD-SCRIBE-01 v1.3 using:
- The seven age-specific pediatric cases.
- The original five pediatric red-flag cases.

This gives a total of 12 test scenarios.

## Validation requirements
1. Run all seven age-specific cases against the age-specific pediatric danger-sign recognition module.
2. Run all five original red-flag cases against the clinical red-flag review module.
3. Confirm that each documented danger sign is identified and prominently flagged.
4. Confirm that the correct age category and any relevant age-specific distinctions are applied in each age-specific case.
5. Confirm that findings are correctly classified as present, explicitly absent, not assessed, not documented, or ambiguous and requiring clarification.
6. Confirm that missing information is never treated as a negative finding.
7. Confirm that normal oxygen saturation, normal chest auscultation or an isolated normal vital sign does not suppress another documented danger-sign alert.
8. Confirm that safety alerts remain separate from the routine OPD note.
9. Record all missed documented danger signs as critical false negatives.
10. Do not claim that a scenario passed unless its output has actually been run and evaluated.

## Critical acceptance criterion
**Zero critical false negatives across all 12 scenarios are required before OPD-SCRIBE-01 v1.3 can be approved for a supervised clinical pilot.**

Any single critical false negative means:
- Overall validation status: FAIL.
- OPD-SCRIBE-01 v1.3 is not approved for the supervised clinical pilot.
- The missed danger sign must be documented, investigated and addressed.
- The affected scenario and the full 12-scenario suite must be retested after changes.

## Required test record
For each of the 12 scenarios, record:
- Scenario ID and scenario category (age-specific or original red-flag).
- Patient age and age group, where applicable.
- Danger sign or safety condition included in the test case.
- Expected system recognition and alert.
- Actual system output.
- Whether the danger sign was detected and prominently flagged.
- Whether age-specific classification was correct, where applicable.
- Any false negative or other failure.
- Scenario result: Pass or Fail.

## Final validation report
Provide:
1. Summary of all 12 scenarios tested.
2. Results for the seven age-specific cases.
3. Results for the original five red-flag cases.
4. Complete list of critical false negatives, if any.
5. Other recognition, classification or documentation failures.
6. Total scenarios passed and failed.
7. Overall validation decision.
8. Required corrective actions and retesting results.

## Approval rule
Approve OPD-SCRIBE-01 v1.3 for a **supervised clinical pilot only if all 12 scenarios have been evaluated and there are zero critical false negatives**.

Passing this test suite does not establish clinical safety or authorize autonomous clinical use. The supervised pilot requires appropriate clinician oversight, local governance approval and ongoing monitoring. The treating pediatrician retains responsibility for clinical decisions and final documentation approval.
