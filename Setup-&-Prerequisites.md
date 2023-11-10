## Setup & Prerequisites

- Some development experience is recommended but not required, as Hades is a very simple game to make mods for. Hades mods are made in the [LUA language](https://www.lua.org/manual/5.2/), with data files being in SJSON.
- You need to have installed [Mod Utility](https://www.nexusmods.com/hades/mods/27), using [Mod Importer](https://www.nexusmods.com/hades/mods/26).
- You need an IDE (Integrated Development Environment). It's a software that makes writing code simpler. For Hades, it's recommended to use [Visual Studio Code](https://code.visualstudio.com/download), though there are many others available. **This tutorial will be using VS Code.**
    - It's also strongly recommended to have installed [Notepad++](https://notepad-plus-plus.org/downloads/) as a general purpose text editor.
- You need to enable debug mode, which is done by using the launch options `/DebugDraw=true /DebugKeysEnabled=true`. Most launchers support adding those, on Steam open the game's properties and in the General tab you have a bar where you can add them. ![](https://imgur.com/r2aIgzC.png)
    - If your launcher doesn't support it, you can make a shortcut to Hades.exe in the x64 folder and add the launch options at the end of the 'Target' field. ![](https://imgur.com/elIt4Od.png)