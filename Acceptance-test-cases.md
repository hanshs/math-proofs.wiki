## Acceptance test case 1 
**Test case ID:** TC-1

**Use Case ID:** [UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1)

### Main success scenario tests
* **Initial system state/inputs**
    * The user (not logged in to the system) chooses to open proof #1 in the system.
    * Proof #1 exists in the system.
* **Expected system state/outputs**
    * Proof #1 is displayed for the user.
    * The user has the option to expand and collapse the sections of proof #1.
    * The user can close proof #1.
### Alternative scenario tests
* **Initial system state/inputs**
    * The poweruser (logged in to the system) chooses to open proof #1 in the system.
    * Proof #1 exists in the system.
* **Expected system state/outputs**
    * Proof #1 is displayed for the poweruser.
    * The poweruser has the option to expand and collapse the sections of proof #1.
    * The poweruser can close proof #1.
    * The poweruser can delete proof #1 from the system.
    * The poweruser can start editing proof #1.
