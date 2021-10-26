## 8.09

* Duration: 45 minutes
* Attendees: client, Hans, Helen, Sander, Norman
* The client described in more detail what is is expected from the software:
  * The software should be modular
  * The dependencies within a single proof and between different proofs are important
  * How the proofs should be stored? Either in the repository or a database - not clear yet.
* It was agreed with the client that he will provide an example of a proof where dependencies between proof steps are brought out.

## 15.09

* Duration: 30 minutes
* Attendees: client, Hans, Norman
* Initial version of the software was presented to the client (with proofs stored in the repository)
* Discussion about how the proofs could be better structured.
* What types of user roles should there be? 
  * If proofs are stored in the repository, then all users should have the same role.
  * If proofs are stored in a database, at least two user roles should be present, and not all users should have access to make changes to all proofs
* Going through the initial list of functional requirements, clarifications and additions were made to those.

## 26.10

* Duration: 60 minutes
* Attendees: client, Hans, Sander, Norman
* Discussion of what has been done so far and what should be changed about it:
    * Renaming: argument -> proofstep, proof -> theorem (with proof)
        * A theorem in itself is similar to a proofstep
    * The fields detailed, conclusion and assumption are not needed, they should be replaced with a field called claim
    * One argument must not be used in several proofs, but referring to arguments must still be possible
    * Proofsteps (statements) are similar to proofs, but they are valid only inside the proof
    * Proofsteps can contain proofsteps
    * Proofsteps can be claims (with proofsteps), definitions (without proofsteps) or explanation (without proofsteps, no formal relevance for the proof); they need to be marked differently inside the proof (for example, with different colors)
* Referencing:
    * Formal - referencing to an earlier statement in the same proof. 
    * Informal - referencing to another proof or a statement in another proof or to a later statement in the same proof (it has no logical effect on the proof's validity)
    * (Example: By step #<step_id> ... -> this should be converted to the correct id when storing, choosing the id might be done by a "copy id" functionality)
* Next meeting time will be scheduled after iteration 3