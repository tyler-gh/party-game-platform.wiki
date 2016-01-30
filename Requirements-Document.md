# Sections
1. [Introduction](Requirements Document#1-introduction)
2. [Organization Requirements](Requirements Document#2-organization-requirements)
3. [General Description](Requirements Document#3-general-description)
4. [User Requirements](Requirements Document#4-user-requirements)
5. [Specific Requirements](Requirements Document#5-specific-requirements)
6. [Appendix](Requirements Document#6-appendix)

# 1. Introduction

### 1.1 Purpose
 
The purpose behind this Requirements Document is provide a succinct specification of the Party Game Platform project, summary of expected features, desired user experience. It aims to provide the documentation to convey all necessary information for building and implementing the project to completion. Many parts of this document, particularly the section headings and overall layout, are based on the concepts and specifications given in the IEEE guide for software requirements specifications. [1]

The intended audience for this document is:
* Developers who will be designing and implementing the project
* Stakeholders who have a vest interested in the success of the project

### 1.2 Scope

This project will result in a web application called the Party Game Platform. The application will provide a web accessible platform for playing games designed for a casual setting that are interacted with via mobile devices. By utilizing a common device that a most Americans have access to, the platform can provide accessible, easily used entertainment in a variety of locations and scenarios. [2]

While it may be used across multiple locations, the intended use of the application is with multiple individuals playing in the same location to allow for a social element of entertainment. 

### 1.3 Overview

The remainder of this document is split into sections that detail various aspects of the project. The Organization Requirements outline the aims of the development group in regards to the project. The General Description provides a high level description of the factors that affect the product. The User Requirements outlines the product from a user's perspective. The Specific Requirements layout the functional and nonfunctional requirements for the product in detail. Finally, the Appendix contains supplementary information needed for this document.

[Back to the top](Requirements Document#sections)

# 2. Organization Requirements

### 2.1 Minimum Viable Product

The Minimum Viable Product (MVP) will consist of a working version of the server platform as well as one functioning game. To provide further expectations for our MVP, each of those components will have the following requirements:
* Server Platform
  * Be accessible from a public URL or IP address
  * Accept connections from any device with a modern Web browser
    * Modern browser, meaning capable of handling HTML5, CSS3, and ES5 [3]
  * Host a working game
* Functioning Game
  * Allow a user to connect to the platform
  * Allow a user to create a game
  * Allow other users to join a created game
  * Allow for a group of users to play completely through a game together
  * Be intuitive enough for most individuals to know how to play within 15 seconds

### 2.2 Future Vision

Pending the successful completion of a Minimum Viable Product to serve as a prototype and demonstration platform, this product can be continued in a couple of ways:
1. The product remains open-sourced to allow anyone else to continue development on the platform for personal and/or commercial use. 
2. The product continues to be developed and improved for a production environment. It can then be hosted for the general public to utilize at their discretion and for their entertainment. The product could be sold in sessions or in a subscription model to pay for the hosting costs and future development work. An alternative is to setup a donation fund while allowing games to be played at no cost.

The determination of which of these paths, if any, is taken will need to be determined by the parent organization as the Minimum Viable Product reaches completion. Other issues that will need to be resolved at that time will include the license under which the software is released as well as equity / ownership of the product if it becomes commercially viable.

[Back to the top](Requirements Document#sections)

# 3. General Description

### 3.1 Product Perspective

As a whole, the project will result in a standalone web application without any external dependencies for it's complete functionality. 

### 3.2 Summary of Functions

The web application will be publicly reachable from a hosted location with any Internet capable device. It will permit parties of people to join created games and interact with them via the previously mentioned Internet devices. Through the interactions, the games will be played and will provide social entertainment in an accessible and easily used manner. If the event that more than one game is developed for the platform, the users will have the option to select from a list of games and choose one to play together. 

### 3.3 Assumptions & Dependencies

The first fundamental assumption of this platform is that the users will each have a device capable of loading a website designed with the ReactJS framework. [4] Research has shown that a large majority of Americans own some form of mobile computing device, so the development organization feels that this it is an acceptably safe to make the assumption that enough devices will be present at a normal social gathering to play a game. [2] [5]

The second fundamental assumption this project makes is that the users will have access to a publicly available server hosting the platform, either through private cellular data plans or wifi internet access. Research from the Pew Research Center indicates that 80% of Americans have internet access either through a home broadband connection (67%) or through a smart phone (13%). [6] Again, the team feels comfortable that internet access is prevalent for a large portion of Americans to have access to the project.

The third assumption made is that a server capable of running Scala, serving ReactJS, and handling internet requests will be available to host the platform and respond to requests made to the service.

[Back to the top](Requirements Document#sections)

# 4. User Requirements

### 4.1 Target Audience

The target audience for this platform are individuals of any gender or nationality who are older than 13 years of age and own or can access a mobile device with Internet access. The ideal situation is at informal social gatherings where groups of individuals wish to play a social game as a means of entertainment. One aim of the platform is to not restrict its use to only persons with medium to high levels of technical knowledge. By using common technologies that most American adults and teenagers are familiar with, the product is designed to be welcoming to individuals with any amount of technical or gaming experience. By focusing on the content provided via the game rather than the mechanics of the game itself, persons with no prior experience with the platform should be able to intuitively understand how to play with 15 seconds.

### 4.2 User Attributes

The following list describes potential attributes of users that may need to be taken into account for designing the product:
* Have access to a mobile device with access to the Internet
* Have enough understanding to access a website with said device
* Understand the mechanics of enter text into simple input fields and pressing buttons within a webpage

### 4.3 User stories

This section provides some common potential users that could interact with the product. For each type of user, a scenario is given, and an ideal flow through the product is given. This allows for any reader of this document to gain a perspective for the purpose of the following requirements and what they are being used for.

#### 4.3.1 Players

These users may have little to no technical experience, aside from general web browsing on their personal device.

##### 4.3.1.1 Setup a game
* S1. Players can search through playable game types
* S2. Players can create a chosen games that are join-able through a web browser
  * S2a. Created games will have a game code that can be used to join the game
* S3. Players can join games with through a web browser and a game code
  * S3a. Players will be denied entry if the max number of players for a game has already been reached
  * S3b. Or players will be entered in as spectators **(Do we want this?)**
* S4. Players joining a game can choose their color and name
* S5. Players cannot choose a username that has already been chosen **(Maybe?)**
* S6. Players who have joined a game can start the game
  * S6a. This can only happen if all players who have joined the game have picked their name and their color **AND** all the minimum numbers of players have joined the game

##### 4.3.1.2 Game Play
* G1. Players should only have relevant information to them on their individual screens.
  * G1a. Private information of users should not be displayed any other screen than the owner
* G2. The Main Screen should have public relevant information for all the players.
* G3. Players should be able to perform public actions which should be broadcast to all other players
* G4. Players should be able to perform private actions which should only be broadcast to the intended receivers. **(Did we want this?)**
  * G4a. The private action will still be included in the list of actions broadcast to all player, but the data will be blank to everyone except the intended receiver and sender.
* G5. The game should be able to end and close the room with the associated room code.
* G6. Players should be able to re-sync all actions when they reconnect to a game
  * G6a. Cookies will give the credentials needed to rejoin a game as a particular user.
  * G6b. Games will need to processes past actions to update the games state.
* G7. Player should have the ability to quit a game early **(Maybe?)**
  * G7a. This would mean the game will ether need 1 of 3 things
    * G7a1. Game will end if a player leaves
    * G7a2. Game has logic for when a player leaves 
      * Example Pirates Dice: all players dice are removed from play
    * G7a3. Game has logic for an AI player to take over
* G8. The game should be able to continue without any user interaction (i.e. has default actions and a game timer)

#### 4.3.2 Game Developers

These users are far more technically advanced, and will use a Game Design Specification to create third party games that could then be uploaded onto the platform for others to play.

##### 4.3.2.1 Designing and developing a game
* D1. Developers should be able to design a game compatible with the server without any modifications to the server.
* D2. Developers should have design requirements needed for a compatible game with the server
* D3. Developers should be have proper documentation on any necessary dependencies for creating a game as well as best practices

##### 4.3.2.2 Uploading a game
* U1. Developers should have an accessible way to upload a compatible game
* U2. Developers should have a way to report other games as being obscene or otherwise inappropriate
* U3. Developers should have process to submit a game for verification or inspection to prevent malware or damaging software to be uploaded as a game

[Back to the top](Requirements Document#sections)

# 5. Specific Requirements

This section will encompass the detailed requirements that describe what is needed to be implemented for the product. The functional requirements outline key points of behavior and the user experience, while the nonfunctional requirements describe other requirements that will factor into the success of the project, such as user security, reliability, and performance. Within this section, there are features that are critical for the minimum viable product, features that are a priority but are not critical, and finally features that would enhance the product but are ultimately optional. The are denoted through the following symbols:

| Symbol | Meaning |
|:------:|:--------|
|:large_blue_circle:| Critical feature |
|:black_circle:| Priority feature|
|:red_circle:| Optional feature | 

The following features are separated into function and nonfunctional, as described above, then segregated into their technical domains, followed by a final division into feature summaries. The tasks are ordered first by priority as indicated by the previously mentioned symbols and then by logical order of appearance or use within the product.

### 5.1 Functional Requirements

#### 5.1.1 Front-end

##### 5.1.1.1 Accessing the service

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.1.1.1.1|Given the URL of the service, be able to load it in a web browser|
|:large_blue_circle:|5.1.1.1.2| Upon accessing the service, be presented with a list of possible games to play
|:large_blue_circle:|5.1.1.1.3| Clicking the icon or name of any shown game will lead to a screen allowing a new game to be created or to join an existing game.
|:large_blue_circle:|5.1.1.1.4| Allow the user to back or cancel out of a selected game screen back into the game selection screen
|:large_blue_circle:|5.1.1.1.5| In the selected game screen, allow a user to create a new game or to join a new game

##### 5.1.1.2 Creating and joining a game

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.1.1.2.1| When the option to create a game is selected, proceed to show a waiting room screen
|:large_blue_circle:|5.1.1.2.2| The waiting screen will show 4-8 alphanumeric characters that function as the game code
|:large_blue_circle:|5.1.1.2.3| The waiting screen will show the usernames and colors of every player who has joined the game and will update to remove any players that leave or disconnect from the game
|:large_blue_circle:|5.1.1.2.4| The waiting screen will show an input that will allow a user to leave the current game
|:large_blue_circle:|5.1.1.2.5| The waiting screen will show an input that will allow a user to indicate that all players have joined which will start the game with the current party
|:large_blue_circle:|5.1.1.2.6| When the option to join a game is selected, the user will be shown a join game screen
|:large_blue_circle:|5.1.1.2.7| In the join game screen, a user will be given an input to enter a game code, which determines which game to join
|:large_blue_circle:|5.1.1.2.8| In the event that a game code is not valid, notify the user and remain at the join game screen
|:large_blue_circle:|5.1.1.2.9| If an inputted game code is valid, proceed to allow the user to input a username and to select a color. Do not permit the user to proceed until both inputs are satisfied
|:large_blue_circle:|5.1.1.2.10| If a user tries to join with a username which has already been taken, the user is notified, and must enter an alternative username to join
|:large_blue_circle:|5.1.1.2.11| After a user has selected a username and color, allow the user to indicate completion and show the previously mentioned waiting room screen
|:large_blue_circle:|5.1.1.2.12| When any user in the waiting room selects to start the game, show a timer of 5 seconds in order to allow any user to cancel the start
|:large_blue_circle:|5.1.1.2.13| If the start timer of the waiting room is canceled, simply continue to show the waiting room as stated in requirements 5.1.1.2.2-5
|:large_blue_circle:|5.1.1.2.14| If the start timer completes without cancellation, proceed to load the game for all players
| :black_circle: |5.1.1.2.15| Allow the device responsible for creating the game to have the option of also functioning as a controllable device

##### 5.1.1.3 Playing a game

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.1.1.3.1| According to the logic of the game started, allow a party of players to proceed through the game together until completion 
|:large_blue_circle:|5.1.1.3.2| In the event that a player disconnects, allow them to rejoin using the game code that was previously entered for this particular game
|:large_blue_circle:|5.1.1.3.3| If a player disconnects, the game should allow for continuing without a player
|:large_blue_circle:|5.1.1.3.4| The game should continue to show the game code in a non-obtrusive manner so as to allow disconnected players to see it
|:large_blue_circle:|5.1.1.3.5| The device that created the game should show general information at the individual game developer's discretion
|:large_blue_circle:|5.1.1.3.6| Player devices should show enough information to be able to play the game even without a main display device
|:large_blue_circle:|5.1.1.3.7| When a game is completed, the player devices should be shown an option to either end the game or to restart the selected game with the current party
|:large_blue_circle:|5.1.1.3.8| If the option to close a completed game is selected, all devices should be directed back to the game list screen detailed in 5.1.1.1.2
|:large_blue_circle:|5.1.1.3.9| If the option to restart a completed game is selected, all devices should be set to restart the game as described in 5.1.1.2.14 and 5.1.1.3.1
| :black_circle: | 5.1.1.3.10 | Allow the main display device to close or restart the current game
| :red_circle: | 5.1.1.3.11 | Allow players that are not part of the original game party to join the game in a spectator mode

##### 5.1.1.4 Uploading third-party games

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
| :black_circle: |5.1.1.4.1| Provide a portal to allow other developers to upload games (see [5.1.2.2](Requirements-Document#5122-platform-as-a-service))
| :black_circle: |5.1.1.4.2| Provide documentation outlining the API for developing a valid game that is supported by the server 
| :black_circle: |5.1.1.4.3| Enable moderation of games to prevent obscene games on the platform 
| :red_circle: |5.1.1.4.4| Provide a listing of other third-party games 

#### 5.1.2 Back-end

##### 5.1.2.1 Application Server

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.1.2.1.1| Maintain a publicly accessible endpoint from a URL that serves the platform to any received requests
|:large_blue_circle:|5.1.2.1.2| Allow clients to query for all available games to be played
|:large_blue_circle:|5.1.2.1.3| Allow clients to query for information and resources pertaining to a specific game
|:large_blue_circle:|5.1.2.1.4| Allow clients to create a game round with a specific game, and designating this client as the master client for a game round
|:large_blue_circle:|5.1.2.1.5| Allow clients to join a game using a supplied game code. This will have the client join a game party

##### 5.1.2.2 Hosting games
| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.1.2.1.1| Relay information from a master client to other clients as indicated by the master client
|:large_blue_circle:|5.1.2.1.2| As directed by a master client, or if a game becomes inactive, terminate a game round or restart one
| :large_blue_circle: | 5.1.2.1.3 | As indicated by the master client, track the actions of a game round and store the actions until the game round ceases to exist or is restarted
| :large_blue_circle: | 5.1.2.1.4 | Upon request, return the actions of a game round in order to facilitate a synchronization of clients that become disconnected or are out of sync

### 5.2 Non-Functional Requirements

#### 5.2.1 Performance & Reliability Requirements

##### 5.2.1.1 Front-end

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.2.1.1.1| Ensure the loading time of any given game screen is less than 2 seconds
|:large_blue_circle:|5.2.1.1.2| Allow any game to be created and be in a waiting room within 30 seconds
|:large_blue_circle:|5.2.1.1.3| Have all screens within the product to be responsive to device display width

##### 5.2.1.2 Back-end

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.2.1.2.1| Max response times of less than 500 ms, even under substantial load
|:large_blue_circle:|5.2.1.2.2| Average response times of less than 250 ms, even under substantial load
|:large_blue_circle:|5.2.1.2.3| In the event of server failure or error, enable the saving of the server state to disk, allowing for the continuation of active games upon reset

#### 5.2.2 Security Requirements

##### 5.2.2.1 Front-end

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.2.2.1.1| Ensure the all inputs are secure against any form of injection attacks
|:large_blue_circle:|5.2.2.1.2| Ensure that no data is leaked between clients within a game party
|:large_blue_circle:|5.2.2.1.3| Ensure that no data is leaked between game parties on the same server
|:large_blue_circle:|5.2.2.1.4| Synchronize actions across clients within a party to prevent cheating or general malfeasance

##### 5.2.2.2 Back-end

| Priority | Identifier | Requirement Description | 
|:--------:|:-----------|:------------------------|
|:large_blue_circle:|5.2.2.2.1| Ensure that the API does not leak any user information given
|:large_blue_circle:|5.2.2.2.2| Maintain a secure connection between the application server and the back-end data store

[Back to the top](Requirements Document#sections)

# 6. Appendix

### 6.1 References
1. IEEE guide for software requirements specifications (1984). doi:10.1109/IEEESTD.1984.119205
2. [U.S. Smartphone Use in 2015](http://www.pewinternet.org/2015/04/01/us-smartphone-use-in-2015/)
3. [ECMAScript 5 Compatibility Table](http://kangax.github.io/compat-table/es5/)
4. [ReactJS](https://facebook.github.io/react/index.html)
5. [The Demographics of Device Ownership](http://www.pewinternet.org/2015/10/29/the-demographics-of-device-ownership/)
6. [Home Broadband 2015](http://www.pewinternet.org/2015/12/21/home-broadband-2015/)

[Back to the top](Requirements Document#sections)