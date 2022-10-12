[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)
# **FAQ | [English version](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-FAQ)**
### FAQ du mod BeatSaber+ !
#### BeatSaberPlus

<details><summary><strong>Puis-je importer un seul module sans pour autant importer les autres ?</strong></summary>
<p>

Oui, vous pouvez mais à condition que vous incluez le fichier BeatSaberPlus.dll dans votre dossier Plugin. Tous vos modules ont besoin de BeatSaberPlus.dll pour fonctionner

</p>
</details>

<details><summary><strong>Dois-je mettre à jour tous les dll que j'ai à chaque mise à jour ?</strong></summary>
<p>

Oui, tous vos dll que vous avez intégrés à Beat Saber doivent être mises à jour

</p>
</details>

<details><summary><strong>Quelle version du jeu est supporté par BeatSaberPlus ?</strong></summary>
<p>

Les versions 1.21 -> 1.22 -> 1.22.1 -> 1.23 -> 1.24 -> 1.24.1 -> 1.25 de Beat Saber sont utilisables avec les modules  

Note : A chaque mise à jour, HardCPP affiche les versions compatibles dans le nom du fichier zip

BS+ V5.0.1 HOTFIX -> 1.21 -> 1.22 -> 1.22.1 -> 1.23 -> 1.24 -> 1.24.1
BS+ V5.0.2 -> 1.25

</p>
</details>

<details><summary><strong>Est-ce que BS+/MP+ est disponible pour Oculus Quest ?</strong></summary>
<p>

BS+ et tous les modules ne sont disponibles que pour la version PC de Beat Saber.

</p>
</details> 

<details><summary><strong>Où puis-je télécharger BeatSaber+</strong></summary>
<p>

Dans **bsplus-releases** sur Discord  
Voir [ici](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) pour plus d'informations !

</p>
</details>



#### Chat

<details><summary><strong>Puis-je avoir les fonctionnalités de Youtube sans le Patreon / Comment puis-je avoir les fonctionnalités de Youtube dans mon chat</strong></summary>
<p>

Les fonctionnalités de Youtube sont uniquement utilisables avec le Patreon. L'intégration de Youtube requiet un serveur et Hard héberge actuellement le serveur du Multijoueur, le serveur Youtube ainsi que les fonctionnalités du BeatSaberPlus.<br>

**Fonctionnalités de Youtube**  

  **Working features:**  
  Les messages du chat  
  La modération des messages  
  Badges basiques: Moderator, Broadcaster, Member  
  7TV BBTV FFZ global emotes  
  7TV channel emotes  
  Statut Hors ligne/En ligne + le nombre de viewers  
  ChatRequest  
  ChatIntegrations   

  **Non fonctionnel / Les limitations:**  
  Votre diffusion Youtube doit être en publique  
  Cela peut aller jusqu'à 30 secondes pour détecter votre diffusion  
  Les émojis de Youtube ne sont pas supportés  

**Comment faire**
1. Obtenez votre Patreon [ici](https://www.patreon.com/BeatSaberPlus). Les supporters de T1 à T3 permet d'utiliser Youtube Integration, [Chat Integration Actions](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions) et [Multiplayer+](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Multiplayer-Plus) (features with patreon only)  
2. Connectez votre compte Discord à votre Patreon dans [Setting -> Connected apps](https://www.patreon.com/settings/apps). S'il est lié, vous devriez donc voir d'autres salons dans le serveur Discord.  
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Discord_with_Patreon_support" src="Pictures/FAQ/Discord_with_Patreon_support.png"  width="175px">
</picture>  Voyez le salon <strong>Patreon-info-rewards</strong> pour obtenir de l'ide sur comment activer les fonctionnalités dans votre jeu. <strong>patreon-release</strong> peut vous donner les mods réservés au Patreon comme le <a href="https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions">Chat Integration Actions</a>

</p>
</details>



#### ChatIntegrations

<details><summary><strong>Puis-je utiliser SpawnSquatWalls et SpawnBombPatterns quand je joue des maps Noodle ?</strong></summary>
<p>

Non, vous ne pouvez pas utiliser ces changements de gameplay avec les maps Noodle. Les points de chaines sont remboursés automatiquement en cas d'échec (Auto fullfill/Refund doit être activé)
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/BeatSaberPlus_ChatIntegrations_Auto_fill-refund.png" style="border-radius:10px;" width="150px">
</picture>  

</p>
</details>

<details><summary><strong>Quelle version du Websocket puis-je utiliser ?</strong></summary>
<p>

Uniquement la version 4 du Websocket est compatible avec le ChatIntegration. La versions 5 est incompatible

</p>
</details>


<details><summary><strong>La v28 d'obs est-elle compatible avec le Chat Integration ?</strong></summary>
<p>

La V28 est compatible à condition de prendre la version (4.9.1-compat (OBS 28+))[https://github.com/obsproject/obs-websocket/releases/tag/4.9.1-compat]

</p>
</details>




#### Emote Rain

<details><summary><strong></strong></summary>
<p>


</p>
</details>



#### MultiplayerPlus

<details><summary><strong>Puis-je avoir les deux mods multijoueurs installés, fonctionneront-ils ensemble</strong></summary>
<p>

Oui, les mods Beat Together, MP-Core et MP+ peuvent tous être installés et fonctionner côte à côte (ce qui signifie que vous pouvez rejoindre un lobby Beat Together avec mp+ installé si vous utilisez les fonctions en ligne intégrées à Beat Saber.) [voir bouton en ligne dans le menu principal]

De même, vous pouvez rejoindre les lobbies MP+ avec beat together/mp-Core installé en utilisant le bouton Multiplayer+ dans la liste des mods à gauche du menu principal.

</p>
</details>

<details><summary><strong>Puis-je rejoindre des lobbies MP+ en utilisant beat together ou vice versa ?</strong></summary>
<p>

Non, les deux mods utilisent deux serveurs/services distincts. à ce moment, vous auriez besoin de chaque mod installé pour rejoindre les lobbies en les utilisant.

</p>
</details>

<details><summary><strong>Comment utiliser Multiplayer+</strong></summary>
<p>

Lorsque vous activez le module Multiplayer+, vous pouvez le configurer dans BeatSaberPlus -> Multiplayer+. Pour utiliser le mod Multijoueur+, n'utilisez pas le bouton **En ligne** mais utilisez le bouton **Multijoueur+** sur le panneau de gauche !
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Twitch_Chat_Center" src="Pictures/FAQ/Accessing_MultiplayerPlus_mod_panel.png"  width="500px">
</picture>  


</p>
</details>

<details><summary><strong>Est-ce que BS+/MP+ est disponible pour Oculus Quest ?</strong></summary>
<p>

BS+ et MP+ ne sont disponibles que pour la version PC de Beat Saber.

</p>
</details> 

<details><summary><strong>Où puis-je télécharger BeatSaber+/Multiplayer+</strong></summary>
<p>

Dans **bsplus-releases** sur Discord  
Voir [ici](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) pour plus d'informations !

</p>
</details>

<details><summary><strong>Les maps wip sont-ils autorisés sur le Multiplayer+?</strong></summary>
<p>

Les maps wip ne sont pas autorisés parceque le module Multiplayer+ doit avoir la map sélectionnée sur le serveur de BeatSaver pour que tous les joueurs puissent télécharger la map.

<strong>Comment faire :</strong>
Vous pouvez quand même donner le dossier de la map pour tous les joueurs qui sera donc à mettre dans <strong>< Votre dossier de jeu >/Beat Saber_Data/CustomLevels</strong>
Tous les joueurs doivent avoir le dossier de la musique parce que le téléchargement de joueur à joueurs n'est pas possible
Après qu'un joueur ait ajouté la map dans son dossier CustomLevels, en gardant le jeu ouvert, appuyez sur la touche R pour rafraichir la liste des maps

Explain : Wip maps are not allowed beacause, it was not in Beat Saver and some wip maps can had some issue. But if you want really play wip maps, you can put the song folder into the CustomLevels folder to play it.
When a player don't have a song, he can't play it and he stuck in the Menu

</p>
</details><br>
Tout aide pour compléter cette page est la bienvenue. Veuillez contacter JBSAN3#3671 sur Discord pour ajouter des informations à cette page
<br><br>

[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)  