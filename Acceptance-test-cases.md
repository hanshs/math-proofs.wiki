## Acceptance test case 1 
**Test case ID:** TC-1

**Use Case ID:** [UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1)

### Main success scenario tests
* **Initial system state/inputs**
    * The user (not logged in to the system) chooses to open the proof #1 in the system.
    * The proof #1 exists in the system.
* **Expected system state/outputs**
    * The proof #1 is displayed for the user.
    * The user has the option to expand and collapse the proof sections.
    * The user can close proof #1.
### Alternative scenario tests
* **Initial system state/inputs**
    * The poweruser (logged in to the system) chooses to open the proof #1 in the system.
    * The proof #1 exists in the system.
* **Expected system state/outputs**
    * The proof #1 is displayed for the poweruser.
    * The poweruser has the option to expand and collapse the proof sections.
    * The poweruser can close proof #1.
    * The poweruser can delete proof #1 from the system.
    * The poweruser can start editing proof #1.
