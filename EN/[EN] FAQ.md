[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)
# **FAQ | [French version](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-FAQ)**  
### FAQ of the BeatSaber+ mod !  
#### BeatSaberPlus


<details>
<summary><strong>Can I use a single module without importing all the others?</strong></summary>
<p>

Yes, you can use a single module, provided you include the BeatSaberPlus.dll file in your Plugin folder. All your modules need BeatSaberPlus.dll to work.

</p>
</details>

<details>
<summary><strong>Do I have to update all the DLLs I have with each update?</strong></summary>
<p>

Yes, all the DLLs that you have integrated with Beat Saber need to be updated.

</p>
</details>

<details><summary><strong>Which version of BeatSaber is supported?</strong></summary>
<p>

The versions 1.21 -> 1.22 -> 1.22.1 -> 1.23 -> 1.24 -> 1.24.1 -> 1.25 -> 1.25.1 -> 1.26 -> 1.27 of Beat Saber can be used with all modules.

Note : With each update, HardCPP displays the compatible versions in the name of the zip file

</p>
</details>

<details><summary><strong>Is BS+ available for Oculus Quest? (BeatSaber Stand Alone)</strong></summary>
<p>

BS+ and all modules are only available for the PC version of Beat Saber.

</p>
</details> 

<details><summary><strong>Where can I download BeatSaber+?</strong></summary>
<p>

In <strong>Release</strong> in <strong>Beat Saber Plus (BS+)</strong> on Discord  
See [here](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) for more information!

</p>
</details>



#### Chat

<details><summary><strong>Can I have Youtube features without Patreon / How can I have Youtube features into the chat?</strong></summary>
<p>

Youtube features can only be used with Patreon. The Youtube integration requires a server, Hard-hosted Multiplayer, Chat integration servers and BeatSaberPlus features.<br>

**Youtube features**  

  **Working features:**  
  - Chat messages  
  - Message moderation  
  - Basic badges: Moderator, Broadcaster, Member  
  - 7TV BBTV FFZ global emotes  
  - 7TV channel emotes  
  - Online / Offline status + viewer count  
  - ChatRequest  
  - ChatIntegrations   

  **Not working / Limitations:**  
  - Your Youtube live needs to be public  
  - It can take up to 30 seconds to detect your live  
  - Youtube emojis not supported yet  

**How to**
1. Get your Patreon [here](https://www.patreon.com/BeatSaberPlus). T1 to T3 supporters enable to use Youtube Integration, [Chat Integration Actions](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions) and [Multiplayer+](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Multiplayer-Plus) (features with Patreon only).  
2. Link your Discord account with Patreon in [Settings -> Connected apps](https://www.patreon.com/settings/apps). If it's linked, you can now see other channels in the Discord server.  
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Discord_with_Patreon_support" src="Pictures/FAQ/Discord_with_Patreon_support.png"  width="175px">
</picture>  See the <strong>Infos</strong> in <strong>Supporters</strong> to see how to enable features for your game. <strong>Release</strong> in <strong>Supporters</strong> can give you the Patreon mods like <a href="https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions">Chat Integration Actions</a>

</p>
</details>



#### ChatIntegrations

<details>
<summary><strong>Can I use SpawnSquatWalls and SpawnBombPatterns when playing Noodle maps?</strong></summary>
<p>

No, you cannot use these gameplay changes with Noodle maps. Channel points are automatically refunded in case of failure. Channel points can be (Auto fulfill/Refund must be activated).

</p>
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/BeatSaberPlus_ChatIntegrations_Auto_fill-refund.png" style="border-radius:10px;" width="150px">
</picture>
</details>

<details>
<summary><strong>What version of Websocket can I use?</strong></summary>
<p>

Only version 4 can be used with ChatIntegration. V5 is not compatible.

</p>
</details>



#### MultiplayerPlus

<details><summary><strong>Can I have both multiplayer mods installed? Will they work together?</strong></summary>
<p>

Yes, the Beat Together, MP-Core, and MP+ mods can all be installed and work side by side (meaning you can join a Beat Together lobby with MP+ installed if you're using the online functions built into Beat Saber) [see the Online button in the main menu]. 

Likewise, you can join MP+ lobbies with Beat Together/MP-Core installed using the Multiplayer+ button in the mods list to the left of the main menu.

</p>
</details>

<details><summary><strong>Can I join MP+ lobbies using Beat Together or vice versa?</strong></summary>
<p>

No, the two mods use two separate servers/services. At this time, you would need each mod installed to join lobbies using them.

</p>
</details>

<details><summary><strong>How to use Multiplayer+</strong></summary>
<p>

When you enable the Multiplayer+ module, you can set it up in BeatSaberPlus -> Multiplayer+. To use the Multiplayer+ mod, don't use the **Online** button, but use the **Multiplayer+** button on the left panel !

<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/Accessing_MultiplayerPlus_mod_panel.png"  width="500px">
</picture>  


</p>
</details>

<details><summary><strong>Is BS+/MP+ available for Oculus Quest? (BeatSaber Stand Alone)</strong></summary>
<p>

No, BS+ and MP+ are only available for the PC version of Beat Saber.

</p>
</details> 

<details><summary><strong>Where can I download BeatSaber+/Multiplayer+?</strong></summary>
<p>

You can download them in <strong>Release</strong> in <strong>Beat Saber Plus (BS+)</strong> on Discord. See [here](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) for more information !

</p>
</details>

<details><summary><strong>Are wip maps allowed in Multiplayer+?</strong></summary>
<p>

Wip maps are not allowed because Multiplayer+ must have the maps on the BeatSaver server for all players to download the selected map.

<strong>How to:</strong>
You can give the map folder to all players to put in <strong><Game Folder>/Beat Saber_Data/CustomLevels</strong>.
All players must have the song folder because downloading from player to player is not allowed.
After a player puts the song into Beat Saber, with the game running, press R to refresh songs.

Explanation : Wip maps are not allowed because they were not in Beat Saver and some wip maps can have some issues. But if you really want to play wip maps, you can put the song folder into the CustomLevels folder to play it.
When a player doesn't have a song, they can't play it and get stuck in the menu.

</p>
</details><br>
Any help to complete this page is welcome. Please contact JBSAN3#3671 on Discord to add information to this page.
<br><br>

[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)