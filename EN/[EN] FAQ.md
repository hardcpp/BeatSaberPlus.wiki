[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)
# **FAQ | [French version](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-FAQ)**  
### FAQ of the BeatSaber+ mod !  
#### BeatSaberPlus

<details><summary><strong>Can I use a single module without importing all the others</strong></summary>
<p>

Yes you can but provided you include the BeatSaberPlus.dll file in your Plugin folder. All your modules need BeatSaberPlus.dll to work

</p>
</details>

<details><summary><strong>Do I have to update all the dlls I have with each update?</strong></summary>
<p>

Yes, all your dlls that you have integrated with Beat Saber need to be updated  


</p>
</details>

<details><summary><strong>Which version of BeatSaber is supported?</strong></summary>
<p>

The versions 1.21 -> 1.22 -> 1.22.1 -> 1.23 -> 1.24 -> 1.24.1 -> 1.25 of Beat Saber can be used with all modules

BS+ V5.0.1 HOTFIX -> 1.21 -> 1.22 -> 1.22.1 -> 1.23 -> 1.24 -> 1.24.1
BS+ V5.0.2 -> 1.25

Note : With each update, HardCPP displays the compatible versions in the name of the zip file

</p>
</details>

<details><summary><strong>Is BS+ available for Oculus Quest? (BeatSaber Stand Alone)</strong></summary>
<p>

BS+ and all modules are only available for the PC version of Beat Saber.

</p>
</details> 

<details><summary><strong>Where can i download BeatSaber+</strong></summary>
<p>

In **bsplus-releases** on Discord
See [here](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) for more informations !

</p>
</details>



#### Chat

<details><summary><strong>Can i have Youtube features without Patreon / How can I have Youtube features into the chat</strong></summary>
<p>

Youtube features can only usable with the patreon only. The youtube integration require a server and Hard hosted Multiplayer, Chat integration servers and BeatSaberPlus features.<br>

**Youtube features**  

  **Working features:**  
  Chat messages  
  Message moderation  
  Basic badges: Moderator, Broadcaster, Member  
  7TV BBTV FFZ global emotes  
  7TV channel emotes  
  Online / Offline status + viewer count  
  ChatRequest  
  ChatIntegrations   

  **Not working / Limitations:**  
  Your Youtube live need to be public  
  It can take up to 30 seconds to detect your live  
  Youtube emojis not supported yet  

**How to**
1. Get your patreon [here](https://www.patreon.com/BeatSaberPlus). T1 to T3 supporters enable to use Youtube Integration, [Chat Integration Actions](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions) and [Multiplayer+](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Multiplayer-Plus) (features with patreon only)  
2. Link your Discord account with Patreon into [Setting -> Connected apps](https://www.patreon.com/settings/apps). If it's linked, you can now see other channels in the Discord server.  
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Discord_with_Patreon_support" src="Pictures/FAQ/Discord_with_Patreon_support.png"  width="175px">
</picture>  See the <strong>Patreon-info-rewards</strong> to see how to enable features for your game. <strong>patreon-release</strong> can give you the patreon mods like <a href="https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions">Chat Integration Actions</a>

</p>
</details>



#### ChatIntegrations

<details><summary><strong>Can I use SpawnSquatWalls and SpawnBombPatterns when I playing Noodle maps ?</strong></summary>
<p>

No, you can't use this Gameplay changes with Noodle maps. Channel points are refunded automatically in case of failure. Channel points can be (Auto fullfill/Refund must be activated)
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/BeatSaberPlus_ChatIntegrations_Auto_fill-refund.png" style="border-radius:10px;" width="150px">
</picture>  

</p>
</details>

<details><summary><strong>What version of Websocket can I use ?</strong></summary>
<p>

Only the version 4 can be used with the ChatIntegration. V5 was not compatible

</p>
</details>



#### MultiplayerPlus

<details><summary><strong>Can i have both multiplayer mods installed, will they work together</strong></summary>
<p>

Yes, the Beat Together, MP-Core, and MP+ mods can all be installed and work side by side each other (meaning you can join a beat together lobby with mp+ installed if you're using the online functions build into beat saber.) [see online button in the main menu]

Likewise you can join MP+ lobbies with beat together/mp-Core installed using the Multiplayer+ button in the mods list to the left of the main menu.

</p>
</details>

<details><summary><strong>Can i join MP+ lobbies using beat together or vice versa?</strong></summary>
<p>

No, The two mods use two seperate servers/services. at this time you would need each mod installed to join in lobbies using them.

</p>
</details>

<details><summary><strong>How to use Multiplayer+</strong></summary>
<p>

When you enable Multiplayer+ module, you can setup then in BeatSaberPlus -> Multiplayer+. To use the Multiplayer+ mod, don't use the **Online** button but use the **Multiplayer+** button on the left panel !
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/Accessing_MultiplayerPlus_mod_panel.png"  width="500px">
</picture>  


</p>
</details>

<details><summary><strong>Is BS+/MP+ available for Oculus Quest? (BeatSaber Stand Alone)</strong></summary>
<p>

BS+ and MP+ are only available for the PC version of Beat Saber.

</p>
</details> 

<details><summary><strong>Where can i download BeatSaber+/Multiplayer+</strong></summary>
<p>

In **bsplus-releases** on Discord
See [here](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) for more informations !

</p>
</details>

<details><summary><strong>Are wip maps allowed in Multiplayer+?</strong></summary>
<p>

Wip maps are not allowed beacause Multiplayer+ must have the maps on the BeatSaver server for all players download selected map.

<strong>How to :</strong>
You can also give the map folder for all players to put it in <strong>< Game Folder >/Beat Saber_Data/CustomLevels</strong>
All players must have the song folder beacause the downloading from player to players are not allowed.
After a player put the song into Beat Saber, with the game running, press R to refresh songs  

Explain : Wip maps are not allowed beacause, it was not in Beat Saver and some wip maps can had some issue. But if you want really play wip maps, you can put the song folder into the CustomLevels folder to play it.
When a player don't have a song, he can't play it and he stuck in the Menu

</p>
</details><br>
Any help to complete this page is welcome. Please contact JBSAN3#3671 on Discord to add information to this page
<br><br>

[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)