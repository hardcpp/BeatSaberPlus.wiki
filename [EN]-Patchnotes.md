[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)
# **Patch notes**  <!-- | [French version](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-FAQ) -->

All of the patch notes are present in the Discord. The file to download the mod is also below the post  
[How to install](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install)










<details><summary><strong>V5.0.3 (BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0 & 1.24.1 & 1.25.0 & 1.25.1 & 1.26)</strong></summary>
<p>
BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0 & 1.24.1
BEAT SABER  1.25.0 & 1.25.1 & 1.26

This update took me more time than expected, any feature that i might have talk about and not included in this update are delayed to the next ones :)

Version 5.0.3 the baguette'aniversary:
- Fix issue with fonts
- **Fix invalid gradient names in chat**
- **ChatIntegrations**:
    - Fix bad scene detection (Menu/Playing) after a map restart
- **ChatRequest**
    - **The command !bsrhelp can now ping a different user like *!bsrhelp @hardcpp* **
    - Will ignore any command from a temporarly joined channel from MP+
- **GameTweaker**
    - Fix world particles removal not working after a map restart
- **Multiplayer+** (V16):
    - **Added an option to automaticly join Host twitch chat if live** https://freeimage.host/i/capture4.pfzxBj
    - **New context menu/panel for players with option to join/leave twitch chat and/or open the stream in browser if live** https://freeimage.host/i/capture3.pfznLb
    - **New room type FitBeat (Behave like a regular room but display a Health warning message)**
    - **Automatic tag system for rooms based on tags present on BeatSaver** https://freeimage.host/i/capture6.pfzu2V
    - Added a camera icon next to the player name to indicate if the player is live or not (Twitch & Youtube)
    - Added icons in the avatars names (Host / Streaming)
    - Fix a bug where the module could be disabled and the main button not working
    - Added a warning message if you installed the wrong BS+ version for your game
    - Minor perfomance/bug fixes
- **SongChartVisualizer**
    - Fix the graph not showing after a map restart
- **SongOverlay**:
    - Fix overlay being stuck after a map restart
</p>
</details>








<details><summary><strong>V5.0.2 (BEAT SABER  1.25)</strong></summary>
<p>

BEAT SABER  1.25

Version 5.0.1 (HOTFIX) is out
- Fix multiplayer for 1.25.0
- Minor bug fixes

</p>

</details>






<details><summary><strong>V5.0.1 HOTFIX(BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0 & 1.24.1)</strong></summary>
<p>

BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0 & 1.24.1

Version 5.0.1 (HOTFIX) is out


**Fix map downloading issues in ChatRequest/MP+ for players having bad/slow internet**
</p>

</details>






<details><summary><strong>V5.0.1 (BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0 & 1.24.1)</strong></summary>
<p>

BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0 & 1.24.1

Version 5.0.1 is out

Version 5.0.1 is out
- Fixed a bug when recaching all emotes
- **Chat**:
    - **Fixed wrong badge order**

- **ChatEmoteRain**:
    - **Big rewrite of the internals, fix stutters/framedrops when loading new emotes**
    - **Fixed emotes not loading if the chat is not activated**
    - **Fixed broken settings UI since last update**

- **ChatIntegration**:
    - **Fixed stutters/framedrop with custom emotes rains**

- **ChatRequest**:
    - **The !modadd command now have an additional parameter to replace the requester name. Exemple: "!modadd 25f @Vred0_"** [https://puu.sh/Jizkp/40a71ac8ad.png](url)
    <picture style="display:flex;">
    <img alt="Sorry_for_the_potato.png" src="https://puu.sh/Jizkp/40a71ac8ad.png"  width="350px">
    </picture>
    - Fixed a possible database corruption

- **Multiplayer+**:
    - **Fixed all known issues of map not loading or player staying in lobby when the map start(With the exception of the next line below)**
    - When you open MP+ on 1.23.0 you will have a warning message about Chroma causing issues on this particular game version, and will be encourage to upgrade to 1.24.0
    - **Lobbies will only 1 players will have almost no wait time when starting/ending a map** (Usefull when waiting for players to join)
    - **Fixed a soft lock when you loose internet access during a map**
    - **Added a Tournament room type when creating a room, that will create a Private room with the host in spectate mode(Considered as coordinator) with in song rank UI disabled and arena mode force disabled**
    - Fix an error related to modifiers and BeatLeader
    - **Added an "Allow on private room (HostOnly) option for the !room command (disabled by default)**
    - The !room command will display an error message on Tournament rooms

- **SongOverlay**:
    - Fix a compatibility/performance issue with upcoming BeatLeader in game replays!

- **SongChartVisualizer**:
    - Fix a compatibility/performance issue with upcoming BeatLeader in game replays!


</details>





<details><summary><strong>V5.0.0 (BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0)</strong></summary>
<p>

BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0

This update contains a lot of reworks and bug fixes, you will need to redo your twitch configuration & obs websocket connection (if you use ChatIntegration OBS)

For **Patreon & Supporters** on Discord => Patreon mod need to be updated aswell!

Version 5.0.0 is out
- **Improved BS+ boot time & resources loading**
- **Big internals rewrite, reduced CPU usage on heavy tasks and reducing stutters for older CPU models. Reduced RAM & VRAM usage**
- **Reworked and exposed on http://localhost:8339/ the option to setup a second twich token for whoever want to setup a bot account**
- **Added an option to connect to twitch channels and blocking message sending (Read only)**
- **!bsprofile command will now link your BeatLeader profile if you have the mod**
- **Added a compatibility layer for the Chat API that allow MultiCode-inator, WipBot, Shaffuru to work until they migrate (or i pull request) to the new API**
- Fixed emotes loading progress bar being jumpy
- Fixed FFZ emotes with Cloudflare CDN
- Fixed a softlock when one of the module is now updated

- Chat:
    - <strong>Improved message insertion performance, emotes loading performance to reduce stutters</strong>
    - Fixed reverse order
    - Fixed ping &  highlight colors being too opaque
    - Discontinued custom font support (for now)

- ChatRequest:
    - **Fixed some map failed to download because they have folders inside**
    - **Fixed the freeze/stutter when downloading a map**

- Multiplayer+(V13):
    - **Improved performances**
    - **Fix pause menu being almost unclikable**
    - **Leaderboard will now only show Failed on player that failed the map instead of everyone, and will now display Deleted when someone quit the map**
    - **Added an overlay websocket**
    - **Fixed Avatars stopping moving**
    - **Fixed player list being empty because not scrolling when players leave a room**
    - **Fixed some map that won't download because they contains folders inside the Zip**
    - Blacklisted DrinkWater mod (i need to do a PR to fix a softlock)
    - Arena option will now only show avatar of players that are in the map.
    - Increased default spacing between avatars
    - The !room command will display an eror message if the room is private (You can still display the room code in your OBS scene, see the wiki below)
    - Fixed a soft lock with CinemaMod
    - Fixed UI overlap with NalulunaMenu music player
    - Fixed a conflict with SmallMenu mod
    - Prepare ground for BattleSaber
    - <strong>Creation of the wiki page with some usefull informations for streammers (WIP) https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Multiplayer-Plus </strong>

- SongOverlay:
    - Waiting that UserName / UserID are available before starting the server

<picture style="display:flex;">
  <img alt="Sorry_for_the_potato.png" src="https://cdn.discordapp.com/attachments/889681232626065428/1007873991085674556/Sorry_for_the_potato.png"  width="175px">
</picture>
</p>
</details>





<details><summary><strong>V4.6.1 (BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0)</strong></summary>
<p>

BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0

Version 4.6.1 is out
- SongOverlay:
    - Fixed an issue for Song cover image loading that could some issue on scene switch
- Multiplayer+(V12):
    - **Added an option to disable score submission**
    - **Avatars movements is now free & working for everyone**
    - **Removed Arena room type and instead make it as an option inside the room to see/not see other player while playing**
    - UI rework for more clarity, moved room code see/regen/private on the title bar  https://puu.sh/JcPsD/4fc3134907.jpg (look down)
    - Room size increased to 40 for Patreons
    - Fixed an issue with CinemaMod staying active on unrelated maps
    - Minor bug fixes
<picture style="display:flex;">
  <img alt="4fc3134907.jpg" src="https://puu.sh/JcPsD/4fc3134907.jpg"  width="450px">
</picture>
</p>
</details>




<details><summary><strong>V4.6.0 (BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0)</strong></summary>
<p>

BEAT SABER  1.21.0 & 1.22.0 & 1.22.1 & 1.23.0 & 1.24.0

Version 4.6.0 is out
- SongOverlay:
    - Fixed Health, Time, TimeMultiplier datas
- Multiplayer+(V11):
    - **New arena room kind where you see other players playing with you** https://cdn.discordapp.com/attachments/847200993120223352/999779241661042768/unknown.png
    - **Fix many soft locks / bugs**
    - **Fix avatars disapearing for real this time!**
    - **Avatars now have sabers in the lobby when a map is played**
    - Fixed rank indicator & countdown & player names weird font / glitches
    - Server rewritten from scratch to allow me implementing different kind of rooms
    - Fixed some map not loading issues
    - Fixed player name rich text exploit 

<picture style="display:flex;">
  <img alt="4fc3134907.jpg" src="https://puu.sh/JcPsD/4fc3134907.jpg"  width="450px">
</picture>
</p>
</details>
<br>
<br>




[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)