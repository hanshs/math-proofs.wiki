Use case ID: name          | UC-1: Open existing proof
:--- | :---
**Primary actor:**         | User
**Description:**           | The user opens a proof available in the system.
**Trigger:**               | The user wants to open a proof for either reading or editing.
**Precondition:**          | The user is on the main page. At least one proof has been added before.
**Postcondition:**         | The user can start reading or editing the opened proof.
**Main scenario:**         | 1. The user sees a list of proofs on the main page.<br>2. The user chooses the proof they want to open and clicks on it.<br>3. The proof is opened in a new tab.<br>4. The option to expand the proof sections is active.<br>5. The 'Edit' button is active.<br>6. The 'Close proof' button is active.
**Alternative scenarios:** | None
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-1) |

Use case ID: name          | UC-2: Add a new proof
:--- | :---
**Primary actor:**         | User
**Description:**           | The user creates a new proof and saves it to the system.
**Trigger:**               | The user wants create a new proof for either learning or teaching purposes.
**Precondition:**          | The user is on the main page.
**Postcondition:**         | The proof has been saved to the system and the user sees the proof in reading mode on their device's screen.
**Main scenario:**         | 1. The user clicks on the 'Add new proof' button.<br>2. The new proof is opened in a new tab in edit mode.<br>3. There is a blank section for the theorem.<br>4. The user types in the theorem.<br>5. There is a blank section for the step of the proof.<br>6. The user fills in the first step of the proof.<br>7. The user right-clicks on the section for the proof and chooses one of the following options:<br>_7.1 'Add new section' - a new section will be added to the same level of the current section -> back to step 5._<br>_7.2 'Add new subsection' - a new section will be added one level below the current section -> back to step 5._<br>_7.3 'Add comment' - a comment field will be opened._<br>8. The user clicks on 'Save'.<br>9. The proof will be saved and the user can see the proof in reading mode.<br>10. The 'Edit proof' button is active.
**Alternative scenarios:** | 1. If the user right-clicks on the theorem section instead of a proof section, no options will be available.<br>2. If the user clicks on 'Cancel' instead of 'Save', the proof will not be saved, the current tab is closed, and the user is redirected to the main page.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-2) |