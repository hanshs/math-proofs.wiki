Demonstrate how you performed verification on at least two different non-functional requirements.

### NFR-3: Application should have 0 CSS mistakes according to CSS Validator.

The W3C CSS Validation Service was used to validate the CSS of the application. The [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en) was used and it returned a successful result with 0 errors found.

![CSS validator](https://lh3.googleusercontent.com/CqyhVuNLlaHvzMV_4xY5ApSZTH-1VIMMAjSu5_AL4DfmOIwwTP_Gkt_8Rkb1kIORlKrcI2RfK8Kisw=w1920-h1032)

### NFR-4: JavaScript should be parsed, compiled and executed within 1 second according to [Lighthouse](https://developers.google.com/web/tools/lighthouse).

Lighthouse was used to test the performance and speed of our application. The results returned from the Lighthouse tools were positive - as seen from the figure below, the whole page was parsed an interactive in less than 0.5 seconds.

![Lighthouse](https://lh5.googleusercontent.com/YQcY4Fipma4kweSA_99bp-jro1cQS-gYFAAKFypj09lSuAxQ0wBBOJNBsDb_3WrWZyevitftQ5LHLA=w1920-h1089-rw)

### NFR-7: Performance score should be 90 or above according to [Lighthouse](https://developers.google.com/web/tools/lighthouse).

Lighthouse was used to test the performance and speed of our application. As can be seen on the figure above, the application scored 100 on the performance score.