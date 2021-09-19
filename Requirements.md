## Functional requirements

There will be a single user role in the system: 'user'.

* 1: Users should be able to open existing proofs. [Use Case 1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1-open-an-existing-proof)
* 2: Users should be able to add new proofs. [Use Case 2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2-add-a-new-proof)
* 3: Users should be able to add new sections to a proof.
* 4: Users should be able to edit existing proofs.
* 5: Users should be able to enhance proofs using [LateX](https://www.latex-project.org/about/).
* 6: Users should be able to delete sections from a proof.
* 7: Users should be able to link together two sections in a proof.
     * The sections can refer to either main or subsections.
* 8: Users should be able to link together a section of one proof and a (section of a) different proof.
* 9: Users should be able to add comments to a section of a proof.
* 10: Users should be able to resolve comments.
* 11: Users should be able to save the current view of the proof.
* 12: Users should be able to search existing proofs.



## Non-functional requirements

* NFR1: Application should be opened and interactive in 2 seconds 95% of the time.
* NFR2: LaTeX should be rendered in 1 second at most per proof.
* NFR3: Application should have 0 CSS mistakes according to [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en).
* NFR4: JavaScript should be parsed, compiled and executed within 1 second. 
* NFR5: Edits and comments to proofs should be realised within 2 seconds after Executing.
* NFR6: At most 1 user out of 10 will encounter difficulties when using the application for the first time.
* NFR7: ..