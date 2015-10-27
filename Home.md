![screenshot](http://i.imgur.com/LBaSJUY.png)

What is extraQL?
---
extraQL is a bundle of javascript files which enhance QuakeLive functionality and an extraQL.exe tool, which implements functions used by these scripts that go beyond javascript's capabilities. 

The best way to get extraQL and keep it automatically updated is through the [Steam Workshop](http://steamcommunity.com/sharedfiles/filedetails/?id=539252269)

When you subscribe to the workshop item, you find the downloaded files under:  
c:\\program files (x86)\\Steam\\SteamApps\\workshop\\content\\282440\\539252269

Do I need the .exe?
---
Yes. 
The EXE file can call the steam_api.dll to change your steam nickname. It can send a Alt+Enter key combination to the QuakeLive window. It can ...
... do stuff on behalf of userscripts which are not possible in pure javascript.

Included scripts
---
- **[[autoExec]]**: allows you executed actions when entering/exitting game-mode (like toggling full-screen)
- **steamNick**: adds a /steamnick <nickname> command to change your steam nickname. (works with unicode characters) 
