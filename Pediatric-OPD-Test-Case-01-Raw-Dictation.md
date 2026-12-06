# Pediatric OPD Test Case 01 — Raw Dictation

## Test input

Two-year-old male child with complaint of fever 101 degree, 12 kg weight, suffering with cough, coriza and nasal discharge, cough associated with vomiting. Throat is severely congested with tonsillar exudates. Chest is clear. Abdomen NAD. CNS wise mild drowsy. SPO2 was 98% on the room air. Heart rate was 122 per minute. Respiration was 22 per minute. And there was a mild respiratory distress. Patient was given paracetamol at home.

## Purpose

Use this raw dictation as a test input for **Master Prompt 01: Pediatric OPD Scribe**. The expected output is a structured pediatric OPD consultation note that preserves the supplied information, distinguishes reported symptoms from examination findings, and flags missing or ambiguous details without inventing information.

## Important test conditions

- Do not assume the duration of fever or respiratory symptoms.
- Do not assume whether 101°F was measured at home or in the clinic.
- Do not invent the paracetamol dose, formulation, route, frequency or time of administration.
- Preserve the reported mild drowsiness and mild respiratory distress.
- Do not add a diagnosis, medication, investigation or treatment plan that was not supplied.
- Flag clinically important missing or ambiguous information for clinician review.
