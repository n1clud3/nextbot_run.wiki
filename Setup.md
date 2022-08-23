This page shall guide you on how to setup this gamemode.

## Singleplayer
1. Subscribe to gamemode on [workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2847874664).
2. Install some nextbots. You can find bots that are installed on my server [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2846276581).
3. Open your Garry's Mod folder and go to `<gmod_folder>/garrysmod/data`. Create file and name it `nbr_nextbots.json`. Make sure the extension of file is `.json` and not `.json.txt`.
4. Write down nextbots you've installed to the file using the following syntax:
   ```json
   [
       "npc_obunga",
       "npc_yoshie",
       "npc_teddy"
   ]
   ```
5. Boot up gmod, switch your gamemode and setup convars
   ![image](https://user-images.githubusercontent.com/56724583/186085949-e2e457e3-2a22-4cdb-b70a-fa262847932a.png)
   - `Default weapon` is self explanatory. Put class name of a weapon you want to give at spawn. Class name for crowbar is `weapon_crowbar` and for [Wheatley's Parkour](https://steamcommunity.com/sharedfiles/filedetails/?id=410645074) SWEP it is `parkourmod`.
   - `Max Nextbots` is the maximum number of nextbots that can roam the map.
   - `Bot Overflow` is `player count` + `this convar` = `bot count`. You can set it same value as Max Nextbots.
6. Start the game!

If you've set everything right, bots should greet you on spawn.

## Server setup
I won't tell you on how to setup server itself. There's already a [page](https://wiki.facepunch.com/gmod/Downloading_a_Dedicated_Server) on gmod wiki.

Process is the same as setting up gamemode in singleplayer. The only difference is setting up convars.
Open your `server.cfg` and set convars in there:
- `nbr_defaultweapon` is self explanatory. Put class name of a weapon you want to give at spawn. Class name for crowbar is `weapon_crowbar` and for [Wheatley's Parkour](https://steamcommunity.com/sharedfiles/filedetails/?id=410645074) SWEP it is `parkourmod`.
- `nbr_maxbots` is the maximum number of nextbots that can roam the map.
- `nbr_botoverflow` is `player count` + `this convar` = `bot count`.