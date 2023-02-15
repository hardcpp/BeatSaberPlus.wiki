[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)
# **FAQ | [Version française](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-FAQ)**  
### FAQ du mod BeatSaber+ !  
#### BeatSaberPlus


<details>
<summary><strong>Puis-je utiliser un seul module sans importer tous les autres ?</strong></summary>
<p>

Oui, vous pouvez utiliser un seul module, à condition d'inclure le fichier BeatSaberPlus.dll dans votre dossier Plugin. Tous vos modules ont besoin de BeatSaberPlus.dll pour fonctionner.

</p>
</details>

<details>
<summary><strong>Dois-je mettre à jour tous les DLL que j'ai à chaque mise à jour ?</strong></summary>
<p>

Oui, toutes les DLL que vous avez intégrées à Beat Saber doivent être mises à jour.

</p>
</details>

<details><summary><strong>Quelle version de BeatSaber est prise en charge ?</strong></summary>
<p>

Les versions 1.21 -> 1.22 -> 1.22.1 -> 1.23 -> 1.24 -> 1.24.1 -> 1.25 -> 1.25.1 -> 1.26 -> 1.27 de Beat Saber peuvent être utilisées avec tous les modules.

Note : À chaque mise à jour, HardCPP affiche les versions compatibles dans le nom du fichier zip.

</p>
</details>

<details><summary><strong>BS+ est-il disponible pour Oculus Quest ?</strong></summary>
<p>

BS+ et tous les modules sont uniquement disponibles pour la version PC de Beat Saber.

</p>
</details> 

<details><summary><strong>Où puis-je télécharger BeatSaber+ ?</strong></summary>
<p>

Dans <strong>Release</strong> dans <strong>Beat Saber Plus (BS+)</strong> sur Discord.  
Voir [ici](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) pour plus d'informations !

</p>
</details>



#### Chat

<details><summary><strong>Puis-je avoir les fonctionnalités de Youtube sans Patreon / Comment avoir les fonctionnalités de Youtube dans mon chat?</strong></summary>
<p>

Les fonctionnalités de Youtube ne peuvent être utilisées qu'avec Patreon. L'intégration Youtube nécessite un serveur, un mode multijoueur hébergé par Hard, des serveurs d'intégration de chat et des fonctionnalités BeatSaberPlus.<br>

**Fonctionnalités de Youtube**  

  **Fonctionnalités disponibles :**  
  - Messages de chat  
  - Modération de message  
  - Badges de base : Modérateur, Diffuseur, Membre  
  - 7TV BBTV FFZ emotes globaux  
  - Emotes 7TV  
  - Statut en ligne / hors ligne + nombre de spectateurs  
  - ChatRequest  
  - ChatIntegrations   

  **Fonctionnalités non fonctionnelles / Limitations :**  
  - Votre diffusion en direct YouTube doit être publique  
  - Il peut prendre jusqu'à 30 secondes pour détecter votre diffusion en direct  
  - Les émojis YouTube ne sont pas pris en charge  

**Comment faire**
1. Obtenez votre Patreon [ici](https://www.patreon.com/BeatSaberPlus). Les supporters T1 à T3 permettent d'utiliser Youtube Integration, [Chat Integration Actions](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions) et [Multiplayer+](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Multiplayer-Plus) (fonctionnalités avec Patreon seulement).  
2. Liez votre compte Discord avec Patreon dans [Settings -> Connected apps](https://www.patreon.com/settings/apps). S'il est lié, vous pouvez maintenant voir d'autres salons dans le serveur Discord.  
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Discord_with_Patreon_support" src="Pictures/FAQ/Discord_with_Patreon_support.png"  width="175px">
</picture>  Voir le salon <strong>Infos</strong> dans <strong>Supporters</strong> pour voir comment activer les fonctionnalités pour votre jeu. <strong>Release</strong> dans <strong>Supporters</strong> peut vous donner les mods réservés au Patreon comme <a href="https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations-Actions">Chat Integration Actions</a>

</p>
</details>



#### ChatIntegrations

<details><summary><strong>Puis-je utiliser SpawnSquatWalls et SpawnBombPatterns lors de la lecture de cartes Noodle?</strong></summary>
<p>

Non, vous ne pouvez pas utiliser ces changements de gameplay avec des maps Noodle. Les points de chaîne sont automatiquement remboursés en cas d'échec. Les points de chaîne peuvent être (Auto fulfill/Refund doit être activé).

</p>
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/BeatSaberPlus_ChatIntegrations_Auto_fill-refund.png" style="border-radius:10px;" width="150px">
</picture>  

</p>
</details>

<details><summary><strong>Quelle version de Websocket puis-je utiliser ?</strong></summary>
<p>

Seule la version 4 peut être utilisée avec ChatIntegration. La V5 n'est pas compatible.

</p>
</details>



#### MultiplayerPlus

<details><summary><strong>Puis-je avoir les deux mods multijoueurs installés ? Fonctionneront-ils ensemble ?</strong></summary>
<p>

Oui, les mods Beat Together, MP-Core et MP+ peuvent tous être installés et fonctionner côte à côte (ce qui signifie que vous pouvez rejoindre un lobby Beat Together avec MP+ installé si vous utilisez les fonctions en ligne intégrées à Beat Saber) [voir le bouton en ligne dans le menu principal]. 

De même, vous pouvez rejoindre les lobbies MP+ avec Beat Together/MP-Core installé en utilisant le bouton Multiplayer+ dans la liste des mods à gauche du menu principal.

</p>
</details>

<details><summary><strong>Puis-je rejoindre les lobbies MP+ en utilisant Beat Together ou vice versa ?</strong></summary>
<p>

Non, les deux mods utilisent deux serveurs/services distincts. À l'heure actuelle, vous auriez besoin de chaque mod installé pour rejoindre les lobbies les utilisant.

</p>
</details>

<details><summary><strong>Comment utiliser Multiplayer+ ?</strong></summary>
<p>

Lorsque vous activez le module Multiplayer+, vous pouvez le configurer dans BeatSaberPlus -> Multiplayer+. Pour utiliser le mod Multiplayer+, n'utilisez pas le bouton **En ligne**, mais utilisez le bouton **Multiplayer+** sur le panneau de gauche !

<picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/FAQ/Accessing_MultiplayerPlus_mod_panel.png"  width="500px">
</picture>  


</p>
</details>

<details><summary><strong>BS+/MP+ est-il disponible pour Oculus Quest ?</strong></summary>
<p>

Non, BS+ et MP+ ne sont disponibles que pour la version PC de Beat Saber.

</p>
</details> 

<details><summary><strong>Où puis-je télécharger BeatSaber+/Multiplayer+ ?</strong></summary>
<p>

Vous pouvez les télécharger dans <strong>Release</strong> dans <strong>Beat Saber Plus (BS+)</strong> sur Discord. Voir [ici](https://github.com/hardcpp/BeatSaberPlus/wiki#2---How-to-Install) pour plus d'informations !

</p>
</details>

<details><summary><strong>Les maps wip sont-elles autorisées dans Multiplayer+ ?</strong></summary>
<p>

Les maps wip ne sont pas autorisées car Multiplayer+ doit avoir les maps sur le serveur BeatSaver pour que tous les joueurs puissent télécharger la map sélectionnée.

<strong>Comment faire :</strong>
Vous pouvez quand même donner le dossier de la map pour tous les joueurs qui sera donc à mettre dans <strong>< Votre dossier de jeu >/Beat Saber_Data/CustomLevels</strong>
Tous les joueurs doivent avoir le dossier de la musique parce que le téléchargement de joueur à joueurs n'est pas possible
Après qu'un joueur ait ajouté la map dans son dossier CustomLevels, en gardant le jeu ouvert, appuyez sur la touche R pour rafraichir la liste des maps

Explication : Wip maps are not allowed beacause, it was not in Beat Saver and some wip maps can had some issue. But if you want really play wip maps, you can put the song folder into the CustomLevels folder to play it.
When a player don't have a song, he can't play it and he stuck in the Menu

</p>
</details><br>
Tout aide pour compléter cette page est la bienvenue. Veuillez contacter JBSAN3#3671 sur Discord pour ajouter des informations à cette page
<br><br>

[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)  