# Campus Access Knowledge-Based System (KBS)

## Description
This KBS uses Forward Chaining logic to determine if a student should be allowed onto campus based on safety and administrative rules.

## Student Details
- **Name:** Abdinasir
- **Student ID:** 669405

## How to Run
1. Open `kbs_quiz.ipynb` in VS Code or Jupyter.
2. Ensure you have a Python kernel selected.
3. Click "Run All" to see the inference process and final decision.

## Knowledge Representation
### Facts Used:
- `valid_id_card`
- `registered_for_semester`
- `fees_cleared`
- `wearing_safety_mask`

### Rules (IF-THEN):
1. IF `valid_id_card` THEN `identity_confirmed`
2. IF `registered_for_semester` THEN `academic_status_active`
3. IF `identity_confirmed` AND `fees_cleared` THEN `financial_clearance`
4. IF `financial_clearance` AND `academic_status_active` THEN `access_approved`
5. IF `access_approved` AND `wearing_safety_mask` THEN `entry_granted`

## Final Decision Logic
The final decision is triggered by the presence of the fact `entry_granted`. If all safety and administrative conditions are met through inference, access is confirmed.