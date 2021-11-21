# Group: Interactive timeline for the Department of Scandinavian Studies

## Installation test

#### From installation wizard:
The installation wizard is very nice, the .exe can be opened afterwards from the installed directory. Everything worked as supposed to.

#### From source code:
((TODO))
Setting up Maven is a challenge

## Code review

## Acceptance test
Acceptance tests are based on the [release notes](https://github.com/krlkngro/interactive-timeline/wiki/Release-notes-(3rd-iteration)) of iteration 3.

### Events tab (Sündmused)
#### Functionalities
* It is possible to add new events.
* Editing the content of the event works well:
    * It is possible to choose between a paragraph and different types of headings (1–6).
    * Users can edit the font size, make it bold, underline it, strike it through and insert horizontal rules.
    * It is also possible to align the text (left, middle, right, justify), add indentations, bulleted and numbered lists.
    * Users can add pictures to the event.
    * Changing the picture size works when the program is in fullscreen.
* Adding a label to the event works.
* Giving an order number for the event works well - the events are displayed in the order they are marked.
* Users can cancel adding a new event.
* Users can save a new event to the timeline.

#### Bugs and improvements
* Changing the picture size did not work when the program was not fullscreen. When not in fullscreen:
    * Sometimes the button for resizing did not appear at all.
    * Sometimes the button did appear, but dragging it did nothing.
    * Sometimes after deleting the added picture, the resize button still stays there.
    * But this bug was mentioned in the release notes for iteration 3.
* When the cursor is left for the first character of the text as shown in the image below, when pushing the left arrow, the tab switches to Settings (Sätted).

![](https://user-images.githubusercontent.com/56925759/142757670-b00354b1-c495-4ff1-b162-a9e2fd1ced53.JPG)

### Settings tab (Sätted)
#### Functionalities

#### Bugs and improvements