# Sprint backlog

## Iteration 9

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Look over post mortem | Done | 1h | 1h |
| - | Finish test documentation | Done | 4h | 4h |
| - | Look over all test suits | Done | 2h | 2h |
| - | Look over all automated tests | Done | 2h | 1h 30m |
| 16. Timer| Find way to not go against DRY with the timer converter | Not Started | 1h | - |
| - | Record demo | Done | 2h | 2h |
| - | Release project | Not started| 30m | - |


### Analysis of last weeks iteration
Last tutoring session for the project and focus on documentation and finishing the testing.  
I really enjoyed writing the Post Mortem because it made me sit down and evaluate my growth and what I might have done differently if I started a similar project today. 


________________________________________________________________________________________________________________
## Iteration 8

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Tutoring session | Done | 1h | 1h 30m |
| - | Look over security | Done | 2h | 2h |
| - | Write post mortem | Done | 2h | 2h |
| - | Update comments in repo | Done | 1h | 1h |
| - | Start with test documentation | Done | 4h | 3h |
| - | Create snapshot tests. | Done | 2h | 2h |
| 12. High score | Create automated tests for req. | Done | 1h | 2h |
| 6. Remove infection | Create manual tests for req. | Done | 30m | 15m |
| 8. Amount of turns | Create manual tests for req. | Done | 30m | 15m |
| 5. Infection | Create manual tests for req. | Done | 30m | 15m |
| 11. Navigation bar | See over tests. | Done| 1h | 1h |
| 13. Game over  | Create manual tests for req. | Done | 30m | 30m |
| 16. Timer| Find way to not go against DRY with the timer converter | Not Started | 1h | - |
| - | Write sprint log for next week | Done | 30m | 30m |


### Analysis of last weeks iteration
The last functionality of the game was implemented but the focus of this week was conducting user test, implement changes according to the feedback from the user tests and add some quality to the code and program. After the user tests was conducted and the changes made I felt more confident in my program and I sent the URL to friends and family which made the high score list become full within 30 min.  
But the user tests also made me feel disappointed because they showed a few bugs that I knew I didn´t have time to fix - Position of element in the Safari browser and the Responsive design form smaller screens. 


________________________________________________________________________________________________________________

## Iteration 7

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Tutoring session | Done | 1h | 1h |
| - | Add error handling  | Done | 1h | 1h |
| - | Look over security | Started| 2h | 1h |
| - | Conduct user test | Done | 5h | 5h |
| - | Make changes according feedback from user tests | Done | 6h | 6h |
| 12. Highscore | Create automated tests for req. | Done | 1h | 1h 30m |
| 12. Highscore | Fix so Name, turns and time enters firestore on submit | Done | 2h | 1h |
| 12. Highscore | Make sure name, turns and time is shown in highscore list | Done | 1h | 30m |
| 12. Highscore | Make sure only the 10 best highscores is shown | Done | 1h | 1h |
| 16. Timer| Make sure timer shows minutes and seconds | Done | 1h | 20m |
| 16. Timer| Find way to not go against DRY with the timer converter | Not Started | 1h | - |
| 5. Infecton | Create epidemic when a virus tries to render if there is 2 viruses there | Done | 2h | 30m |
| - | Write sprint log for next week |Done | 30m | 30m |


### Analysis of last weeks iteration
Another good week. I focused on implementing tests from the research made the week before. It felt good starting with testing more seriously since I know that it is a week spot for me in this project.  
I also implemented so it logs in the console when the player wins or looses which felt like a huge milestone. 

________________________________________________________________________________________________________________


## Iteration 6

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Tutoring session | Done | 1h | 1h 10m |
| 7. Turn card | Create automated tests for req. | Done | 1h | 1h |
| 7. Turn card | Create manual tests for req. | Done | 30m | 45m |
| 2. Player | Create automated tests for req. | Done | 1h | 1h |
| 2. Player | Create manual tests for req. | Done | 30m | 30m |
| 3. Science station | Create automated tests for req. | Done | 1h | 20m |
| 3. Science station | Create manual tests for req. | Done | 30m | 30m |
| 6. Remove infection | Create automated tests for req. | Not Started | 1h | - |
| 6. Remove infection | Create manual tests for req. | Done | 20m | 15 m |
| 5. Infection | Fix infinite loop in spawnRandomVirus() in Game.jsx | Done | 4h | 4h |
| 13. Game over | Log 'game over' if continent gets infected if 3 viruses is already there | Done | 4h | 3h |
| 3. Science station | Log 'you won' if all stations are rendered and no viruses on page |Done | 1h | 45m |
| 12. Highscore | Create so player can enter Nickname on win | Done | 1h | 2h |
| - | Refactor to more readable code | Done | 5h | 5h |
| - | Write sprint log for next week | Done| 30m | 30m |


### Analysis of last weeks iteration
Last weeks focus was implementing rules to the project. Making sure that everything happens in the right order and that certain things can only happen if the right criteria is met. It was a good week and I managed to take a bit more time researching testing techniques using jest and enzyme.

________________________________________________________________________________________________________________

## Iteration 5

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Tutoring session | Done | 1h | 1h 15m |
| 6. Remove infection | Implement removing virus on click  | Done | 5h | 5h |
| 6. Remove infection | Make sure player can only remove virus when button is clicked  | Done | 1h | 1h |
| 6. Remove infection | Make sure player can only remove virus where player is standing  | Done | 1h 30m | 1h |
| 5. Infection | Make sure virus cant render where a station is | Done| 2h | 2h |
| 5. Infection | Make so another continent is infected when station | Done | 45m | 1h |
| 3. Station | Create so player cant build station unless continent is cured | Done | 2h | 2h |
| - | Research testing by doing testing | Done | 6h | 6h |
| - | Write sprint log for next week | Done| 30m | 30m |


### Analysis of last weeks iteration
The biggest surprise last week was the amount of time it took implement so the system infects one random continent after the player was done with his/her turn. I knew it would take a while but since i already had implemented the random infection of two continents in the beginning of the game I thought it would take less time than it did.  

________________________________________________________________________________________________________________

## Iteration 4

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Tutoring session | Done | 1h | 1h 10m |
| 7. Turn | Merge Turn req. and Card req. in product backlog  | Done | 5m | 5m |
| 7. Turn | Merge Turn component and Card component in code | Done | 1h | 30m |
| 7. Turn | Make sure player can only do two actions each round | Done | 1h | 1h |
| 5. Infection | Set so system infects one random continent after players turn | Done| 5h | 10h |
| 5. Infection | Make sure player cant infect several continents on button click | Done| 2h | 2h |
| 16 Bugs| Fix so an action is not removed when setting station on continent that already has one  | Done |30m | 15m |
| 16 Bugs| Fix so system cant infect same virus if it is already rendered  | Done| 6h | 5h |
| 1. Start game| Test requirement 1  | Started | 30m | 15m |
| - | Research testing | Done | 3h | 3h |


### Analysis of last weeks iteration
Last week was a really good week. I was done with the original tasks after two days and felt motivated and decided to spend a lot of time on the project that week, so I added more tasks to the sprint.  
The core functionality for the requirement Science Station was implemented and I took time to refactor and fixing some bugs in the program.

________________________________________________________________________________________________________________


## Iteration 3

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Tutoring session | Done | 1h | 1h 15m |
| - | Edit rules to remove money option and add to move one more step OR, remove/build | Done | 15m | 30m |
| 3. Science station| Create visual for station | Done | 1h | 45m |
| 3. Science station| Create component to render station | Done | 2h | 2h |
| 3. Science station| Render 6 stations on the right places in beginning of game | Done | 1h| 2h |
| 3. Science station| When click on continent move one station to their continent | Done | 8h | 6h |
| 3. Science station| Make sure station can only be moved when button is clicked | Done | 1h | 1h |
| - | Write sprint log for next week | Done | 30m | 30m |

### Added to this weeks sprint
| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| 3 Science station| Make sure click event only happens when player is at same place |Done| 1h | 30m |
| 7. Turn | Create card | Done | 30m | 30m |
| 7. Turn | Add so player only can move when player button is clicked | Done| 5h | 4h |
| 7. Turn | Fix bug that player can move several times due to async | Done | 30m |15m |
| 17.1 Bugs| Fix bug that player cant change mind on what button to click on turn card | Done | 30m |15m |
| 2. Player| Make sure player can only move to continents next to its position | Done | 2h | 1h 30m |
| - | Change architecture of code and refactoring | Done | 1h | 1h |
| - | Learning testing by doing testing | Done| 4h | 4h |


### Analysis of last weeks iteration
Most of the functionality for the Infection requirement was implemented and all in all felt like a normal week.  
Researched testing with react-testing-library and realised that testing will be something I am going to struggle with in this project. Therefore it is important to try and fit in time for testing during every sprint moving forward.  

______________________________________________________________________________________________________________

## Iteration 2

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| 1. StartGame | Create event from startgame to player to randomize spawning | Done|  1h |  1h |
| 2. Turn| Move player when clicking on continent | Done |  30m | 15m |
| 3. Infection | Create a visual of the infection | Done|  2h 30m |  2h |
| 3. Infection | Create infection component that infects a random continent | Done|  4h |  3h |
| 3. Infection | Make sure two continents get infected when game is started | Done|  3h | 6h |
| 3. Infection | Create event between Virus.jsx and StarGame.jsx |  Done |  3h | 1h |
| 6. Rules| Start testing navbarcomponent | Started | 5h | 45m |
| - | Research testing | Done | 1h | 1h |
| - | Write Sprint backlog |  Done |   30m | 15m |


### Analysis of last weeks iteration
Last week started of slow. I started with exploring how to set up the security rules from firestore but realised after a while that it was to early. The motivation and inspiration was next to none last week so it was decided after a couple of days to focus on other things and start again this week.
___________________________________________________________________________________________________

## Iteration 1

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Set up firestore security rules |  Started | 2h | 15m |
| - | Reasearch React |  Done | 2h |  2h |
| - | Randomize spawning place for player |  Not Started |  1h 30m |   - |
| 5. Timer| Create timer component  |  Done |  45m | 1h |
| 5. Timer | Create event between StartGame and Timer component  |  Done |  2h |  2h |
| 5. Timer | Print timer in timer component to page  |  Done |  45m | 30m |
| 3. Infection | Create a visual of the infection to be spawn on the randomized continent |  Not Started |  1h |   - |
| 3. Infection | Create infection component that infects a random continent |  Not Started |  2h |   - |
| 2. Turn | Set position of player different when page is zoomed |  Done |  4h |  4h |
| - | Write Sprint backlog | Done|   30m |  30m |


### Analysis of last weeks iteration
In the beginning if the week most of the time was spent researching the chosen frameworks.  
I then started to create the site so it visually matched my drawn prototype. I felt like I got a lot of work done and are very happy with last weeks progress.

________________________________________________________________________________________________________

### Iteration 0

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Finnish estimate risks | Done | 45m | 15m |
| - | Reasearch React |  Done|   3h |  3h |
| - | Reasearch firabase | Done |   3h |  3h 30m |
| - | Stucture the site |  Done |   2h |   2h |
| - | Stucture code | Done |   3h | 2h |
| - | Set up firebase account |  Done |   1h |  30m |
| 1. High scores | Create click event to show dropdown menu | Done |   1h |  1h |
| 3. Timer | Create timer  | Done |   15m |  15m |
| 6. Rules | Create click event to show dropdown menu |  Done |   15m |  5m |
| 6. Rules | Write rules to menu |  Done |   30m |  30m |
| 7. Controls | Create click event to show dropdown menu | Done |   15m |  5m |
| 8. World map | Create world map |  Done |   1h 30m |  1h |
| 8. World map | Make map clickable |  Done |   1h |  1h |
| 8. World map | Create event for continents |  Done |   1h | 45m |
| 9. Card | Create a card to show what the player can do each turn | Done |   30m |  30m |
| - | Setting project in production | Done |   2h | 5h |
| - | Write Sprint backlog |  Done|   30m |  15m |

### Analysis of last weeks iteration
First week of the project was mostly spent on creating documentation for the chosen project.  
It was also decided that the focus of the project would be on the client side and the frameworks for frontend and backend was decided accordingly.

________________________________________________________________________________________________________________

# Sprint backlog -1

| Requirements  | Task          | State | Estimated time | Actual time |
| ------------- |:-------------|:-----|:--------------|:-----------|
| - | Decide frontend framework|    Done |    2h |    2h |
| - | Decide backend framework |    Done |    3h |    3h |
| - | Vision- Write problems/background| Done | 30m | 30m |
| - | Vision- Write techniques |   Done |   5m |   5m |
| - | Write Sprint backlog |   Done |   15m |   30m |
| - | Complete vision| Done |    2h | 2h |
| - | Write product backlog| Done | 2h | 2h |
| - | Estimate risks | Done | 2h | 2h |



