# Test suit 3


## Test case 3.1
Requirement: Science station  
Scenario: The science centre is rendered only if player is in same position.  
Precondition: The "Start Game" button is clicked and the player stands on a continent with no virus.

### Test steps
* Click the "Build Science centre" button, then click on a continent that is <ins>not</ins> the same as the players position.
* The system will not do anything.
* Click on the same continent as the player stands on. 

Expected: A science centre will be rendered on the clicked continent and the text "You built a science centre in {the clicked continent}. It costs 2 actions." will appear on the screen.

It cost 2 actions.
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.

## Test case 3.2
Requirement: Science station  
Scenario: The science centre is only rendered if there is no virus on the continent.  
Precondition: The "Start Game" button is clicked and the player stands on a continent with one virus.

### Test steps
* Click the "Build Science centre" button, then click on a continent that the player stands on.
* The system will not do anything.
* Click on the "Remove Virus" button and then click on the virus in the continent the player stands on.
* The system removes the clicked virus.
*  Click the "Done with Turn" button. Click the "Build Science centre" button, then click on the continent that the player stands on.

Expected: A science centre will be rendered on the clicked continent and the text "You built a science centre in {the clicked continent}. It costs 2 actions." will appear on the screen.
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.
