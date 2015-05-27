qlRanks - QLRanks.com Display
===

Logo Area
---
![Logo Area](http://beham.biz/extraql/qlranks1.png)

Match Browser Details
---
![Match Browser Details](http://beham.biz/extraql/qlranks2.png)

Friend List
---
![Friend List Status](http://beham.biz/extraql/qlranks3.png)

Player Profile
---
![Player Profile](http://beham.biz/extraql/qlranks4.png)

In-Game Commands
---

**/elo help** gives you an overview of commands you can use.
![Help](http://beham.biz/extraql/qlranks8.png)

**/elo score** or **/qlrdAnnounce**: display the QLRanks.com score of each player on the server, using the currently set output "method" and "format" (see below). If there is the same number of players in red and blue team, the script will also show the average QLRanks score for each team. (The information about team membership is unfortunately quite delayed and therefore not 100% accurate)

method=echo, format=table:
![Score Table](http://beham.biz/extraql/qlranks5.png)

method=echo, format=list:
![Score List](http://beham.biz/extraql/qlranks6.png)

**/elo method=x**: sets the output method to *x*, where *x* can be either *echo*, *print*, *say_team* or *say*. Omit the =*x* to display the current output method.

**/elo format=x**: sets the output format used by "/elo score" to *x*, where *x* can be either *table* or *list*. Omit the =*x* to display the current output format.

**/elo games**: shows the number of games each player on the server has completed in the current game type.
![Games](http://beham.biz/extraql/qlranks7.png)

**/elo shuffle**: suggest the best possible team-up based on QLRanks.com score. This only works with an even number of players. By default, spectators are not included in the shuffle. Note that the team-membership data is only updated in certain intervals, so that information mayb be stale. Use /elo shuffle,+player1,-player2 to manually add or remove players from the shuffle.

![Shuffle](http://beham.biz/extraql/qlranks9.png)

**/elo shuffle!**: if you have "op"(erator) permission on the server, this moves players into teams as suggested by "/elo shuffle"