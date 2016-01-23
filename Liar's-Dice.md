# Sections
* [Overview](Liar's Dice#overview)
* [Starting & Joining a Game](Liar's Dice#starting--joining-a-game)
* [Game Start & Category Selection](Liar's Dice#game-start--category-selection)
* [Gameplay](Liar's Dice#gameplay)
  * [Playing a Round](Liar's Dice#playing-a-round)
    * [First Turn](Liar's Dice#first-turn)
	* [Subsequent Turns](Liar's Dice#subsequent-turns)
	* [Challenging a Guess](Liar's Dice#challenging-a-guess)
  * [Last Round](Liar's Dice#last-round)
* [Questions](Liar's Dice#questions)
* [Possible Features](Liar's Dice#possible-features)

# Overview

This is still being rewritten from the Fibbage page.  Patience :)

As explained briefly in the [[ Games & Platform ]] page, Liar's Dice is a trivia game. Players are presented with a trivia factoid that has a missing component. Players are prompted to enter in a phrase that is not true, but would convince other players that it is true. In the second phase of the question, after every player has entered in their lie (or the first phase has timed out), the players are presented with a set of potential answers. The real answer is one of several fake answers provided by the application or the other players. Players then select one. If he or she selects a lie, the player who created the lie is granted points. If the player selects the truth, then that player receives points. Afterwards, the game proceeds to the next question.

[Back to the top](Liar's Dice#sections)

# Starting & Joining a Game

Once the server is started for the inspiration of this project, all the players shown a URL ([jackbox.tv](http://jackbox.tv)) to go to, as well as a four letter code. For our project, we would most likely need a user to create an account or go to some sort of game admin page and start a room, which would also show a URL and some sort of code.

At this point, all users enter the (hopefully) short URL and once there, see a page similar to this in functionality:

![Game Room Screen](http://i.imgur.com/iL2MbhA.png)

Each user proceeds to enter a username as well as the code from the server. The code serves to identify to which game the user belongs. After submitting the two items, another simple screen shown that lists the name of the players in the game room, and a button to tell the server that all players have entered. The screen stays in this state until someone presses that button, and the server knows that is can continue

[Back to the top](Liar's Dice#sections)

# Game Start & Category Selection

The players are shown the list of all players in the game room on the main display as well as on their own devices. A funny quote or something entertaining is said the mildly relates to the number of people in the party, for example:

> "3's company but 8 is way too many! Too late now, so here we go!"

[Back to the top](Liar's Dice#sections)

# Gameplay

Liar's dice is played in rounds.  At the beginning of the first round, each player has five dice to roll.  At the end of each round, the player who lost the round will lose one die.  The game ends when all players except for one have lost all of their dice.  When a player loses all of his dice, he is out of the game and cannot contribute to gameplay in the remaining rounds.

[Back to the top](Liar's Dice#sections)

## Playing a Round

Players take turns sequentially until the round ends.  At the beginning of the round, all players are required to roll their dice.  A player will only be able to see his or her dice.  

[Back to the top](Liar's Dice#sections)

### First Turn

On the **first round**, the first person to enter the game waiting room will be the first person to start the round.  From there, play continues in order of who entered the waiting room next.  **For each subsequent round**, the first person to start is determined based on one of two possibilities:

* If the game ended with an unsuccessful [challenge](Liar's Dice#challeinging-a-guess), the person who was challenged will be the person to start the next round.
* If the game ended with a successful [challenge](Liar's Dice#challeinging-a-guess), the person who challenged will be the person to start the next round.

On the first turn in a round, the player who starts will be able to make a guess about the quantity of dice on the table that have a particular face value.  For example, if the player who takes the first turn in the round sees that he has two 5s, a 2, and a 3, he may decided to guess that there are four 5s total on the table.  He will then proceed by entering this guess into the screen on his phone and clicking 'Done'.  While he does not know for certain that there are four dice with the number 5 on them on the table total, it is a logical guess based on the number of dice on the table and the number of 5s he has.

[Back to the top](Liar's Dice#sections)

### Subsequent Turns

Subsequent turns are similar to the first turn but have a couple of differences.  On each subsequent turn, the player whose turn it is may look at the guess of the previous player's turn and either chose to challenge it or make their own guess.
If they choose to make their own guess, their guess must be either a greater quantity of the same face value as the previous turn or any number of a higher face value.
For example, if the previous guess is four 4s, the following would be valid guesses:

* five (or more) 4s
* one or more 5s or 6s

On a players turn, he may also [challenge](Liar's Dice#challenging-a-guess) the last player's guess if he believes there aren't that many of a certain face value on the table.  The round ends when a player challenges a guess.

[Back to the top](Liar's Dice#sections)

### Challenging a Guess

If the player before you makes a guess that you think is false, you may choose to challenge the guess instead of making a higher guess.  When you choose to challenge the guess, the round ends and one person ends up losing a die.  If you challenged the previous player's guess and he turned out to be incorrect (if he guessed seven 6s and there were only four 6s on the table), he will lose one of his dice.  If you challenged the previous player's guess and he turned out to be correct (if he guessed seven 6s and there were seven or more 6s on the table), you will lose one of your dice.
If the losing player has lost his last die, he is out of the game and must spectate.  Play continues by starting a new round (See [Starting a Round](Liar's Dice#starting-a-round) and [First Turn](Liar's Dice#first-turn)).

[Back to the top](Liar's Dice#sections)

## Last Round

The last round is played like any other round except for in the circumstance that there are only two players left and they have one die each.  In this case, after the two players roll their dice, they must try to guess a number that is less than or equal to the sum of their two dice.  Each guess must be higher than the previous one, and each player may challenge the other player's guess if they believe the guessed sum is greater than the actual sum of the remaining two dice.

[Back to the top](Liar's Dice#sections)

# Questions

* Do we show each player the total number of dice on the table?

[Back to the top](Liar's Dice#sections)

# Possible Features
* Allow a user to associate their player with an account 
  * Keep track of stats progressively across games:
    * How they fared where
    * How they did against who
    * How many likes they get
      * Total
      * Average
    * Submissions that have gotten their most likes
    * Progression badges
  * Can use FB, Google, etc. login

[Back to the top](Liar's Dice#sections)