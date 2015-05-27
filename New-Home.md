![screenshot](http://i.imgur.com/LBaSJUY.png)

What is extraQL?
---
extraQL is the successor of QLHM, a system that allows you to improve your QuakeLive user experience by running enhancements written by the player community. It offers:
- a simple to use .exe file for installing/updating scripts and launching QuakeLive (don't panic, it's not required)
- a client side hook.js file, which loads the enabled userscripts into QL
- a HTTP server that delivers the userscripts to QL. It's built into extraQL.exe
- a collection of popular userscripts
- a tool for QL Focus members (beta testers) to quickly switch between public and test environments

Do I need the .exe?
---
No, but it makes life easier (for you, script developers and me). [Details](extraQL.exe)

Included scripts
---
Some of the included scripts are new and unique to extraQL, others are modified versions of popular userscripts.org scripts which now work with the Steam-UI of QuakeLive.

- **[[qlRanks]]**: adds scores from qlranks.com to the match browser and allows in-game query
- **[[altBrowser]]**: replaces the default server list view and adds flexible filtering, improved sorting, etc.
- **[[resizeLayout]]**: adjusts the QL web layout to make better use of your screen size (e.g. larger chat area)
- **[[twitch]]**: add a tab to the chat area that displays live streams, recorded streams and VODs from various twitch channels
- **[[twitter]]**: adds a tab to the chat area that displays the latest posts from @QuakeLive
- **[[esreality]]**: adds a tab to your chat bar that shows the latest posts from the ESReality.com QuakeLive forum
- **[[playerStatus]]**: adds info to your friend list about the match your friends are currently playing
- **[[gametype]]**: adds a quick gametype selector to the Match Browser screen
- **[[linkify]]**: turns everything that looks like a URL into a link
- **[[autoExec]]**: allows you executed actions when entering/exitting game-mode (like toggling full-screen)
- **[[autoInvite]]**: auto invite your friends to premium matches, when they text you "invite" in QL chat
- **[[docker]]**: allows you to toggle fullscreen and move/resize the QL window to fit your screen
- **[[escaper]]**: press ESC key to close any QL popup windows
- **[[friendCommands]]**: adds various console commands that are helpful dealing with your friend list
- **[[irc]]**: adds a link to the QuakeNet.org web based IRC client
- **[[matchtip]]**: improved positioning of the match-info-popup
- **[[messageBeep]]**: plays a sound when you receive a message in QL chat
- **[[profileJumper]]**: remembers the current sub-page of a player profile when you jump between players
- **[[raceboard]]**: adds UI pages to display alternative race leader boards (strafe-only or VQL)
- **[[raceTop10]]**: in-game script to display the top 10 scores + your own while playing on a Race server
- **[[samPresets]]**: adds a quick access list of your stored start-a-match presets
- **[[startpage]]**: adds a menu to set your start page and opens it when you start QL
- **[[openChat]]**: expands the chat-bar when you start QL
- **[[links]]**: adds a "Links" menu to QL with links to QL related websites
- ...


extraQL and QLHM
---

extraQL installs a simplified version of the QuakeLive Hook Manager (QLHM) "hook.js" file in your QL directory, which pulls the userscripts from your local extraQL.exe HTTP server. The EXE takes care of updating your scripts and provides and inventory to hook.js. 
From the "Userscripts" menu inside QuakeLive you can then select which scripts you want to use.

**Why rewrite QLHM/hook.js?**
QLHM was designed to use userscripts.org as the only script source. With userscripts.org gone for good, script authors cannot release updates or new scripts. With the redesigned QuakeLive UI that's part of the Steam launch, many scripts needed to be updated though.