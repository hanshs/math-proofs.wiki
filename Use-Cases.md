## Use Case 1
Use case ID: name          | UC-1: Open existing proof
:--- | :---
**Primary actor:**         | User
**Description:**           | The user opens a proof available in the system.
**Trigger:**               | The user wants to open a proof for either reading or editing.
**Precondition:**          | The user is on the main page. At least one proof has been added before.
**Postcondition:**         | The user can start reading or editing the opened proof.
**Main scenario:**         | 1. The user sees a list of proofs on the main page.<br>2. The system enables the user to choose the proof they want to open.<br>3. The user chooses the proof they want to open.<br>4. The system displays the proof for the user.<br>5. The system enables the user to expand the proof sections.<br>6. The system enables the user to close the proof.
**Alternative scenarios:** | If the user is logged in to the system when opening a proof, the system also enables the user to start editing the proof.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-1) |
<br>

## Use Case 2
Use case ID: name          | UC-2: Add a new proof
:--- | :---
**Primary actor:**         | Poweruser
**Description:**           | The poweruser creates a new proof and saves it to the system.
**Trigger:**               | The poweruser wants create a new proof for either learning or teaching purposes.
**Precondition:**          | The poweruser is on the main page.
**Postcondition:**         | The system has saved the proof to the database and displays the proof for the user on their device's screen.
**Main scenario:**         | 1. The poweruser is on the main page of the system.<br>2. The system enables the poweruser to add a new proof.<br>3. The poweruser chooses to add a new proof.<br>4. The system displays the page for creating a new proof with a section for the theorem and a section for the first step of the proof.<br>5. The poweruser types in the theorem.<br>6. The poweruser types in the step of the proof.<br>7. The system enables the poweruser to add a new section, a new subsection or a comment. <br>8. The poweruser makes the choice and the system responds accordingly:<br>_8.1 for adding a new section - a new blank section will be added to the same level of the current section -> back to step 6._<br>_8.2 for adding a new subsection - a new blank section will be added one level below the current section -> back to step 6._<br>_8.3 'Add comment' - the system enables the user to add a comment._<br>9. The system enables the poweruser to save the proof or discard it.<br>10. The poweruser chooses to save the proof.<br> 11. The proof will be saved and the poweruser can see the proof on the display of their device.
**Alternative scenarios:** | If the poweruser chooses to discard the proof, the system will not save the proof and displays the main page. 
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-2) |
<br>

## Use Case 3
Use case ID: name          | UC-3: Edit an existing proof
:--- | :---
**Primary actor:**         | Poweruser
**Description:**           | The poweruser edits a proof in the system.
**Trigger:**               | The poweruser needs to make changes to a proof that has been added to the system before.
**Precondition:**          | The poweruser is logged on to the system and on the main page. At least one proof has been added before.
**Postcondition:**         | The changes made to the proof have been saved to the database by the system.
**Main scenario:**         | 1. The poweruser opens an existing proof as described in [UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1-open-an-existing-proof) (steps 1-5).<br>2. The poweruser chooses to edit the proof.<br>3. The system enables the poweruser to edit all the sections in the proof.<br> 4. The user edits the needed section(s) as described in [link to UC for editing a proof section]()<br>5. The system enables the poweruser to save the changes.<br>6. The system enables the poweruser to discard the changes.<br>7. The user saves the changes.<br>8. The system saves the changes to the database and displays the proof for the poweruser.
**Alternative scenarios:** | If the poweruser chooses to discard the changes the system will not save the changes to the database and displays the proof for the poweruser.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-3) |
<br>