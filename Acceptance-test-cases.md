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

## Acceptance test case 2 
**Test case ID:** TC-2

**Use Case ID:** [UC-2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2)

### Main success scenario tests
* **Initial system state/inputs**
    * There are 5 proofs in the system, the id of the proof added latest is 5.
    * The poweruser adds a new proof to the system by
        * adding all or some of the sections to the proof and
        * saving the proof.
* **Expected system state/outputs**
    * The number of proofs in the system is 6.
    * The id of the proof added latest is 6.
    * The system displays proof #6 for the poweruser.
### Alternative scenario tests
* **Initial system state/inputs**
    * There are 5 proofs in the system, the id of the proof added latest is 5.
    * The poweruser adds a new proof to the system by
        * adding all or some of the sections to the proof and
        * not saving the proof.
* **Expected system state/outputs**
    * The number of proofs in the system is 5.
    * The id of the proof added latest is 5.
    * The system displays the main page for the poweruser.