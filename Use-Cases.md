## Use Case 1
Use case ID: name          | UC-1: Open existing proof
:--- | :---
**Related requirements:**  | [FR-1](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_1), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-6](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_6), [FR-7](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_7), [FR-8](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_8), [FR-9](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_9), [FR-10](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_10), [FR-11](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_11), [FR-14](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_14)
**Primary actor:**         | User
**Description:**           | The user opens a proof available in the system.
**Trigger:**               | The user wants to open a proof for either reading or editing.
**Precondition:**          | The user is on the main page. At least one proof has been added before.
**Postcondition:**         | The user can start reading or editing the opened proof.
**Main scenario:**         | 1. The system retrieves a list of all the proofs from the database and displays the proofs for the user on their device's screen.<br>2. The user chooses the proof they want to open.<br>3. The system retrieves the selected proof from the database and displays the proof for the user.<br>4. The system enables the user to expand the proof steps.<br>5. The system enables the user to close the proof.
**Alternative scenarios:** | If the user is logged in to the system:<br>4a. the system enables the user to edit the proof.<br>4b. the system enables the user to delete the proof from the system.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-1) |
**Mockups:**                | [Main page](https://user-images.githubusercontent.com/56925759/136181145-e4dbcbab-6758-4552-a8bc-61f5e61dcf54.png), [viewing proof](https://user-images.githubusercontent.com/56925759/136648206-5bbc9cca-bd43-4fa2-9116-6f2bf77ef98d.png)
**Acceptance test case:**   | [TC-1](https://github.com/hanshs/math-proofs/wiki/Acceptance-test-cases#acceptance-test-case-1)
<br>

## Use Case 2
Use case ID: name          | UC-2: Add a new proof
:--- | :---
**Related requirements:**   | [FR-3](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_3), [FR-12](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_12)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser creates a new proof and saves it to the system.
**Trigger:**               | The poweruser wants create a new proof for either learning or teaching purposes.
**Precondition:**          | The poweruser is on the main page.
**Postcondition:**         | The system has saved the proof to the database and displays the proof for the poweruser on their device's screen.
**Main scenario:**         | 1. The poweruser is logged in to the system and on the main page of the system.<br>2. The system enables the poweruser to add a new proof.<br>3. The poweruser chooses to add a new proof.<br>4. The system displays the page for creating a new proof with a step for the claim of the theorem and a step for the first step of the proof. The system enables the poweruser to add and remove additional claims and steps and also add and remove comments.<br>5. The poweruser types in the theorem.<br>6. The poweruser types in the step of the proof.<br>7. After adding the claim and the first step, the system enables the poweruser to save or discard the proof.<br>8. The poweruser continues to edit the theorem until it is ready or they need to stop. During that time the system responds accordingly:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.1 'Add new step' - a new blank step will be added to the same level of the current step -> [UC-5](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-5) + back to step 6.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.2 'Add new substep' - a new blank step will be added one level below the current step -> [UC-5](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-5) + back to step 6.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.3 'Add comment' - a field for adding comments will be opened -> [UC-9](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-9).<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.4 'Delete step' -> [UC-11](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-11).<br>9. The poweruser chooses to save the proof.<br>10. The system saves the proof to the database and displays the proof for the poweruser on their device's screen.
**Alternative scenarios:** | 9a. If the poweruser chooses to discard the proof, the system will not save the proof to the database and displays the main page for the poweruser on their device's screen. 
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-2) |
**Mockups:**                | [Add proof](https://user-images.githubusercontent.com/56925759/136658338-0823bd5a-cdd3-424d-abff-3072b43ca2da.png)
**Acceptance test case:**   | [TC-2](https://github.com/hanshs/math-proofs/wiki/Acceptance-test-cases#acceptance-test-case-2)
<br>

## Use Case 3
Use case ID: name          | UC-3: Edit an existing proof
:--- | :---
**Related requirements:**   | [FR-1](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_1), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-5](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_5), [FR-12](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_12)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser edits a proof in the system.
**Trigger:**               | The poweruser needs to make changes to a proof that which is already available in the system.
**Precondition:**          | The poweruser is logged on to the system and on the main page. At least one proof is available in the system.
**Postcondition:**         | The system has saved the changes to the database and displays the proof for the poweruser on their device's screen.
**Main scenario:**         | 1. The poweruser is logged in to the system and opens an existing proof as described in [UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1) (steps 1-4).<br>2. The system enables the poweruser to edit the proof.<br>3. The poweruser chooses to edit the proof.<br>4. The system enables the poweruser to edit all the steps in the proof and save or discard the changes.<br> 5. The poweruser edits the needed step(s).<br>6. The poweruser saves the changes.<br>7. The system saves the changes to the database and displays the proof for the poweruser on their device's screen.
**Alternative scenarios:** | 6a. If the poweruser chooses to discard the changes, the system will not save the changes to the database and displays the proof for the poweruser on their device's screen.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-3) |
**Mockups:**                | [Edit proof](https://user-images.githubusercontent.com/56925759/136658549-f696d959-9bfd-4b5f-b2f4-b290b7c541ec.png)
<br>

## Use Case 4
Use case ID: name          | UC-4: Write proofs in LaTeX
:--- | :---
**Related requirements:**   | [FR-3](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_3), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-5](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_5)
**Primary actor:**         | Poweruser
**Description:**           | When editing or creating proofs the poweruser uses LaTeX syntax.
**Trigger:**               | The proofs need to have a professional look and LaTeX is common for writing mathematical texts.
**Precondition:**          | The poweruser is either creating a new proof or editing an existing one.
**Postcondition:**         | The system displays the proof text with the compiled version of the written LaTeX code. 
**Main scenario:**         | 1. The poweruser is logged in to the system and has started either editing an existing proof as described in [UC-3](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-3) (steps 1 - 3) or adding a new proof as described in [UC-2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2) (steps 1 - 4). <br>2. The poweruser types in the text to the needed step using LaTeX syntax.<br>3. The system displays the compiled version of the LaTeX syntax in the theorem preview section of the page.<br>4. The poweruser checks the compiled version of the text.<br>5. The poweruser saves the theorem.<br>6. The system saves the changes to the database and displays the proof for the user on their device's screen.
**Alternative scenarios:** | 3a. If the poweruser has typed in the LaTeX syntax incorrectly, the system will display the input in the theorem previw part of the page as it is.<br>5a. If the poweruser discards the changes, the system will not save the changes to the database and displays the main page for poweruser on their device's screen.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-4) |
**Mockups:**                | [LaTeX before compiling](https://user-images.githubusercontent.com/56925759/136658992-d16af81a-6d05-4e6e-a673-555beef19956.png), [LaTeX after compiling](https://user-images.githubusercontent.com/56925759/136659008-216777dd-5f23-46e2-a968-d842bbaf5e4e.png)
**Acceptance test case:**   | [TC-4](https://github.com/hanshs/math-proofs/wiki/Acceptance-test-cases#acceptance-test-case-4)
<br>

## Use Case 5
Use case ID: name          | UC-5: Add new step to proof
:--- | :---
**Related requirements:**   | [FR-6](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_6), [FR-3](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_3), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-5](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_5), [FR-12](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_12)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser adds a new step to a proof.
**Trigger:**               | The poweruser wants to add a new step in order to write well structured proofs.
**Precondition:**          | The poweruser is editing a proof.
**Postcondition:**         | The system has added a new step to the proof and the poweruser can start editing it. 
**Main scenario:**         | 1. The poweruser has started editing a proof and the system enables the poweruser to add a new step/substep to the proof.<br>2. The poweruser chooses to add a new step.<br>3. The system adds a new step to the proof on the same level as the selected step.<br>4. The poweruser starts editing the newly added step.
**Alternative scenarios:** | 2a. If the poweruser chooses to add a new substep to the selected proof step then the system adds a new step one level below the selected step.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-5) |
**Mockups:**               | [Before adding new step/substep](https://user-images.githubusercontent.com/56925759/136659963-65a21eea-0182-4273-af32-759fa3022488.png), [after adding new step](https://user-images.githubusercontent.com/56925759/136659970-77534bc7-c626-4cb2-af2e-671eeeaa4423.png), [after adding new substep](https://user-images.githubusercontent.com/56925759/136659971-e379b926-5cbc-4842-af4b-2f61f229b5b3.png)
<br>

## Use Case 6
Use case ID: name          | UC-6: Delete a step from proof
:--- | :---
**Related requirements:**   | [FR-7](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_7), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser deletes a step from a proof.
**Trigger:**               | The poweruser wants to delete an unnecessary step.
**Precondition:**          | The poweruser is editing a proof.
**Postcondition:**         | The system has marked the step as deleted in the database and displays the proof without the deleted step for the poweruser on their device's screen. 
**Main scenario:**         | 1. The poweruser has started editing a proof and the system enables the poweruser to delete a step from the proof.<br>2. The poweruser deletes a step from the proof.<br>3. The system enables the poweruser to confirm or cancel the deletion.<br>5. The poweruser confirms the deletion.<br>6. The system marks the proof as deleted in the database and displays the proof without the deleted step for the poweruser on their device's screen.
**Alternative scenarios:** | 3a. If the poweruser deletes a step that has substeps, the system will inform the poweruser about it and will enable the poweruser to choose whether they want to continue or not.<br>3b If the poweruser chooses to delete a step that is linked to a step in another proof, the system will not enable the poweruser to continue with deleting the step.<br>4a. If the poweruser chooses to cancel the deletion, the system will not make any changes to the database and displays the proof with the step for the poweruser on their device's screen.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-6) |
**Mockups:**               | [Before deleting the step](https://user-images.githubusercontent.com/56925759/136661151-889c3bff-9a13-46c3-a89b-d97fc30509f2.png), [confirm deletion](https://user-images.githubusercontent.com/56925759/136661149-c8bbabaa-a464-45ca-b0bc-55e8d502db08.png), [after deleting the step](https://user-images.githubusercontent.com/56925759/136661147-a7735abf-00ac-4d13-b5a1-cf109dfec486.png)
<br>

## Use Case 7
Use case ID: name          | UC-7: Link together two steps in a proof
:--- | :---
**Related requirements:**   | [FR-8](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_8), [FR-9](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_9)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser links together two steps in a proof.
**Trigger:**               | The poweruser wants to link together steps in a proof in order to bring out the dependencies in the proof.
**Precondition:**          | The poweruser is editing a proof and at least two steps have already been added.
**Postcondition:**         | The system has linked together the selected steps of the proof and displays the proof with the linking emphasized for the poweruser on their device's screen. 
**Main scenario:**         | 1. The poweruser has started editing a proof and the system enables the poweruser to select a step for linking.<br>2. The poweruser selects the first step for linking.<br>3. The system enables the poweruser to choose a proof of the other step. Among those is the same proof the poweruser is editing.<br>4. The poweruser chooses the same proof.<br>5. The system enables the poweruser to select the second sstep for linking.<br>6. The poweruser selects the second step.<br>7. The system enables the user to confirm or cancel the linking of the selected steps.<br>8. The poweruser confirms the linking.<br>9. The system links together the ssteps and displays the proof with the linking emphasized for the poweruser on their device's screen.
**Alternative scenarios:** | 4a. If the poweruser chooses another proof, the system will enable the poweruser to select the step among the steps available in that proof, see [UC-8](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-8).<br>8a. If the poweruser chooses to discard the linking of the steps, the system will not link the selected steps together.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-7) |
**Mockups:**               | [Choosing ssteps](https://user-images.githubusercontent.com/56925759/136695401-ac2fb4db-524a-4eae-b17a-29a9d0e2d3ce.png), [after linking](https://user-images.githubusercontent.com/56925759/136696135-8d05c3c0-54ae-4926-88ef-2d246ab443c8.png)
**Acceptance test case:**   | [TC-5](https://github.com/hanshs/math-proofs/wiki/Acceptance-test-cases#acceptance-test-case-5)
<br>

## Use Case 8
Use case ID: name          | UC-8: Link together two steps from two different proofs.
:--- | :---
**Related requirements:**  | [FR-8](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_8), [FR-9](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_9)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser links together two steps from two different proofs.
**Trigger:**               | The poweruser wants to link together steps from different proofs in order to bring out the dependencies between proofs.
**Precondition:**          | There are at least two proofs in the system and the poweruser is editing one of them.
**Postcondition:**         | The system has linked together the selected steps from the two different proofs and displays the proof being edited for the poweruser on their device's screen. 
**Main scenario:**         | 1. The poweruser has started editing a proof and the system enables the poweruser to select a step for linking.<br>2. The poweruser selects the first step for linking.<br>3. The system enables the poweruser to choose a proof of the other step. Among those is the same proof the poweruser is editing.<br>4. The poweruser chooses a proof that is not being edited currently.<br>5. The system enables the poweruser to select the second step from the chosen proof.<br>6. The poweruser selects the second step.<br>7. The system enables the user to confirm or cancel the linking of the selected steps.<br>8. The poweruser confirms the linking.<br>9. The system links together the steps and displays the proof being edited for the poweruser on their device's screen.
**Alternative scenarios:** | 4a. If the poweruser chooses the same proof, the system will enable the poweruser to select the step from the same proof, see [UC-7](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-7).<br>8a. If the poweruser chooses to discard the linking of the steps, the system will not link the selected steps together.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-8) |
**Mockups:**               | [Choosing steps](https://user-images.githubusercontent.com/56925759/136695675-db7e1a33-b767-4a83-982c-8c18d230e469.png), [after linking](https://user-images.githubusercontent.com/56925759/136696130-a727c474-eccf-4c40-8b54-cad59e6e46ba.png)
<br>

## Use Case 9
Use case ID: name          | UC-9: Comment a step of a proof
:--- | :---
**Related requirements:**  | [FR-10](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_10), [FR-11](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_11)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser comments a step of a proof.
**Trigger:**               | The poweruser wants to comment a step of a proof in order to bring out possible mistakes in the step.
**Precondition:**          | There is at least one proof in the system and the poweruser is editing it.
**Postcondition:**         | The system has saved the comment to the database and displays the proof for the poweruser. 
**Main scenario:**         | 1. The poweruser has started editing a proof and the system enables the poweruser to add comments to the steps of the proofs.<br>2. The system enables the poweruser to type in the comment for the selected step.<br>3. The poweruser adds a comment to the needed step.<br>4. The system enables the poweruser to save or discard the comment.<br>5. The poweruser chooses to save the comment.<br>6. The system will save the comment to the database and displays the proof with the newly added comment.
**Alternative scenarios:** | 4a. If the poweruser chooses to discard the comment, the system will not save the comment to the database and displays the proof without the comment.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-9) |
**Mockups:**               |  [Type in and save comment](https://user-images.githubusercontent.com/56925759/136664565-7a014178-fc52-4d84-b646-9dfbcfe2d5ee.png), [saved comment](https://user-images.githubusercontent.com/56925759/136664560-240ebc2b-7c20-4336-a849-2cf0fbbb6c80.png)
<br>

## Use Case 10
Use case ID: name          | UC-10: Resolve a comment
:--- | :---
**Related requirements:**  | [FR-11](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_11), [FR-10](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_10)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser resolves a comment added to a step of a proof.
**Trigger:**               | The poweruser has corrected the mistake in the commented step and wants to mark the comment resolved.
**Precondition:**          | There is at least one proof with a commented step in the system and the poweruser is editing it.
**Postcondition:**         | The system has saved the resolved comment status to the database and displays the proof for the poweruser on their device's screen. 
**Main scenario:**         | 1. The poweruser has started editing a proof with a commented step and the system enables the poweruser read the comments of the steps.<br>2. The poweruser reads the comment.<br>3. The system enables the poweruser to mark the comment resolved.<br>4. The poweruser marks the comment resolved.<br>5. The system changes the status of the comment to resolved in the database and displays the proof without the newly resolved comment for the poweruser on their device's screen.
**Alternative scenarios:** | None
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-10) |
**Mockups:**               | [Resolving](https://user-images.githubusercontent.com/56925759/136696783-78ab0964-502f-447e-a256-84148998f0e2.png), [after resolving](https://user-images.githubusercontent.com/56925759/136696777-ab8699b3-a9ba-434a-97a5-8ceb0803ee79.png)
<br>

## Use Case 11
Use case ID: name          | UC-11: Delete a proof
:--- | :---
**Related requirements:**  | [FR-14](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_14), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4)
**Primary actor:**         | Poweruser
**Description:**           | The poweruser deletes a proof from the system.
**Trigger:**               | The poweruser does not need the proof in the system anymore and deletes it.
**Precondition:**          | There is at least one proof in the system and the poweruser is viewing it.
**Postcondition:**         | The system has marked the status of the proof as deleted and the poweruser can no longer see it in the system. 
**Main scenario:**         | 1. The poweruser is viewing the proof after following the steps 1. - 4. in [UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1).<br>2. The system enables the poweruser to delete the proof.<br>3. The poweruser chooses to delete the proof.<br>4. The system enables the poweruser to confirm the deletion.<br>5. The poweruser confirms the deletion.<br>6. The system changes the status of the proof to deleted in the database and displays information about the deletion of the proof.<br>7. The poweruser can no longer see the proof in the system.
**Alternative scenarios:** | 5a. If the poweruser chooses to discard the deletion, the system will not change the status of the proof in the database and the poweruser can still see the proof in the system.<br>5b. If the poweruser confirms a deletion of a proof that has at least one step with a link to a step in a different proof, the system will not allow the poweruser to continue with the deletion and informs the poweruser about it.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-11) |
**Mockups:**               | [Deleting a proof](https://user-images.githubusercontent.com/56925759/136697569-041603dd-47ce-4b58-a798-18bc58cf4a9b.png), [after deletion](https://user-images.githubusercontent.com/56925759/136697565-1807bf40-0ef7-471b-84a7-a823d80ce37e.png)
<br>

## Use Case 12
Use case ID: name          | UC-12: Search proofs
:--- | :---
**Related requirements:**  | [FR-2](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_2), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-12](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_12), [FR-14](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_14)
**Primary actor:**         | User
**Description:**           | The user searches for a proof they need to open.
**Trigger:**               | The user needs to open a specific proof and wants to find it without going through the entire list of proofs in the system.
**Precondition:**          | The user is on the main page. At least one proof has been added before.
**Postcondition:**         | The system displays the searched proof for the user on their device's screen.
**Main scenario:**         | 1. The system retrieves a list of all the proofs from the database and displays the proofs for the user on their device's screen.<br>2. The system enables the user add search filters in order to find the proof they need.<br>3. The user adds the filters.<br>4. The system retrieves a list of all the proofs that match the filtering condition(s) and displays them for the user on their device's screen.<br>5. The system enables the user to select the proof they need.<br>6. The user selects the proof they searched for and the system displays the proof for the user on their device's screen.
**Alternative scenarios:** | If there are no proofs that match the given filter or there is a mistake in the filter the system notifies the user about it.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aissue+is%3Aopen+label%3AUC-12) |
**Mockups:**                | [Main page](https://user-images.githubusercontent.com/56925759/140697374-14a8eb39-2d6b-4726-beb4-e31d5b2ace12.png), [searching for a proof](https://user-images.githubusercontent.com/56925759/140697378-ca41b88b-22f2-40ee-8702-d40a29987469.png), [no proofs found](https://user-images.githubusercontent.com/56925759/140699667-f9fd1c39-eabc-4ed3-bd43-4879f4734621.png)
<br>

## Use Case 13
Use case ID: name          | UC-13: Save proof
:--- | :---
**Related requirements:**  | [FR-3](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_3), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-12](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_12) 
**Primary actor:**         | Poweruser
**Description:**           | The poweruser saves the proof they are currently editing.
**Trigger:**               | The poweruser needs to save the proof in its current form.
**Precondition:**          | The poweruser is editing a proof.
**Postcondition:**         | The system displays the saved proof for the poweruser on their device's screen.
**Main scenario:**         | 1. The poweruser has either stared adding a new proof ([UC-2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2)) or is editing an existing one ([UC-3](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-3)).<br>2. The system enables the poweruser to save or discard the current state of the proof.<br>3. The poweruser saves the current state of the proof.<br>4. The system saves the current state of the proof to the database and displays the proof for the poweruser on their device's screen.
**Alternative scenarios:** | If the poweruser chooses to discard the changes, the system will not save the changes to the database and displays the proof as it originally was for the poweruser on their device's screen.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aissue+is%3Aopen+label%3AUC-13) |
**Mockups:**                | [Editing](https://user-images.githubusercontent.com/56925759/140701929-7b6c93ea-e5b3-47e2-8994-df940449f268.png), [saved](https://user-images.githubusercontent.com/56925759/140701938-ffe4496c-6065-4c66-8b68-37bbf948c3ba.png)
<br>

## Use Case 14
Use case ID: name          | UC-14: Sign in
:--- | :---
**Related requirements:**  | [FR-3](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_3), [FR-4](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_4), [FR-5](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_5), [FR-6](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_6), [FR-7](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_7), [FR-8](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_8), [FR-9](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_9), [FR-10](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_10), [FR-11](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_11), [FR-12](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_12), [FR-13](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_13), [FR-14](https://github.com/hanshs/math-proofs/wiki/Requirements/#fr_14) 
**Primary actor:**         | Poweruser
**Description:**           | The poweruser signs in to the system.
**Trigger:**               | The poweruser needs protect their work from being edited or removed by unaouthorized users.
**Precondition:**          | The poweruser is on the main page of the system.
**Postcondition:**         | The poweruser is signed in to the system and has access to add, edit and delete proofs.
**Main scenario:**         | 1. The poweruser on the main page of the system.<br>2. The system enables the poweruser to sign in.<br>3. The powerusers chooses to sign in.<br>4. The system enables the poweruser to give their credentials.<br>5. The poweruser gives their credentials.<br>6. The system checks if the user is authorized to access the system and grants them poweruser access to the system.<br>7. The system displays the main page with the option to add proofs and sign out from the system.
**Alternative scenarios:** | 6a. If the credentials are incorrect or the access rights are missing, the system notifies the poweruser about it and will not sign them in.
**Priority:**              | Must
[**Related tasks**](https://github.com/hanshs/math-proofs/issues?q=is%3Aissue+is%3Aopen+label%3AUC-14) |
**Mockups:**                | [Main page before sign in](https://user-images.githubusercontent.com/56925759/140760763-424d873a-441c-4c94-bc66-7dfc195f4efc.png), [account confirmation](https://user-images.githubusercontent.com/56925759/140760758-4314235f-78a7-47ae-8550-4f00452d97ff.png), [main page after sign in](https://user-images.githubusercontent.com/56925759/140760825-38a5070a-b46c-4d2f-b118-59bb71a0d2f2.png)
**Acceptance test case:**   | [TC-3](https://github.com/hanshs/math-proofs/wiki/Acceptance-test-cases#acceptance-test-case-3)
<br>