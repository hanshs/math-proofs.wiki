## Functional requirements

There will be a single user role in the system: 'user'.

* FR-1: Users should be able to open existing proofs.
[UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1-open-an-existing-proof),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-1)
* FR-2: Users should be able to add new proofs.
[UC-2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2-add-a-new-proof),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-2)
* FR-3: Users should be able to add new sections to a proof.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-3)
* FR-4: Users should be able to edit existing proofs.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-4)
* FR-5: Users should be able to enhance proofs using [LateX](https://www.latex-project.org/about/).
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-5)
* FR-6: Users should be able to delete sections from a proof.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-6)
* FR-7: Users should be able to link together two sections in a proof.
     * The sections can refer to either main or subsections.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-7)
* FR-8: Users should be able to link together a section of one proof and a (section of a) different proof.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-8)
* FR-9: Users should be able to add comments to a section of a proof.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-9)
* FR-10: Users should be able to resolve comments.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-10)
* FR-11: Users should be able to save the current view of the proof.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-11)
* FR-12: Users should be able to search existing proofs.
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-12)



## Non-functional requirements

* NFR-1: Application should be opened and interactive in 2 seconds 95% of the time.
* NFR-2: LaTeX should be rendered in 1 second at most per proof.
* NFR-3: Application should have 0 CSS mistakes according to [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en).
* NFR-4: JavaScript should be parsed, compiled and executed within 1 second according to [Lighthouse](https://developers.google.com/web/tools/lighthouse). 
* NFR-5: Edits and comments to proofs should be realised within 2 seconds after Executing.
* NFR-6: At most 1 user out of 10 will encounter difficulties when adding a new proof for the first time.
* NFR-7: Performance score should be 90 or above according to [Lighthouse](https://developers.google.com/web/tools/lighthouse).