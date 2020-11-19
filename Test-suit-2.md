# Test suit 2

## Test case 2.1
Requirement: Player  
Scenario: The player can only move to a continent next to its position.  
Precondition: The "Start Game" button is clicked.

### Test steps
* Click the "Move one step" button, then click on a continent that is <ins>not</ins> next to the players position.
* The system will provide a text - "Player can only move to an adjacent continent."
* Click the "Move one step" button, then click on a continent <ins>that is</ins> next to the players position.

Expected: The player will be moved to the clicked continent.  
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected and the system provides the text - "Player moved to {the clicked continent}"