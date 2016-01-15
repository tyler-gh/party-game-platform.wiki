## Overview

The goal of this project is to have a fun and awesome party game up and running for any number of individuals within 30 seconds. For anyone familiar with the Jackbox Party Pack available on [PC via Steam](http://store.steampowered.com/app/331670/) or on the [XBox1](http://store.xbox.com/en-US/Xbox-One/Games/The-Jackbox-Party-Pack/36d72f0a-b5aa-4010-8f9f-357ca00c6fe2) (among other platforms), this project aims to do something similar. By hosting a web application that functions as a game server and dashboard, any person with a smart phone or device capable of running an Internet browser can have an awesome local multiplayer gaming experience, no matter their background or previous experience.

Jackbox works by having a PC or gaming console running a main display, while contestants an spectators go to a designated URL that is ran by the gaming company, they enter a 4 character passphrase that routes them to the correct "room" using an Internet connected device, and then the device is used to answer questions, give custom answers, or even draw for a Pictionary like game. I think that a web application can do something similar without the requirement of purchasing, downloading, and installing a full game, in addition to some other improvements.

For those inclined to watch rather than read, check out some videos of it in action:

* [Fibbage Trailer](https://www.youtube.com/watch?v=hqNaB_lW7oI)
* [Jackbox Party Pack Trailer](https://www.youtube.com/watch?v=9mAPodL52Bk)

## Background

My brother started working with a company, so he went from broke student to having some extra cash on hand. His place became a defacto gathering spot for friends and family, and we wanted to start playing some games that we could all do in one location. However, he has an Xbox 1, I have a gaming desktop (that I tell my wife is purely for programming of course ;), and others have other types of equipment. So let's try a few scenarios:

* We can try a LAN party, but that involves lugging over a full tower for me, not to mention anyone else and finding spaaaaaace in an apartment with limited table spaaaaaace.
* What about the Xbox? Games like Call of Duty and Borderlands allow for split-screen, but have a limited number of players and require people who are experienced with gaming enough to play. In my scenario, this is about one-third of the people in attendance, but the majority were not interested whatsoever. Other options include sports games that allow for even more players, like FIFA, NHL Hockey, or Madden, but again many people may not be "gamers" comfortable picking up a controller and playing.
* The Xbox 1 has some other game options like [Beach Buggy Racing](https://store.xbox.com/en-US/Xbox-One/Games/Beach-Buggy-Racing/fbc66a30-a43e-40e1-b1fd-34daa07c6f69) or [Knight Squad](http://store.xbox.com/en-US/Xbox-One/Games/Knight-Squad/2eaadbf4-f16d-42ad-a968-99057c2ee0c6) that are a little more inviting to those inexperienced with a game controller, but can still get boring or not be the right fit for a party atmosphere.

What I loved about the Jackbox Party Pack was that anyone with a smart phone [(which is a large majority within the United States)](http://www.pewinternet.org/2015/04/01/us-pokédex-use-in-2015/) could pick up a phone and be playing with everyone else in the room. This included some fairly technologically inexperienced individuals, and it was awesome to see how much fun everyone was having after typing an address into a browser, followed by a simple code. However, I saw some downsides with it as well:

* Requires an upfront purchase, download (possibly), and install, which I think is not necessary. Perhaps a web application would be slightly less media heavy than the console or native application version, but it can easily be done.
* The games themselves are somewhat static, without any future improvements planned. Their current business model is to sell the game pack at around $20, releasing a new version every year or so. I think there is so much more room for improvement and flexibility, discussed in the next section.

## Proposed Solution

Implement a web application that hosts a dashboard / portal, in addition to individual game screens that allow the users to interact with the game. This can be similar to the Jackbox Party Pack, but I envision the following improvements:
* Sell the game as a service, that is instantly available. No upfront purchase, download, installation, etc. Go to the website, grab an account, purchase a game or round of games (cheap, $0.25, $0.50, etc.), and then pick a game. The main screen will give out a simple URL along with a code for the individuals to direct their phones to and start playing.
* Allow community involvement. A main complaint in Fibbage (a game where you select a correct answer among lies provided by contestants) is that there are only 200 questions, and after a few parties, questions reappear. Provide a portal where questions and answers can be submitted, players can select to use their own question lists, and as a service, continue to provided questions.
* Extend the platform to other games. Imagine playing a Monopoly type board game in the living room, with assets managed via your phone, role-type game like [Mafia](https://en.wikipedia.org/wiki/Mafia_%28party_game%29), a card game like [Uno](https://en.wikipedia.org/wiki/Uno_%28card_game%29) or [Exploding Kittens](https://www.youtube.com/watch?v=hS0Q-KbCsp0). (Obviously, the majority of those are licensed property, but games can either be licensed or be public domain party games, like Mafia, or anything else we can come up with. Once the platform is in place, almost any game type could be integrated.)
* Extend it to group study or family scripture study. Case example, a parent controls the main display while the family reads along in the scriptures. Upon finishing a small section, a trivia question is answered among the group, and the points are tallied at the end.

There are a whole lot of other solutions and features that could be added, and we will continue to add where we have the resources to do so.