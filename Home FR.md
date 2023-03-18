# BeatSaberPlus (BS+)  |  [English version](https://github.com/hardcpp/BeatSaberPlus/wiki)

**Discord** https://discord.gg/63ebPMC (**Les téléchargements, les supports, les tests, des version avancées** et des nouveau mods assez cool en vue !)

**Patreon** [https://www.patreon.com/BeatSaberPlus](https://www.patreon.com/BeatSaberPlus) **Uniquement si vous voulez participer au développement de ce projet !**

**[LIRE LES NOTES DE MISE A JOUR ! 🥖](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Patchnotes)**

Version actuelle : 5.0.6  
Versions compatibles de BeatSaber : 1.25.0 à 1.28.0  

**Important :** La plupart des modules sont désactivés par défaut. Activez-les dans BeatSaberPlus -> Paramètres.

*   Si vous activez le module Chat, une page de configuration s'ouvrira dans votre navigateur.
*   Pour utiliser le module Multiplayer+, allez dans BeatSaberPlus -> Multiplayer+ et configurez-le. Utilisez le bouton **Multiplayer+** sur le panneau de gauche au lieu du bouton **En ligne**. 


# **1 - Les fonctionnalités**

 - **Chat:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#chat))
	 - Affiche votre chat Twitch dans votre jeu (FFZ & BTTV support).
	 - **Système de cache d'emotes pour garder votre bande passante lors du démarrage du jeu !** 
	 - Affichage des abonnements, des follows, des raids, des bits, les récompenses de points de chaine et les Trains  <!-- Train compris ? -->
	 - Affiche aussi les prédictions, les sondages et les trains
	 - Affiche le nombre de viewers.
	 - Cache ou affiche les messages commençant par "!"
	 - Beaucoup d'options de personnalisation (Couleur, Grandeur, Filtrage des messages du TTS, cacher des évènements spécifiques, etc ...).
 - **ChatEmoteRain:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-emote-rain))
	 - Affiche les emotes utilisés dans le chat pour les faire pleuvoir en jeu !
	 - Support ldes fichiers **GIF / APNG / PNG**.
	 - Pluie d'emote personnalisable lorsque quelqu'un s'abonne à votre chaine Twitch.
	 - Options de configurations avancées.
 - **ChatIntegration:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-integrations))
	 - Fait des actions différentes avec événements
	 - Les évènements que vous pouvez utiliser -> **Chat events / Level status / VoiceAttackCommands(plugin install requied)**
	 - Les conditions -> **Chat Request / Event enabled ? / Playing map ? / Cooldown / OBS Status**
	 - Les actions -> **Camera2 / Chat / EmoteRain / Event / GamePlay / Misc(waiting events) / NoteTweaker(profile changing) / OBS interact / SongChartVisualizer / Twitch**
	 - Les saisies avec le clavier physique est disponible pour changer les commandes ou les informations de point de chaine
 - **ChatRequest:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-request))
	 - Système de request avec le chat qui permet à vos viewers d'effectuer des requests avec le site [https://beatsaver.com/](https://beatsaver.com/) comme "!bsr key" dans votre chat.
	 - Affiche les informations sur toutes les difficultées d'une musique qui inclu NPS/Offset.
	 - Affiche la description des musiques, les votes et la date de publication lorsque vous sélectionnez une musique.<!--- Buttons to send information about current selected song to your chat or open it in beatsaver.com. -->
	 - Permet de cacher des informations sensibles d'une map (Titre, artiste, uploader..)
	 - Un onglet Historique & Liste noire qui vous permet de voir l'historique de vos demandes et de gérer votre liste noire.
	 - **Une commande intelligente "!link" permet de voir la musique actuelle jouée ou bien le dernier son joué et créé un lien vers beatsaver.com si la map est publique. La commande fonctionne également en dehors des requests(par éxemple si l'utilisateur ne streame pas mais que son jeu est ouvert) et en multijoueur!
	 Vous pouvez trouvez d'autres commandes utiles sur [le wiki](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Request#4---chat-commands)**
 - **GameTweaker:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#game-tweaker))
	 - **Peut retirer les débris des notes même sur la capture Liv**.
	 - **Peut retirer les particules de découpe, d'obstacles, de découpe au sol, des rapprochement des sabres et de l'environnement du jeu.**
	 - **Utilise une option d'intensité lumineuse prioritaire qui vous permet d'augmenter/d'atténuer les lumières de 0% à 2000%(fonctionne également dans les lumières statiques).**
	 - Peut retirer les ressources BTS/LinkinPark dans l'environnement de jeu, l'animation de perte FullCombo, le bouton d'édition et les publicités de Beat Saber dans le menu principal
	 - Peut retirer les faux niveaux à 360° dans les niveaux standards.
	 - Peut retirer les publicités de Beat Saber dans le menu principal
	 - Peut modifier la disposition du menu principal pour une accéssibilité optimisée
	 - Peut automatiquement retirer l'accumulation de logs de votre dossier de jeu pour le garder propre(possibilité de régler le nombre de fichiers à garder avant suppression).
	 - Peut associer des touches du clavier pour pause/continuer/recommencer/stopper une musique avec l'option FPFC
 - **MenuMusic:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#menu-music))
	 - Remplace la musique ambiante du menu principal par une musique !
	 - Joue n'importe quelle musique provenant de vos musiques custom ou votre propre selection de musique !
	 - L'interface du lecteur s'affiche dans le menu de gauche avec les boutons Précédent/Aléatoire/Lecture/Pause/Suivant et avec un sélecteur de volume
	 - Supporte les fichiers **EGG/OGG**.
 - **Multiplayer+:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#multiplayer-plus)  
	 - Fonctionnalités de base comme les Parties rapides, la création de parties, l'utilisation d'un code d'invitation et la recherche de parties avec recherche de base
	 - Dans vos parties, vous pouvez changer le code de la partie, masquer et afficher le code, jouer jusqu'à 20 personnes (40 avec un patreon présent)
	 - Avec votre configuration de Multiplayer+, vous pouvez attribuer une permission au modérateur, au vip ou aux viewers pour afficher le code de la room avec la commande "!room"
	 - Support des musiques custom et de BeatSaver
	 - Supporte Score Saber et BeatLeader
	 - Peut désactiver l'envoi des scores
	 - Supporte les maps Noodle, Chroma et 360/90°
	 - Les avatars en jeu avec synchronisation des mouvements
	 - Une option dans vos room permet de cacher ou d'afficher tous les autres joueurs pendant une partie
 - **NoteTeaker:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#note-tweaker))   
	 - Des profils peuvent être créés et [ChatIntegrations](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-integrations) peut changer de profils
	 - Changer toutes les parties des notes comme les points (avec des slides ou non), les flèches, les arcs, l'echelle des notes ou des bombes
	 - Un aperçu de vos modifications se trouve sur le panneau de droite
	 - Masquer/Afficher les points sur les notes directionnelles
 - **SongChartVisualizer:** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#song-chart-visualizer))
	 - Prévisualisez la difficulté de la map avec un joli et beau graphique en jeu qui illustre les NPS (Notes par seconde).
	 - Niveaux à 90/360° supportés
	 - Beaucoup d'options de personnalisation (Couleurs, Legendes, Lignes pointillées ...).
 - **SongOverlay :** ([Documentation](https://github.com/hardcpp/BeatSaberPlus/wiki#song-overlay))
	 - Envoie des informations du jeu à certains overlay compatibles avec BS+ :
	 	- Version du jeu
		- Statut du jeu (menu, en jeu)
		- Informations sur la map avant de jouer une carte
		- Événements de pause ou de reprise
		- Informations sur score actuel

# **2 - Comment l'installer**

Avant d'installer le mod BeatSaberPlus, vous devez avoir les dépendances et librairies répertoriées au bas de cette partie. Vous pouvez installer ces dépendances avec [ModAssistant](https://github.com/Assistant/ModAssistant/releases)

1. Rejoinez mon serveur Discord par [ce lien](https://discord.gg/63ebPMC) et rendez-vous sur le salon <strong>Release</strong> dans <strong>Beat Saber Plus (BS+)</strong> pour télécharger la dernière version de BeatSaberPlus !   

	Note : Ce fichier est un fichier qui contient plusieurs fichiers. Il contient différents modules optionels mais ces modules dépendent du fichier **BeatSaberPlus.dll**. Les correctifs rapides peuvent être publiés dans ce canal. **Voir l'utilité et les fonctionnalités de chaque module en haut**

2. Extraire tous les fichiers ou les fichiers dont vous avez besoin dans le dossier **BeatSaber/Plugin**

3. Ouvrir Beat Saber et regardez le panneau de gauche qui contient le mod BeatSaberPlus. Cliquez dessus et vous pouvez voir quelque modules désactivé par défaut. Allez sur **setting** et activez/désactivez vos modules !

Pour configurer le le chat Twitch, rendez-vous sur la page [[FR] Basic Setup](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Basic-Setup)

**[LIRE LES NOTES DE MISE A JOUR ! 🥖](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Patchnotes)**

**Modules activés par défaut**  
 - Chat
 - Chat Emote Rain
 - Chat Integration Actions
 - Chat Request
 - Multiplayer+
 - Song Overlay

**Modules désactivés par defaut**  
 - Chat Integration
 - Game Tweaker
 - Menu Music
 - Note Tweaker
 - Song Chart Visualizer

**Dependances**  
	 - SongCore [https://github.com/Kylemc1413/SongCore](https://github.com/Kylemc1413/SongCore)  
	 - BeatSaberMarkupLanguage [https://github.com/monkeymanboy/BeatSaberMarkupLanguage](https://github.com/monkeymanboy/BeatSaberMarkupLanguage)  
**Licences**

<details><summary>BSML</summary>
<p>

MIT License

Copyright (c) 2019 David L

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</p>
</details>




<details><summary>ChatCore</summary>
<p>

MIT License

Copyright (c) 2020 Brian Weber

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</p>
</details>




<details><summary>EnhancedStreamChat</summary>
<p>

MIT License

Copyright (c) 2020 brian91292

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</p>
</details>



<details><summary>Mirror</summary>
<p>

MIT License

Copyright (c) 2015, Unity Technologies
Copyright (c) 2019, vis2k, Paul and Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

</p>
</details>



<details><summary>Websocket-Sharp</summary>
<p>

MIT License

Copyright (c) 2020 Brian Weber

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</p>
</details>

# **3 - Modules**

## **Chat**
Voyez tous les éléments de votre chat Twitch en jeu comme les points de chaine, les bits et plus encore !

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Chat)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat)

## **Chat Emote Rain**
Créez une pluie d'emotes dans votre jeu et personnalisez-la !

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Chat-Emote-Rain)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Emote-Rain)

## **Chat Request**
Le module de Chat Request permet à vos viewers de vous envoyer des maps grace au chat Twitch. Lorsque la request est effectuée, elle est mise en file d'attente. Le streamer n'a qu'à ouvrir la file d'attente et cliquer sur la musique pour la télécharger et jouer la map.

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Chat-Request)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Request)

<!--
Si je ne dis pas de bêtises, c'est à retirer
> ### **Chat Request - OBS Integration**
> [English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Chat-Request#6---obs-integration)
> [Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Request#6---int%C3%A9gration-obs)
-->

## **Chat Integrations**
Ce plugin contient quelques événements et actions pour les interactions viewers à streamers. Les viewers peuvent effectuer quelques interactions dans le chat pour que l'action s'effectue en jeu

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Chat-Integrations)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Chat-Integrations)

## **Game Tweaker**
Ce module vous permet de personnaliser votre expérience de jeu, personnaliser et retirer des fonctionnalités de base du jeu

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Game-Tweaker)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Game-Tweaker)

## **Multiplayer Plus**
Encore en développement, un magnifique mod arrive !

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Multiplayer-Plus)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Multiplayer-Plus)

## **Menu Music**
Ce module vous permet de remplacer la musique ambiante du jeu par une musique personnalisé ou de votre liste de musique custom

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Menu-Music)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Menu-Music)

## **Note Tweaker**
Ce module vous permet de faire des changements à propos de n'importe quel partie des notes(flèches, dots, bombs,...)

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Note-Tweaker)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Note-Tweaker)

## **Song Chart Visualizer**
This module make a little graph for you to see the map difficulty in time when you playing songs  

[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Song-Chart-Visualizer)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Song-Chart-Visualizer)

## **Song Overlay**
[English](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Song-Overlay)
[Français](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-Song-Overlay)

# **Pour d'autres questions, voir le FAQ [ICI](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BFR%5D-FAQ)**