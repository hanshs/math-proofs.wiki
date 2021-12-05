Here we demonstrate how we performed verification on a few different non-functional requirements. We decided not to use stress-testing as the application is meant for a very small group of users and it is unlikely, that there will be a large amount of concurrent users of our application at any point.

### NFR-3: Application should have 0 CSS mistakes according to CSS Validator.

The W3C CSS Validation Service was used to validate the CSS of the application. The [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en) was used and it returned a successful result with 0 errors found.

![CSS validator](https://lh3.googleusercontent.com/CqyhVuNLlaHvzMV_4xY5ApSZTH-1VIMMAjSu5_AL4DfmOIwwTP_Gkt_8Rkb1kIORlKrcI2RfK8Kisw=w1920-h1032)

### NFR-4: JavaScript should be parsed, compiled and executed within 1 second according to [Lighthouse](https://developers.google.com/web/tools/lighthouse).

Lighthouse was used to test the performance and speed of our application. The results returned from the Lighthouse tools were positive - as seen from the figure below, the whole page was parsed and interactive in less than 0.5 seconds.

![Lighthouse](https://lh5.googleusercontent.com/YQcY4Fipma4kweSA_99bp-jro1cQS-gYFAAKFypj09lSuAxQ0wBBOJNBsDb_3WrWZyevitftQ5LHLA=w1920-h1089-rw)

### NFR-7: Performance score should be 90 or above according to [Lighthouse](https://developers.google.com/web/tools/lighthouse).

Lighthouse was used to test the performance and speed of our application. As can be seen on the figure above, the application scored 100 on the performance score.

### NFR-6: At most 1 user out of 10 will encounter difficulties when adding a new proof for the first time.

For this requirement, usability tests were conducted using 5 volunteers. The volunteers were provided with a simple proof, which they could try to replicate in our system (_If n is an even integer, then n^2 is even_), but were given no other instructions in advance. The volunteers were monitored and conclusions were made.

**Volunteer A**
* **Usage time**: 7 minutes
* **Notes**: Volunteer A was a person with limited experience in mathematics. They did not know about LaTeX in general and also were not aware of the possibility of using it in our application. Despite the lack of experience, they managed to write down the given proof in a short time, although using regular formatting (without using LaTeX at all). They wrote the proof using three steps, did not use proof statements.

**Volunteer B**
* **Usage time**: 10 minutes
* **Notes**: Volunteer B was a meticulous user, who clicked on all the buttons and checked multiple proofs before starting. Thanks to that, they realized that LaTeX syntax could be used. Volunteer B used both statements and proof steps in their proof representation. They also complained, that the proof creation is not very intuitive. Despite that, they managed to write down the proof in 10 minutes, using also LaTeX support.

**Volunteer C**
* **Usage time**: 6 minutes
* **Notes**: Volunteer C started writing the proof right away. Volunteer C actually commented midway through, that it would be nice if some mathematical formatting tool was supported, which lead us to telling them about LaTeX support. With some frustration, they reformatted the mathematical parts of the proof, but in general they managed to write down the proof in very short time and with no further hiccups.

**Volunteer D**
* **Usage time**: 12 minutes
* **Notes**: Volunteer D also started by looking at other proofs. Despite having never used LaTeX before, they asked about the "pretty" formatting used in other proofs and with short intro they soon started writing their first LaTeX proof. :) Volunteer D was pretty excited with the LaTeX support and the proof creation in general, although they were struggling to understand the difference between proof step and proof statement. In the end, they created a proof with some unnecessary statements, but seemed to have a positive experience in general.

**Volunteer E**
* **Usage time**: 8 minutes
* **Notes**: Volunteer E had also never used LaTeX syntax before. They seemed to be more interested in the user interface and design, rather than the functionality itself. They pointed out, that the proof preview was a very nice touch. Volunteer E also made some remarks about design - for example, they pointed out that the size of the inputs should be dynamic, so it's still readable, when there's more text within. They also pointed to some inconsistencies with the color scheme and made some remarks about the layout. They wrote down the proof in short time (without using LaTeX) and spent most of the time on exploring different options (proof steps, statements and substeps).

**Conclusion:**
* The major issue seemed to be that the users didn't realize, that LaTeX syntax was an option (Task [#60](https://github.com/hanshs/math-proofs/issues/60) was created to address this issue)
* While the creation confused some of the users, it also received compliments.
* The design of proof creation could be improved (bigger text fields, more consistent color scheme)
* The difference between proof steps and statements seemed to be confusing for some users. This might be due to the inexperience of the volunteers in the given field (as the application will be used by people who are deeply connected with the field of mathematics).