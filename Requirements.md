## Functional requirements

There will be two user roles in the system: poweruser and user. The poweruser includes also the user role. The distinction between poweruser and user is that the poweruser is logged in to the system and the user is not.

### Proof Management

1. <a name="fr_1"></a>FR-1: As a user I want to open existing proofs so that I can read them.
[UC-1](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-1),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-1)
2. <a name="fr_2"></a>FR-2: As a user I want to search existing proofs so that I can find the needed proof quickly.
[UC-12](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-12),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-2)
3. <a name="fr_3"></a>FR-3: As a poweruser I want to add new proofs so that I can learn writing proofs.
[UC-2](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-2),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-3)
4. <a name="fr_4"></a>FR-4: As a poweruser I want to edit existing proofs so that I can correct mistakes.
[UC-3](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-3),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-4)
5. <a name="fr_5"></a>FR-5: As a poweruser I want to write proofs using [LateX](https://www.latex-project.org/about/) so that the proofs will have a professional look.
[UC-4](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-4),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-5)
6. <a name="fr_12"></a>FR-12: As a poweruser I want to save the current view of the proof so that I can continue editing the proof later.
[UC-13](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-13),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-12)
7. <a name="fr_14"></a>FR-14: As a poweruser I want to delete a proof so that I do not have to see irrelevant information in the system.
[UC-11](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-11),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-14)
### Proof Section Management

8. <a name="fr_6"></a>FR-6: As a poweruser I want to add new sections to proofs so that I can create well-structured proofs.
[UC-5](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-5),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-6)
9. <a name="fr_7"></a>FR-7: As a poweruser I want to delete sections from a proof so that I can remove unnecessary parts from it.
[UC-6](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-6),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-7)
10. <a name="fr_8"></a>FR-8: As a poweruser I want to link together two sections in a proof so that I can bring out the dependencies within the proof.
     * The sections can refer to either main or subsections.
[UC-7](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-7),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-8)
11. <a name="fr_9"></a>FR-9: As a poweruser I want to link together a section of one proof and a (section of a) different proof so that I can bring out the dependencies between different proofs.
[UC-8](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-8),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-9)

### Comment Management

12. <a name="fr_10"></a>FR-10: As a poweruser I want to add comments to a section of a proof so that I can refer to a possible mistake in the proof.
[UC-9](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-9),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-10)
13. <a name="fr_11"></a>FR-11: As a poweruser I want to resolve comments so that I can show that the mistakes have been corrected.
[UC-10](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-10),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-11)

### User Management

14. <a name="fr_13"></a>FR-13: As a poweruser I want to log in to the system so that I can edit and comment the proofs.
[UC-14](https://github.com/hanshs/math-proofs/wiki/Use-Cases#use-case-14),
[Tasks](https://github.com/hanshs/math-proofs/issues?q=is%3Aopen+is%3Aissue+label%3AFR-13)

<br>

## Non-functional requirements

* NFR-1: Application should be opened and interactive in 2 seconds 95% of the time.
* NFR-2: LaTeX should be rendered in 1 second at most per proof.
* NFR-3: Application should have 0 CSS mistakes according to [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en).
* NFR-4: JavaScript should be parsed, compiled and executed within 1 second according to [Lighthouse](https://developers.google.com/web/tools/lighthouse). 
* NFR-5: Edits and comments to proofs should be realised within 2 seconds after Executing.
* NFR-6: At most 1 user out of 10 will encounter difficulties when adding a new proof for the first time.
* NFR-7: Performance score should be 90 or above according to [Lighthouse](https://developers.google.com/web/tools/lighthouse).