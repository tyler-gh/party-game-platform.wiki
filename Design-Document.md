#### Changelog

| Version | Date of Change | Brief Description | Author(s) |
|:--------|:---------------|:------------------|:----------|
| 1.0.0   | 12 Feb 2016    | Initial document creation | Sean Lane |
| 1.0.1   | 12 Feb 2016    | Insert Game Definition Diagram | Tyler Davis |

#### Sections

1. [Introduction](#1-introduction)
2. [General Design](#2-general-design)
3. [Server Application Design](#3-server-application-design)
4. [Client Application Design](#4-client-application-design)

# 1. Introduction

### 1.1 Purpose

The purpose of this document is to provide a written description for architecture and design the Party Game Platform. This will allow the software development team to have an overall picture of how the system will be implemented so as to coordinate the team under a shared, unified vision.

### 1.2 Document Overview

The following major sections provide details on the general design, followed by even further detail on sub-components within the major components of the project, the client and server applications. 

[Back to the top](#sections)

# 2. General Design

![Overall Design](http://i.imgur.com/V9ODcBG.png)

The above diagram gives a high level graphical depiction of the architecture that the Party Game Platform will utilize. As can be seen, the entire project is divided into two main portions, the client application (or front end) and the server application (or back end). The client application is composed of a JavaScript web application that is accessed through a web browser. The server application is made up of three key components:

1. A web server and API through which the client application is served and communicates to the platform
2. A database that stores actions performed within games for debugging, testing, and product resiliency purposes
3. Game definitions that dictate game logic and provide content for individual games in a modular fashion

[Back to the top](#sections)

# 3. Server Application Design

This section describes in further detail the components that make up the server portion of the Party Game Platform.

### 3.1 Web Server & API

#### 3.1.1 Technologies

The web server and API are implemented in Scala, using the Play framework. This allows for a relatively fast development while not minimizing the future ability to scale the product.

#### 3.1.2 API Definition

The following subsection shows the defined API for the server application.

---

###### Root Endpoint

```
GET /
```

**Response**  
HTML - Client Application

---

###### Style Guide Endpoint

```
GET /styleguide
```

**Response**  
HTML - Client Application Style Guide

---

###### Retrieve Game Definition

```
GET /game_definition
```

**Response**  
JSON
``` javascript
[{
    "id":[String],
    "title":[String],
    "color":[String],
    "description":[String]
},...
]
```

---

###### Create a game round

``` curl
POST /create_game
```

Input  
``` javascript
{
    "game_id":[Game Id]
}
```

**Parameters**

| Name | Type | Description |
|:----|:----|:-----------|
| `game_id` | `int` | **Required**. The ID of the game that should have a new instance created |

**Response**  
JSON
``` javascript
{
    "game_id":[Game Id],
    "game_instance_id":[Game Instance Id],
    "user_name":[User Name],
    "user_id":[User Id]
}
```

###### Join a game round

``` curl
POST /join_game
```

Input  
``` javascript
{
    "game_id":[Game Id],
    "game_instance_id":[Game Instance Id],
    "user_name":[User Name],
    "color":[User Color]
}
```

**Parameters**

| Name | Type | Description |
|:----|:----|:-----------|
| `game_id` | `int` | **Required**. The ID of the game that the user wishes to play |
| `game_instance_id` | `int` | **Required**. The ID of the game instance that has been created |
| `user_name` | `string` | **Required**. The user name of the user joining the game |
| `color` | `string` | **Required**. The color the user selected to represent them in the game |

###### Connect Websocket

``` curl
GET /ws
```

###### Client Websocket

**Unformed Actions**
``` javascript
{
    "client": { // The server current requires that you send this but next week I'll fix it so it doesn't
        "id":[int],
        "name":[String]
    },
    "actionType":[Any String], // currently there are no restrictions on any action types
    "data": { // this object is optional and can have any data in it
    },
    "to": [[int],[int]] // not implemented yet, an optional list of clients that will receive this action
}
```

**START_GAME**
``` javascript
{
    "actionType":"start-game"
}
```

###### Server Websocket

**NEW_CLIENT**
``` javascript
{
    "client": {
        "id":[int],
        "name":[String]
    },
    "actionType":"new-client"
}
```

**ACTION_DUMP**
``` javascript
{
    [{
        "client":{…}
        "actionType":...
        "data":{...}
    },{
        ...
    }]
}
```

### 3.2 Database

#### 3.2.1 Technologies

The database is run on PostgreSQL. This was chosen based on previous experience with its syntax and ability to perform well under load for the anticipated use cases.

#### 3.2.2 Schema 

![Database Schema](http://i.imgur.com/UxebGRX.jpg)

Since the anticipated use of this platform is for party games of a short duration, where there is no anticipated need to save game states between a gaming session of players. As a result, the database is primarily concerned with the temporary storage of actions of current games. This allows for players to resync game states in the event of disconnection during the game. In addition, this allows for games to reinstated quickly if there is a temporary outage of the server, as well as for easier debugging and testing of the platform itself.

### 3.3 Game Definitions

Individual games on the platform are developed in JavaScript according to a predefined specification. This allows the games to developed in a modular form, separate from the server application itself, and can then be uploaded or installed as the system administrator sees fit. The game definition contains the game logic that is run within isolation on the server, in addition to containing content and resources that are sent to the client application devices for a given game instance. See the diagram below for an overview of the Game Definition:

![Game Design](http://i.imgur.com/Sp73dCf.png)

[Back to the top](#sections)

# 4. Client Application Design

### 4.1 Technologies

The client application served by the web server is a JavaScript web application that utilizes the ReactJS framework along with SCSS for managing the application style. 

### 4.2 User Interface

There are four principle views on the client application that a user can interact with: 

#### 4.2.1 Game List

![Game List](http://i.imgur.com/nH9F1it.png)

This view shows a list of all of the available games on the server that can be played. By selecting a game, the option to create or join a game is given.

#### 4.2.2 Create or join game

![Create or join a game](http://imgur.com/eQdYLag.png)

This view gives the user to create a new instance of the selected game or to join an already created game instance. If a game is created, the device used becomes an informative main display that is expected to be viewed by all players. If a game is joined, then the device is expected to be the controller for one player, and may contain information particular to said player.

#### 4.2.3 Waiting room

![Waiting room](http://i.imgur.com/H8svfdQ.png)

This room shows the game code that other players can use to join the game instance, in addition to showing all players who have already joined this unstarted game. The option is given to start the game, indicating that all players have joined, and the game will commence after a short timer.

#### 4.2.4 Game play

:question: This view is still to be determined later in the course of the project.

This view describes the general game play within a given game, but depending on the game definition may consist of several views. The players continue through the entire game, after they are returned to the game list view. 

[Back to the top](#sections)

