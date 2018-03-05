# Top Down Shooter Testing Plan and Spec
## Introduction
This document defines the testing plan and specification for the top down shooter project. This will serve as a guide to ensure high quality in our project.

## QA Strategies

### Validation
The first way we will assure quality is through a validation of our requirements document. Developers will need to frequently consult the document to ensure the code they are writing follows the requirements laid out in the beginning of the project. The project manager will make sure the requirements document is accurate and up-to-date. If a developer finds ambiguity or challenges with following the requirements doc they will consult with the chief architect and project manager and a revision will be made to said document.

### Code Reviews
Each code contribution to the project will have to be merged in via a pull request. The chief architect will look over and verify each pull request before merging them in. If needed, the chief architect will request additional changes from the authoring developer before merging it in. Developers will wait until the feature/bug they are working on is stable* before submitting a pull request for review. 

*stable does not mean finished but in a workable state without major known bugs.

### User Testing
Since we are developing a game, the main strategy for ensuring quality will be user testing. The project manager is primarily responsible for this user testing, however, developers should be actively building and testing their code as they work.

The project manager (and others as time permits) will test and play the game, making sure everything is functioning as expected. If a bug is found, a corresponding github issue will be opened, assigned to the developers responsible for that part of the game. When the developer fixes the issue they will indicate so in the issue and the project manager will verify the fix.

Special care will be taken by the project manager to test edge cases (see the testing specification for more detail).

#### Third-Party User Testing

In addition to doing internal user testing, we'll have friends and family play the game (once it's in a playable state). We'll watch as they play and take notes of things the user struggles with/misses. After they've played for a little while, we'll ask them questions about their experience. The questions may include:
* Was it fun? 
* What should we add to make it better?
* What should we remove?
* Did anything feel awkward?

### Unit Testing
As needed, we will do some unit testing using unity's test runner. Since we're making a game, the unit tests will be more to verify that our math is correct rather than to verify that our program functions. We may add tests for a character taking damage, calculate the amount of ammo a character has, detecting collisions, etc. 

## Test Specification
Flow
* Main menu opens correctly,
* Controls navigate the options correctly
* Can exit game
* Can start new game

Character
* Can move in all directions
* Cannot move through walls, especially corners
* Cannot move through obstacles
* Character does not get stuck on walls/obstacles/enemies
* Can aim in all directions
* Bullets/weapons do not pass through obstacles
* Character takes damage from enemies
* Character dies (and respawns) when hitting 0 health

Enemies
* Enemies take damage from character bullets
* Enemies have health and die when health reaches 0
* Enemies attempt to damage character

Levels
* Level has start and end
* Getting to end of level proceeds to next level
* Getting to end of level shows a “finished game” screen
* Levels have obstacles that hinder movement of character but don’t prevent completion of level
