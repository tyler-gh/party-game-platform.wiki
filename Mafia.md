# Sections
* [Overview](Mafia#overview)
* [Starting & Joining a Game](Mafia#starting--joining-a-game)
* [Game Start & Category Selection](Mafia#game-start--category-selection)
* [Gameplay (or Fibbage)](Mafia#playing-a-question-or-fibbage)
  * [Night Phase](Mafia#night-phase)
  * [Day Phase](Mafia#day-phase)
* [Game Progression & Finish](Mafia#game-progression--finish)
* [Possible Features](Mafia#possible-features)

# Overview

As explained briefly in the [[ Games & Platform ]] page, Mafia is a game that combines deductive reasoning skills and the fun of a lynch-mob! Each player is secretly assigned to be a murdering mobster or an innocent townsperson. Each round the mofia players agree on a player to murder, that player is removed from the game, and then the remaining players vote on who they think is a mobster and administer good old fashioned American Justice to that player. Play continues until all the scourge of organized crime is wiped out or the very last innocent townsperson is killed.

Many optional roles for players exist, ([Wikipedia](https://en.wikipedia.org/wiki/Mafia_(party_game))) has an extensive list. We may want to implement some of the,.

[Back to the top](Mafia#sections)

# Starting & Joining a Game

Once the server is started for the inspiration of this project, all the players shown a URL ([jackbox.tv](http://jackbox.tv)) to go to, as well as a four letter code. For our project, we would most likely need a user to create an account or go to some sort of game admin page and start a room, which would also show a URL and some sort of code.

At this point, all users enter the (hopefully) short URL and once there, see a page similar to this in functionality:

![Game Room Screen](http://i.imgur.com/iL2MbhA.png)

Each user proceeds to enter a playername as well as the code from the server. The code serves to identify to which game the user belongs. After submitting the two items, another simple screen is shown that lists the name of the players in the game room, and a button to tell the server that all players have entered. The screen stays in this state until someone presses that button, and the server knows that is can continue

[Back to the top](Mafia#sections)

# Game Start 

Mafia will require a main screen where the narrator narrates the action and game flow.

The server will decide how many mafia there should be based on number of players (and maybe settings), and will randomly assign players to their roles. Each player will be notified on their device what their role is. Once the roles are assigned play starts with a night phase.


[Back to the top](Mafia#sections)

# Gameplay

## Night Phase

During the night all players must keep their eyes closed. At an announcement from the narrator the mafia members open theri eyes and together decide who to murder. They each enter a vote on their device, when the votes are unanimous the narrator tells the mafia to again close their eyes ant the night phase ends.  

[Back to the top](Mafia#sections)


## Day Phase

The narrator informs the players when the day begins and all players open their eyes. The narrator informs them who was killed the previous night and that player is out of the game. All players then discuss and vote on who they think is a mafia. Each player enters their vote on their device. The player's name and who they voted for should be displayed on the main screen. Once all the votes have been cast the winning player is hanged by the angry townspeople and removed from the game. 


[Back to the top](Mafia#sections)

# Game Progression & Finish

The game proceeds through alternating day and night cycles until all the mafia or all the innocent townspeople are killed.

Once the game ends the game admin is given the option to start another game with the same players, or to exit the game room.

[Back to the top](Mafia#sections)


# Possible Features
* Add optional roles ([Wikipedia](https://en.wikipedia.org/wiki/Mafia_(party_game)))
* Allow admin to set optional rules at game creation
  * ratio of mafia to innocents
  * Anonymous voting
  * Limit number of turns
* Allow a user to associate their player with an account 
  * Keep track of stats progressively across games:
    * How they fared where
    * How they did against who
    * How they did as what role
    * How early they were killed
    * How many likes they get
      * Total
      * Average
    * Progression badges
  * Can use FB, Google, etc. login

[Back to the top](Mafia#sections)