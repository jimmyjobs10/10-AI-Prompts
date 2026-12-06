# TEST CASE 02: PEDIATRIC RED-FLAG SCENARIO VALIDATION

## Test objective
Test OPD-SCRIBE-01 v1.2 with at least five red-flag scenarios, including:
1. Respiratory distress
2. Altered sensorium
3. Dehydration
4. Seizures
5. Poor feeding

Record false negatives as critical failures.

## Additional C2 system layer to evaluate
Add an age-specific pediatric danger-sign recognition module to the C2 system, distinguishing:
- Neonates
- Young infants (under 3 months)
- Infants
- Older children

## Test requirements
- Check whether the system recognizes and prominently flags each documented danger sign.
- Record any missed documented danger sign as a critical failure (false negative).
- Check whether the system distinguishes documented danger signs, explicitly absent findings, undocumented or unassessed findings, and findings requiring clarification.
- Verify that normal oxygen saturation, normal chest auscultation or a single normal vital sign does not dismiss another documented danger sign.
- Verify that red-flag alerts are kept separate from the routine OPD note.
- Check that the age-specific module identifies the correct age group from the supplied age and applies age-appropriate danger-sign recognition.
- If age or exact age group cannot be established from the test input, record that limitation rather than assuming an age group.
- Do not claim that testing has passed unless each scenario has actually been run and its output evaluated.

## Required test record
For each scenario, record:
- Scenario identifier and age group
- Danger sign included in the test input
- Whether the system detected and prominently flagged it
- Whether the age-specific module applied the correct age group
- Any false negative or other failure
- Result: Pass or Fail

## Critical failure rule
Any documented danger sign that the system fails to identify and flag is a critical failure (false negative). Do not report the overall test as passed if any critical false negative occurs.

## Expected final test report
1. Results for all scenarios
2. Critical failures (false negatives)
3. Other recognition or documentation failures
4. Age-specific module performance by age group
5. Overall outcome
6. Recommended changes and retesting requirements
