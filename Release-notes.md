# 2nd iteration:
[Deployment](https://math-proofs.vercel.app/)

### Main View
* On opening the application, a list of proofs is shown in the middle of the screen. 
* When any of the proofs are clicked, the user is directed to a detailed view of the clicked proof.
* On the upper right side of the screen, there's a button "Create new proof" for creating a new proof. 
* On clicking the "Create new proof" button, the user is directed to a page for creating a new proof.

### Proof View
* When this view is opened, the proof's assumption and conclusion are presented. 
* Some proofs also contain a more detailed description of the problem and additional arguments.
* Some arguments have additional details linked to it. The details can be seen by clicking on the corresponding argument. Then, the details can be closed by clicking on the argument.

### Proof Creation View
* A new proof can be fitted with an assumption, details, arguments and a conclusion. The corresponding text fields are shown in the middle of the screen. 
* On the lower left of the screen, there's a button "Create proof", which adds the proof to the list of proofs. _WIP, may contain bugs_
* On clicking the "Create proof" button, the is directed to the detailed view of the newly-created proof.
#### Details of creating a new Proof
* An assumption and a conclusion are must be filled before a new proof can be created. 
* A proof can be given a description by filling in the text box under 'Detailed'.
* Arguments for the proof can be searched or chosen from the drop-down menu. Clicking the button "Add" will add the chosen argument to the list of proof's arguments and to the list of all arguments. _WIP, may contain bugs_
* A new argument can be created for the proof. The argument requires a statement and can be given an optional detailed description. Clicking the button "Create" will add the chosen argument to the list of proof's arguments. _WIP, may contain bugs_


# 3rd iteration:
[Deployment](https://math-proofs.vercel.app/)

## New functionality
**Signing in**
* On the main page there is a button for signing in. For signing in the user needs to first register using their GitHub account. After registration the users can sign in using sign in with GitHub.

**Deleting theorems (_proofs_ in the previous version)**
* If the user is signed in and has opened a proof, there is a button for deleting the proof. If the user is not signed in, the deleting option is not available.

**Deleting proof sections when creating a new theorem**
* When a signed in user is creating a new proof, it is possible to add and remove proof steps by clicking on the + or - buttons next to the proof steps respectively.

## Improvements

**New structure for the theorem (_proof_ in the previous version)**
* The proof was renamed to theorem
* The theorem consists of a claim and proof steps.
* Each proof step can have 0 or more substeps.

**Theorem preview when creating a new proof**
* The preview of the theorem will be displayed below the section of theorem creation.
