## Functional requirements

There will be a single user role in the system: 'user'.

* 1: Users should be able to open existing proofs. [Use Case 1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1-open-an-existing-proof)
* 2: Users should be able to add new proofs. [Use Case 2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2-add-a-new-proof)
* 3: Users should be able to add new sections to a proof.
* 4: Users should be able to edit existing sections of a proof.
* 5: Users should be able to delete sections from a proof.
* 6: Users should be able to link together two sections in a proof.
     * The sections can refer to either main or subsections.
* 7: Users should be able to link together a section of one proof and a (section of a) different proof.
* 8: Users should be able to add comments to a section of a proof.
* 9: Users should be able to resolve comments.
* 10: Users should be able to save the current view of the proof.
* 11: Users should be able to search existing proofs.



## Non-functional requirements

* NFR1: The data format of a proof should be extensible, so that new keys could be added
* NFR2: ...