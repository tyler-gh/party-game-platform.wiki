## 1. Introduction

The purpose of this document is to outline the organization's plans to test the Party Game Platform product. The specifications will describe how the test plan will cover every feature that is outlined in the [[ Requirements Document ]].

## 2. Overview

Our test and code quality plan includes 3 main parts:

1. Integration testing
2. Unit testing
3. System testing. 

Each of these will be automatic tests. When these tests are up and running, they will be required to run before pull requests in our source repository are accepted. This will help to ensure that our platform has the ability to be easily updated and prevent the introduced changes from both creating issues and causing software regressions.

#### 2.1 Integration Testing

The first category of tests we will build are the integration tests. These tests will be done with a black box style of testing. All or at least a majority of these tests will be done by members of the testing team on code that they did not write. The focus of these tests will be to verify that our application is following the functional requirements specified in the requirements document. This will allow for smoother integration of separate parts.

#### 2.2 Unit Testing

The second category of tests we will build are the unit tests. These tests will be done with a white box style of testing. These tests will be done by those who wrote the code with support of members of the testing team. We will emphasis that the unit tests built will focus first on methods that integrate with other parts of the code, known tricky areas, and any key module.

#### 2.3 System Testing

The third category of tests we will build are the system tests. These tests will be done with a black box style of testing. These tests will be done by the testing team. They will run full game scenarios from the creating and joining phases, to the game play, and to the termination of the game. These tests will give us assurance that our system should be working after changes without having to play through multiple games manually.

## 3. Implementation

Below is our current integration testing documentation. As we complete tests, the testing team will update them when they begin to successfully pass. As new tests are needed, discussed, or created, they will be added to the data below.

Test ID| Requirement ID|Prior State|Current Page / Object|Input|Expected Results
:-----------|:-----------|:----------------|:----------|:--------------------|:----|:---------------
1|[F.A.1](Requirements-Document#5111-accessing-the-service---fa) |(Idle)|None|Given correct URL in browser|Go to the home page
2|[F.A.2](Requirements-Document#5111-accessing-the-service---fa)|Run test 1|Home page|On load|Home page presents available games choices
3|[F.A.3](Requirements-Document#5111-accessing-the-service---fa)|Run test 2|Home page|On click of a presented game|Go to the selected game screen
4|[F.A.2](Requirements-Document#5111-accessing-the-service---fa) |Run test 3|Selected game screen|On load|Shows description of selected game
5|[F.A.4](Requirements-Document#5111-accessing-the-service---fa)|Run test 4|Selected game screen|On click of the cancel button|Return to home page
6|[F.A.5](Requirements-Document#5111-accessing-the-service---fa), [F.C.1](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 4|Selected game screen|On click of the create game button|Go to create game screen
7|[F.A.5](Requirements-Document#5111-accessing-the-service---fa), [F.C.6](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 4|Selected game screen|On click of the join game button|Go to join game screen
8|[F.C.1](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 6|Create game screen|On load|Go to waiting game page
9 |[F.C.1](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 6 |Create game screen|(test 8 continued : on load)|User joins the game associated with join code given, as the main display
10|[F.C.2](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 6 or test 34 |Waiting screen|On load|Game code is visible on screen
**Test ID**|**Requirement ID**|**Prior State**|**Current Page / Object**|**Input**|**Expected Results**
11|[F.C.2](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 6 or test 34 |Waiting screen|(test 10 continued : on load)|Code given on waiting screen is a valid join code
12|[F.C.3](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 6 or test 34 |Waiting screen|(test 10 continued : on load)|All current users are visible with their color and name
13|[F.C.3](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 10|Waiting screen|A new user joins the game|New user and past users are visible with their color and name (or worded) all current users are visible with their color and name
14|[F.C.3](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 10|Waiting screen|A user leaves the game|The user who left is removed and all past users are visible with their color and name (or worded) all current users are visible with their color and name
15|[F.C.4](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 10|Waiting screen|On click of the leave game button|The user who left is removed from the game, and the user who clicked leave game is returned to the home page
16|[F.C.5](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 10|Waiting screen|On click of the start game button|The start game count down begins
17|[F.C.5](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 10|Waiting screen|When the game has less than the minimum users|The start game button is disabled
18|[F.C.5](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 10|Waiting screen|When the game has above than or equal to the minimum users|The start game button is enabled
19 |[F.C.14](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 16|Start game count down|Start game count down finishes|For all players + main display: goto the in-game screen
20 |[F.C.12](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 16|Start game count down|During the start game count down|The cancel start game button is visible
**Test ID**|**Requirement ID**|**Prior State**|**Current Page / Object**|**Input**|**Expected Results**
21 |[F.C.13](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 16|Start game count down|During the start game count down and the cancel start game button is clicked by any user|The countdown timer is stopped, and the start game button is visible
22 |[F.C.12](Requirements-Document#5112-creating-and-joining-a-game---fc), [F.C.4](Requirements-Document#5112-creating-and-joining-a-game---fc) |Run test 16|Start game count down|During the start game count down|The leave game button is disabled
23|[F.C.7](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 4|Join game screen (1st)|On load|An input for game code is visible
24|[F.C.8](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 23|Join game screen (1st)|On click of the submit button and the game code is invalid|User is notified that the game code is invalid
25|[F.C.9](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 23|Join game screen (1st)|On click of the submit button and the game code is valid and game is joinable|Go to the join game (2nd) screen
26|[F.P.3](Requirements-Document#5113-playing-a-game---fp)|Run test 23|Join game screen (1st)|On click of the submit button and the game code is valid and client contains cookies for current game (rejoining)|Go to game play screen
27|[F.P.3](Requirements-Document#5113-playing-a-game---fp)|Run test 23|Join game screen (1st)|On click of the submit button and the game code is valid and game has max amount of players|User is notified that the game is full
28|[F.C.9](Requirements-Document#5112-creating-and-joining-a-game---fc), [F.C.14](Requirements-Document#5112-creating-and-joining-a-game---fc) |Run test 23|Join game screen (1st)|On click of the submit button and the game code is valid and game has already begun|User is notified that the game has already started
29|[None]|Run test 23|Join game screen (1st)|On click of the cancel button |Return to selected game screen
30 |[F.C.9](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 25|Join game screen (2nd)|On load|An input for username and color is visible
**Test ID**|**Requirement ID**|**Prior State**|**Current Page / Object**|**Input**|**Expected Results**
31 |[F.C.9](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 30|Join game screen (2nd)|On click of the join button and the username is blank|User is notified that they must choose a name
32 |[F.C.9](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 30|Join game screen (2nd)|On click of the join button and the username is not blank and the color is not yet selected|User is notified that they must choose a color
33 |[F.C.10](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 30|Join game screen (2nd)|On click of the join button and both a username is entered (not blank) and the color is selected and the username is not unique to the game|User is notified that the name is already taken
34 |[F.C.11](Requirements-Document#5112-creating-and-joining-a-game---fc)|Run test 30|Join game screen (2nd)|On click of the join button and both a username is entered (not blank) and the color is selected and the username is unique to the game|The user joins the game and goes to the waiting room screen
35|[None]|Run test 30|Join game screen (2nd)|On click of the cancel button|Return to selected game screen
36|[F.P.1](Requirements-Document#5113-playing-a-game---fp)|Run test 19|Game screen|On load|Game keeps connection open with all players until the game finished
37|[F.P.4](Requirements-Document#5113-playing-a-game---fp)|Run test 19|Game screen|(test 36 continued : on load)|Game code for current game should stay visible on main display
38|[F.P.3](Requirements-Document#5113-playing-a-game---fp)|Run test 36|Game screen|On client disconnect|Game continues through normal flow without getting stuck
39|[F.P.3](Requirements-Document#5113-playing-a-game---fp)|Run test 37|Game screen|On reload|Client retrieves past actions from server and updates the local game state to be the same as a client who never needed to reload
40|[F.P.7](Requirements-Document#5113-playing-a-game---fp)|Run test 36|Game screen|On game completion|The restart game button and end game button should be visible
**Test ID**|**Requirement ID**|**Prior State**|**Current Page / Object**|**Input**|**Expected Results**
41|[F.P.9](Requirements-Document#5113-playing-a-game---fp)|Run test 40|Game screen|On click of restart game button|A new game is loaded on all devices with all the current players
42|[F.P.8](Requirements-Document#5113-playing-a-game---fp)|Run test 40|Game screen|On click of end game button|All clients are returned to home page and the game associated with current join code is closed
43|[B.A.1](Requirements-Document#5121-application-server---ba) |(Idle)|Server|Given the correct URL|Serve the home page
44|[B.A.2](Requirements-Document#5121-application-server---ba)|(Idle)|Server|Calling the API get all available game types|Return a list of all available game types with correct meta data to show on the client
45|[B.A.3](Requirements-Document#5121-application-server---ba)|(Idle)|Server|Calling the API get game data with a valid game type|Return a necessary data the client would need to render and play the game
46|[B.A.3](Requirements-Document#5121-application-server---ba)|(Idle)|Server|Calling the API get game data with an invalid game type|An error notifying the client that the game type supplied is not known
47|[B.A.4](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 or test 51|User-type: main display|Calling the API create game with a valid game type|A connectable game is created on the server and a join code is created
48|[B.A.4](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 or test 51|User-type: main display|(test 47 continued : on calling the API create game with a valid game type )|The client calling create game is placed in the game as the master client
49|[B.A.4](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 or test 51|User-type: main display|(test 47 continued : on calling the API create game with a valid game type )|A client calls disconnect on any past connections it may have had
50|[B.A.4](Requirements-Document#5121-application-server---ba)|(Idle)|User-type: main display|Calling the API create game with an invalid game type|An error notifying the client that the game type supplied is not known
**Test ID**|**Requirement ID**|**Prior State**|**Current Page / Object**|**Input**|**Expected Results**
51|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 or test 51|User-type: normal client|Calling the API join game with a valid game code, where the game is not full, a color, and a unique username|The user is added to the game and is notified
52|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 or test 51|User-type: normal client|(test 51 continued : on calling the API join game with a valid data )|Client calls disconnect on any past connections it may have had
53|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 on a separate thread|User-type: normal client|Calling the API join game with an invalid game code|An error notifying the client that there is no game associated with that game code
54|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 on a separate thread|User-type: normal client|Calling the API join game with a valid game code, where the game is full|An error notifying the client that the game is full
55|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 on a separate thread|User-type: normal client|Calling the API join game with a valid game code, where the game is not full, and not a unique username|An error notifying the client that the username is not unique
56|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 on a separate thread|User-type: normal client|Calling the API join game with a valid game code, where the game is not full, and no username or a blank username|An error notifying the client that they need to choose a username
57|[B.A.5](Requirements-Document#5121-application-server---ba)|(Idle) or run test 47 on a separate thread|User-type: normal client|Calling the API join game with a valid game code, where the game is not full, not |An error notifying the client that they need to choose a color
58|[B.H.1](Requirements-Document#5122-hosting-games---bh)|Test 49|User-type: normal client|Calling the API send action with a valid with action data, and where it is set to propagate globally|Each client will receive the action message, including the action data, action number, and where it originated
59|[B.H.3](Requirements-Document#5122-hosting-games---bh)|Test 49|User-type: normal client|(test 58 continued : API send action propagate globally)|The action message will be inserted into the database
60|[B.H.1](Requirements-Document#5122-hosting-games---bh) |Test 49|User-type: normal client|Calling the API send action with a valid with action data, and where it is set to propagate privately|Each client will receive the action message, where the action data will be blank except to those the message was directed, it will include the action number, and where it originated
**Test ID**|**Requirement ID**|**Prior State**|**Current Page / Object**|**Input**|**Expected Results**
61|[B.H.3](Requirements-Document#5122-hosting-games---bh)|Test 49|User-type: normal client|(test 60 continued : API send action propagate privately|The action message will be inserted into the database
62|[B.H.2](Requirements-Document#5122-hosting-games---bh)|Test 47|User-type: main display|Calling the API restart game, where the sender is a master client|Notify each client that the game has restarted and reload the game
63|[B.H.2](Requirements-Document#5122-hosting-games---bh)|Test 47|User-type: main display|(test 62 continued : API restart game, where the sender is a master client)|Reset the servers state to mimic a state of a new game just starting
64|[B.H.2](Requirements-Document#5122-hosting-games---bh)|Test 47|User-type: main display|(test 62 continued : API restart game, where the sender is a master client)|Delete the action data about the game from the database
65|[B.H.2](Requirements-Document#5122-hosting-games---bh)|Test 47|User-type: main display|Calling the API terminate game, where the sender is a master client|Notify each client that the game has ended and to return to the home page.
66|[B.H.2](Requirements-Document#5122-hosting-games---bh)|Test 47|User-type: main display|(test 65 continued :calling the API terminate game, where the sender is a master client)|Remove anything associated with that game from the server
67|[B.H.2](Requirements-Document#5122-hosting-games---bh)|Test 47|User-type: main display|(test 65 continued :calling the API terminate game, where the sender is a master client)|Delete data about the game from the database
68|[B.H.2](Requirements-Document#5122-hosting-games---bh)|(Idle)|Server|On the calling of the internal clean up function|Run terminate game, for any game that an action hasn’t occurred for 30 minutes
69|[B.H.3](Requirements-Document#5122-hosting-games---bh)|Test 49|User-type: normal client|Calling the API sync actions, with a starting action number, and a game code|Return a list of actions to the user, starting with the action number provided
70|[B.A.4](Requirements-Document#5121-application-server---ba), [B.A.5](Requirements-Document#5121-application-server---ba)|Test 47|User-type: main display|Disconnect is called for a master client|Run terminate game for the game of the client