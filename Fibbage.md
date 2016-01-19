# Overview

As explained briefly in the [[ Games & Platform ]] page, Fibbage is a trivia game. Players are presented with a trivia factoid that has a missing component. Players are prompted to enter in a phrase that is not true, but would convince other players that it is true. In the second phase of the question, after every player has entered in their lie (or the first phase has timed out), the players are presented with a set of potential answers. The real answer is one of several fake answers provided by the application or the other players. Players then select one. If he or she selects a lie, the player who created the lie is granted points. If the player selects the truth, then that player receives points. Afterwards, the game proceeds to the next question.

The game continues as described for a few questions or so, and then declares the first round over. The second round then commences, only now the points for fooling other players and selecting the truth are doubled. The questions again continue a few times until the final round, or "Fibbage", is reached. At this time, one more question is shown, but all the points are worth triple. Afterwards, all the points are tallied and then presented. A second screen is also shown telling the players who had the most "liked" responses, which will be explained below.

The exact configuration of points and rounds described in the second paragraph could likely be tweaked by our team, or even left to the user to set up.

# Starting & Joining a Game

Once the server is started for the inspiration of this project, all the players shown a URL ([jackbox.tv](http://jackbox.tv)) to go to, as well as a four letter code. For our project, we would most likely need a user to create an account or go to some sort of game admin page and start a room, which would also show a URL and some sort of code.

At this point, all users enter the (hopefully) short URL and once there, see a page similar to this in functionality:

![Game Room Screen](http://i.imgur.com/iL2MbhA.png)

Each user proceeds to enter a username as well as the code from the server. The code serves to identify to which game the user belongs. After submitting the two items, another simple screen shown that lists the name of the players in the game room, and a button to tell the server that all players have entered. The screen stays in this state until someone presses that button, and the server knows that is can continue

# Game Start & Category Selection

The players are shown the list of all players in the game room on the main display as well as on their own devices. A funny quote or something entertaining is said the mildly relates to the number of people in the party, for example:

> "3's company but 8 is way too many! Too late now, so here we go!"

The main display shows several strings of categories being shuffled around like clothes in a vertical washing machine cycle, while one person is selected to choose from one of the categories that are listed on their phone. The other players are shown a screen on their devices that state `$PLAYER_NAME is choosing a category`. If the chosen player fails to select a category before a hidden timer completes, the game will randomly select one for them and continue onward.

On the backend, the server presumably selects a few random questions that have not yet appeared in this game and forwards their categories onto the client side, where the user selects one. When the user selects one category, the question that the category pertains to is then forwarded to the client side to be put into play, and the questions are all remembered or somehow marked so as to not reappear again in this particular game.

# Playing a question (or Fibbage)