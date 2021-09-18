# Use Case 1: Open an existing proof

**Preconditions**

The user is on the main page. At least one proof has been added before.

**Primary actor**

User

**Main scenario**

1. The user sees a list of proofs on the main page.
2. The user chooses the proof they want to open and clicks on it.
3. The proof is opened in a new tab.
4. The option to expand the proof sections is active.
5. The 'Edit' button is active.
6. The 'Close proof' button is active.

**Alternative scenario(s)**

* ... 

[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-1)

# Use Case 2: Add a new proof

**Preconditions**

The user is on the main page.

**Primary actor**

User

**Main scenario**

1. The user clicks on the 'Add new proof' button.
2. The new proof is opened in a new tab in edit mode.
3. There is a blank section for the theorem.
4. The user types in the theorem.
5. There is a blank section for the step of the proof.
6. The user fills in the first step of the proof.
7. The user right-clicks on the section for the proof and chooses one of the following options:
   * 'Add new section' - a new section will be added to the same level of the current section -> back to step 5.
   * 'Add new subsection' - a new section will be added one level below the current section -> back to step 5. 
   * 'Add comment' - a comment field will be opened.
8. The user clicks on 'Save'.
9. The proof will be saved and the user can see the proof in reading mode.
10. The 'Edit proof' button is active.

**Alternative scenario(s)**

* If the user right-clicks on the theorem section instead of a proof section, no options will be available.
* If the user clicks on 'Cancel' instead of 'Save', the proof will not be saved, the current tab is closed, and the user is redirected to the main page.

[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AUC-2)