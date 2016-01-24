# Sections
* [Overview](Mafia#overview)
* [Starting & Joining a Game](Mafia#starting--joining-a-game)
* [Game Start & Category Selection](Mafia#game-start--category-selection)
* [Playing a question (or Fibbage)](Mafia#playing-a-question-or-fibbage)
  * [Making up a lie](Mafia#making-up-a-lie)
  * [Selecting an answer](Mafia#selecting-an-answer)
  * [Present the answers and results](Mafia#present-the-answers-and-results)
* [Game Progression & Finish](Mafia#game-progression--finish)
* [Questions](Mafia#questions)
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