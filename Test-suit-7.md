# Test suit 7

## Test case 7.1
Requirement: Turn Card   
Scenario: Nothing will happen on click on continent or viruses.  
Precondition: The "Start Game" button is clicked.

### Test steps
* Click on North America.
* The system will not do anything.
* Click on South America.
* The system will not do anything.
* Click on Europe.
* The system will not do anything.
* Click on Africa.
* The system will not do anything.
* Click on Asia.
* The system will not do anything.
* Click on Australia.
* The system will not do anything.

Expected: The system dosen't move anything on either click event. 
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.


## Test case 7.2
Requirement: Turn Card   
Scenario: The player will only move when button is clicked.  
Precondition: The "Start Game" button is clicked.

### Test steps
* Click on a continent that is next to the continent the player stands on.
* The system will not do anything.
* Click the "Move one step" button, then click on a continent that is next to the continent the player stands on.

Expected: The player will be moved to the clicked continent.  
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.



## Test case 7.3
Requirement: Turn Card   
Scenario: The science centre will only be rendered when button is clicked.  
Precondition: The "Start Game" button is clicked and the player stands on a continent not infected with a virus.

### Test steps
* Click on the same continent the player stands on.
* The system will not do anything.
* Click the "Build a science centre" button, then click on a the same continent the player stands on.

Expected: A science centre will be rendered on the clicked continent.  
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.




## Test case 7.4
Requirement: Turn Card   
Scenario: The system will only remove infection when button is clicked.  
Precondition: The "Start Game" button is clicked and the player stands on a continent infected with at least one virus.

### Test steps
* Click on a virus that is rendered on the same continent the player stands on.
* The system will not do anything.
* Click the "Remove infection" button, then click on a virus that is rendered on the same continent the player stands on.

Expected: The clicked virus will no longer be visible.  
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.

## Test case 7.5
Requirement: Turn Card   
Scenario: The "Done with turn" button resets the actions left to 2 after two actions is done.  
Precondition: The "Start Game" button is clicked.

### Test steps
* Click on the "Done with turn" button.
* The system will not do anything.
* Click on the "Move one step" button, then click on a continent next to the continent the player stands on.
* The system increments the actions left to 1.
* Click the "Done with turn" button.
* The system will not do anything.
* Click on the "Move one step" button, then click on a continent next to the continent the player stands on.
* The system increments the actions left to 0.
* Click the "Done with turn" button.

Expected: The actions left is reset to 2.
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.


## Test case 7.6
Requirement: Turn Card   
Scenario: The "Done with turn" button resets the actions left to 0 after rendering science station.  
Precondition: The "Start Game" button is clicked and the player stands in a continent with no viruses.  

### Test steps
* Click on the "Build science centre" button, then click on the continent the player stands on.
* The system increments the actions left to 0.

Expected: The actions left increments from 2 to 0.
  
[x] Success  
[ ] Failure  

Comment: The system reacted as expected.



