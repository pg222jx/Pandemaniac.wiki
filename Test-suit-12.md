# Test suit 12

## Test case 12.1
Requirement: Game over  
Scenario: The player lost the game   
Precondition: The "Start Game" button is clicked.  

### Test steps
* Click on the "Move player" button and then click on a continent next to the players position.
* The system writes out "Player moved to {the clicked continent}"
* Repeat above steps 13 times or until a yellow square is shown.

Expected: A square with the text  
"Game Over!  

A fourth virus spawned in {a continent}  
Try again?"
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.

## Test case 12.2
Requirement: Game over
Scenario: The player wants to play the game again after loosing.  
Precondition: The player has lost the game.

### Test steps
* Click on the "Try again?" button.

Expected: The window will reload and the "Start Game" button will show.
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.