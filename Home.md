![screenshot](http://i.imgur.com/fLDu2sK.png)

What is extraQL?
---
extraQL is a bundle of javascript files which enhance QuakeLive functionality and an extraQL.exe tool, which implements functions used by these scripts that go beyond javascript's capabilities. 

The best way to get extraQL and keep it automatically updated is through the [Steam Workshop](http://steamcommunity.com/sharedfiles/filedetails/?id=539252269)

How do I start it?
---
When you subscribe to the workshop item, you find the downloaded files under:  
c:\\program files (x86)\\Steam\\SteamApps\\workshop\\content\\282440\\539252269

Do I need the .exe?
---
Yes. 
The EXE file can call the steam_api.dll to change your steam nickname. It can send an Alt+Enter key combination to the Quake Live window. It can read the console dump and extract information needed by some scripts, It can ... do stuff that is impossible with plain javascript.

Included scripts
---
- **[[AutoExec]]**: executes actions when you enter/leave game-mode (like toggling full-screen)
- **[[SteamNick]]**: adds sn_clan, sn_name, sn_suffix and steamnick cvars to change your steam nickname
- **Whois**: adds a /whois command to show known alias nicknames of players
- **InstaBounce**: automatically detects servers with the InstaBounce game type and sets up your config
