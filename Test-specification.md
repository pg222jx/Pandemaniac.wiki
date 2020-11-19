# Test specification

## Test plan

This project will be tested using React testing library in collaboration with jest and enzyme.  
Both automated and manual tests will be used for this project.  
Both the automated and the manual test for each case is linked in the form below.  
Snapshot test for every component is accessed in the Tests folder under src in the repository. They are not linked below due to the snapshots tests is testing the UI and is not specifically linked to an requirement.  
To start all the automated tests make sure to clone the repository and write "npm test" in the console. You might have to press 'a' afterwards to run all the tests.


| Requirements  | State | Test ref. | Test kind |
| ------------- |:-----|:--------------|:--------------|
|  Start game  | Done| 1 | [Automated](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/StartGame.test.js), [Manual](Test suit 1) |
|  Player | Done | 2| [Automated](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/Player.test.js), [Manual](Test suit 2)|
|  Science station| Done| 3 |[Automated](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/Stations.test.js), [Manual](Test suit 3)|
|  Infection | Done| 5 | [Manual](Test suit 5) |
|  Remove Infection| Done| 6 | [Manual](Test suit 6)|
|  Turn Card | Done | 7 | [Automated](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/TurnCard.test.js), [Manual](Test suit 7) |
|  Timer | Done | 8 | [Manual](Test suit 8)|
|  Navigation bar| Done| 9 | [Automated](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/Navbar.test.js) |
|  High score | Done | 10 | Automated: [List](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/Highscore.test.js), [Form](https://gitlab.lnu.se/1dv430/student/pg222jx/project/-/blob/master/pandemaniac/src/Tests/HighscoreForm.test.js) |
|  Amount of turns | Done | 11 | [Manual](Test suit 11)|
|  Game over | Done | 12 | [Manual](Test suit 12)|

### What is tested and why
The requirements stated in the table above is tested because each of them is crucial for the game. Without any of them the game would not function. 
 
* Start Game - without it the game would start on entering the website, leaving the player unprepared. 
* Player - without it the player would not be able to move to different positions. 
* Science station - without this the player can never win the game.
* Infection - without it the player could never loose the game.
* Remove infection - without this function the player could never render a science station.
* Turn card - makes sure that everything happens in the right order.
* Timer - without it the risk for multiple players having the same score increases.
* Navigation bar - without it the player can't read the rules.
* High score - if the high score does not work there would be no motivation for playing.
* Amount of turns - adds score to the high score list.


### What is not tested and why
The requirements that are not tested are so because they are not crucial for the functionality of the game.  
Some of them would absolutely benefit from being tested but due to the restriction of time in this project some requirements had to be left untested.

* World map - only a visual and therefore not needed to be tested.
* Position - would qualify for testing but not crucial for game functionality
* Real time - important for the user experience but not crucial for game.
* Logo - only a visual and therefore not needed to be tested.

## Exploratory testing
 Continuous testing towards Chrome and Firefox was done during the construction phase due to windows being the developer's operating system.  
Automated snapshot tests was also created during construction to make sure nothing was changed in important components unconsciously.

## User tests
  
Three user tests was performed in the later stage of this project. 
Due to the Corona outbreak all user tests was conducted by phone call or chat messages.  
Two of them were done with continued dialogue while the third was done alone by the user which provided feedback afterwards.

### User test 1
The user was asked to read the rules and then try to win the game.  

Feedback from user:
* Update rules that the player can only move to  a continent next to its position
* At the end of the game the player cant render last station dude to always spawning virus
* Would be good for the user to get a visual over how many turns the player has used

After this test every feedback from the user was implemented in the project. 

### User test 2
The user was asked to read the rules and then try to win the game. 

Feedback from user:
* Visual feedback to player (not everyone reads the rules before)
* Small navigation bar
* Update rules with information about "Done with turn" button
* Difficult enough
* Engaging and fun

Some changes was made after feedback from this test. The visual feedback already existed in the product backlog but with a low priority. After the feedback that it was hard to remember every rule during the game play it was decided to give it at higher priority and is now a part of the game.  
The user gave the suggestion to have a bigger navigation bar to make it more visible to where the player could read the rules. Even thou the suggestion was good it was decided to leave the navigation bar as it was to not have it take to much part of the visualization of the game. Instead it was added a text under the "Start Game" button to remind the player to read the rules before playing.  
The rules where updated with information about the "Done with turn" button.

### User test 3
The user was asked to play the game without reading the rules.  

Feedback from user:
* The positions of player, virus and station not good in safari web browser
* The card with the button is outside screen in safari
* Everything works in chrome
* Have a bigger difference in position of player, virus and station
* Could play the game without reading rules with the visual feedback
* Engaging and fun

This test was done a little later in the project and due to this the time for changes was at a minimum. Unfortunately there was no time left in the project to change the positions for the safari web browser.  
The positions of player, virus and station was an already known problem and was stated in the product backlog. The priority of the case was at a lower level but was raise one priority level after feedback and was implemented.


## Known bugs

| Bug | State |Description | Priority (5-1)|
| ------------- |:-----|:--------------|:--------------|
|  Safari | Not started | Position of elements in safari is different from other browsers | 5|
|  Responsive design | Started | Not responsive to smaller screens | 4 |
|  UX | Started | Feedback to user on happenings in game | 4 |
|  Buttons | Not started | Not showing which button is active| 3 |
|  DRY | Not started | Going against DRY with TimerConverter function | 2|



