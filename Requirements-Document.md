# Sections
* [Overview](Fibbage#overview)
* [Starting & Joining a Game](Fibbage#starting--joining-a-game)
* [Game Start & Category Selection](Fibbage#game-start--category-selection)
* [Playing a question (or Fibbage)](Fibbage#playing-a-question-or-fibbage)
  * [Making up a lie](Fibbage#making-up-a-lie)
  * [Selecting an answer](Fibbage#selecting-an-answer)
  * [Present the answers and results](Fibbage#present-the-answers-and-results)
* [Game Progression & Finish](Fibbage#game-progression--finish)
* [Questions](Fibbage#questions)
* [Possible Features](Fibbage#possible-features)

# Overview

As explained briefly in the [[ Games & Platform ]] page, Fibbage is a trivia game. Players are presented with a trivia factoid that has a missing component. Players are prompted to enter in a phrase that is not true, but would convince other players that it is true. In the second phase of the question, after every player has entered in their lie (or the first phase has timed out), the players are presented with a set of potential answers. The real answer is one of several fake answers provided by the application or the other players. Players then select one. If he or she selects a lie, the player who created the lie is granted points. If the player selects the truth, then that player receives points. Afterwards, the game proceeds to the next question.

The game continues as described for a few questions or so, and then declares the first round over. The second round then commences, only now the points for fooling other players and selecting the truth are doubled. The questions again continue a few times until the final round, or "Fibbage", is reached. At this time, one more question is shown, but all the points are worth triple. Afterwards, all the points are tallied and then presented. A second screen is also shown telling the players who had the most "liked" responses, which will be explained below.

The exact configuration of points and rounds described in the second paragraph could likely be tweaked by our team, or even left to the user to set up.

[Back to the top](Fibbage#sections)

# Starting & Joining a Game

Once the server is started for the inspiration of this project, all the players shown a URL ([jackbox.tv](http://jackbox.tv)) to go to, as well as a four letter code. For our project, we would most likely need a user to create an account or go to some sort of game admin page and start a room, which would also show a URL and some sort of code.

At this point, all users enter the (hopefully) short URL and once there, see a page similar to this in functionality:

![Game Room Screen](http://i.imgur.com/iL2MbhA.png)

Each user proceeds to enter a username as well as the code from the server. The code serves to identify to which game the user belongs. After submitting the two items, another simple screen shown that lists the name of the players in the game room, and a button to tell the server that all players have entered. The screen stays in this state until someone presses that button, and the server knows that is can continue

[Back to the top](Fibbage#sections)

# Game Start & Category Selection

The players are shown the list of all players in the game room on the main display as well as on their own devices. A funny quote or something entertaining is said the mildly relates to the number of people in the party, for example:

> "3's company but 8 is way too many! Too late now, so here we go!"

The first round begins by showing a screen stating the start of round one, in addition to stating the number of points given for fooling another player and for selecting the truth.

The main display shows several strings of categories being shuffled around like clothes in a vertical washing machine cycle, while one person is selected to choose from one of the categories that are listed on their phone. The other players are shown a screen on their devices that state `$PLAYER_NAME is choosing a category`. If the chosen player fails to select a category before a hidden timer completes, the game will randomly select one for them and continue onward.

On the backend, the server presumably selects a few random questions that have not yet appeared in this game and forwards their categories onto the client side, where the user selects one. When the user selects one category, the question that the category pertains to is then forwarded to the client side to be put into play, and the questions are all remembered or somehow marked so as to not reappear again in this particular game.

[Back to the top](Fibbage#sections)

# Playing a question (or Fibbage)

## Making up a lie

After the question selection process, the question itself is first displayed on the main screen and is read aloud (probably going to omit this until a later stage in production). The question is some fact or piece of trivia that will not be known to most persons, for example:

> "Like fingerprints, everyone’s ____________ is different."

When the narration completes, the question is shown on each person's device, along with a text box to enter a lie. The objective is to enter a convincing lie so that other players later select it, presuming it to be the truth. Alternatively, players can enter things that may be odd, entertaining, funny, or whatever they believe their party will enjoy. 

If the player enters an answer that is the truth (or essentially the same as the truth, like "Shootout" and "Gunfight for example), the player is told that they entered the truth and must enter in another lie. In addition to the question, text prompt, and submission button shown on the personal devices, the player is also shown a button that tells the server to submit a lie on the player's behalf. This can be useful if the player is not knowledgeable about a question or feels uncomfortable answering for whatever reason. However, they are penalized for having the game create a lie for them by only receiving half of the points normally received when another player selects their lie.

Also, similar to the category selection, when the players are shown the question on their devices, a displayed timer begins. If the player fails to submit a lie within the time limit, they forfeit the right to submit a lie and cannot receive points from another player as a result. The server will then submit a lie to populate the next phase of the question.

[Back to the top](Fibbage#sections)

## Selecting an answer

After each player has submitted a lie or the timer has completed, the main display and device displays change to show the question as well as listing of all of the submitted answers in a random order. The only difference between the main display and the personal display for this stage is that the personal display does not show the answer that the player submitted. Since the player submitted that as a lie, it should never be selected and is redundant as a result. 

The players then select one of the answers, which they believe to be the truth. Once they have done so, their answer cannot be changed. After the selection, the personal display continues to show a listing of all the answers but they can now select multiple answers to indicate a like. These selections can be changed, and are not revealed to anyone. This screen does not have a timer and remains up until the presentation of the answers has completed and the points are to be tallied.

[Back to the top](Fibbage#sections)

## Present the answers and results

Once every player has submitted an answer or the timer has completed, the results are presented. First, every lie the was selected by another player is highlighted in the order the least to most selected (or this order could be random too, not quite sure). For each lie, the players who selected that lie have their usernames displayed, and then it is revealed which player submitted the lie. The submitter receives a fixed number of points multiplied by the number of other players who selected their lie. If two or more player's have submitted the same lie, the other player's names are also shown, and they also receive the same number of points.

Upon the completion of presenting all of the lies, the Truth is then highlighted in a similar manner to the lies. This is so the players are unsure if it is another lie, or if it actually ends up being the Truth. The players who selected this answer are displayed, just like the lies, but the only difference being that the answer is then revealed to be the Truth and each player who selected it is awarded a fixed number of points.

It is then indicated that the rest of the lies (if any) were not selected by anyone, and the displays progress to show the results of the question. A scoreboard is shown in the order of the points of the previous question. This scoreboard indicated the player name and what answer they submitted for this current question. The points from this question are then added to the respective players' scores, and then the list is reordered to reflect the changed scores in descending order. The scoreboard also shows the number of "likes" each player received for their submitted lie.

[Back to the top](Fibbage#sections)

# Game Progression & Finish

The game then selects another player to select a category (and as a result, a question) and repeats through the process described above. The first round continues like this for a certain number of questions before a screen is shown indicating the start of the second round, and that the points for having a lie selected and selecting the truth have both doubled. The second round proceeds like the first for a number of questions, and then like before, a screen indicates the final round. The final round consists of only one question however, and the points are worth triple the amount of the first round.

The game then proceeds as before for one question, up until the presentation of the results. Instead of the normal scoreboard screen that is normally seen, the final ranking is displayed with one player added at a time, ascending by the final score for a more dramatic effect. After that, another screen is then shown to reveal the player(s) who had the most "likes" for their responses.

The game has now ended, and the game admin is given the option to start another game with the same players, or to exit the game room.

[Back to the top](Fibbage#sections)

# Questions
* Does the Final Round use harder questions, or questions that are different from the others?
* Do questions get progressively more difficult?
* Should we subdivide points among players who submit the same lie, since the lie was more obvious?
  * Leave as an option for the game admin to configure?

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

[Back to the top](Fibbage#sections)