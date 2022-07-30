[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)
# **Chat Module**  
Ce module de Beat Saber Plus peut afficher différents éléments dans Beat Saber comme les messages dans le chat, les points de chaine, les bits, les emotes(BBTV, FFZ, 7TV, Twitch Emotes/Cheermotes, emojis) and more
## General features
 - Affiche dans le jeu le chat de Twitch & Youtube (Patreons uniquement) (7TV & FFZ & BTTV support).
 - Affiche les abonnements, les follows, les raidd, les bits et les points de chaine
 - Twitch: Polls, Predictions(bets), HypeTrains
 - affiche le nombre de viewers.
 - Cache/affiche les messages commençant par "!"
 - Quelque options de personnalisation (Couleurs, grandeur, filtrage des messages pour le tts, cache des évènements spécifiques...).
## **Enable it**
Par défaut lors de votre premier lancement du module de Chat, il est activé par défaut
Si le module n'est pas activé, comme d'autres modules, vous devez l'activer dans **BeatSaberPlus -> Settings -> Chat**
## **Setup**

Si vous n'avez pas lié votre compte Twitch sur BeatSaberPlus, allez sur [[FR] Basic Setup](https://github.com/hardcpp/BeatSaberPlus/wiki/%5BEN%5D-Basic-Setup)

#### **Center panel**  
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Twitch_Chat_Center" src="Pictures/Chat/BeatSaberPlus_Chat_Center.png"  width="400px">
</picture>  
Sur ce panneau, vous pouvez personnaliser l'affichage de votre chat

 - **Width** : La hauteur de votre chat **(default:120) (min:80 | max:300)**
 - **Height** : La largeur de votre chat **(default:140) (min:80 | max:300)**
 - **Reverse Chat Order** : S'il est activé, les message du chat commenceront du haud vers le bas **(default:Off)**
 - **Opacity** : L'opacité de votre arrière plan du chat **0% -> Transparant and 100% -> Not transparant**
 - **Font size** : La taille de la police de votre texte **(default:3,40) (min:1 | max:10)**

#### **Right panel**
<picture style="display:flex;">
  <img alt="BeatSaberPlus_Chat_Right" src="Pictures/Chat/BeatSaberPlus_Chat_Right.png"  width="400px">
</picture>  
Sur ce panneau, vous pouvez personnaliser le comportement de votre affichage de chat

 - **Align with floor on move** : <!--When you move the chat with your hand, the chat align automatically -->
 - **Show lock icon for movement** :
  <picture style="display:flex;">
    <img alt="BeatSaberPlus_Chat_lock" src="Pictures/Chat/BeatSaberPlus_Chat_lock.png"  width="30px">
  </picture>Vous pouvez cacher/afficher l'icone de vérouillage de la position du chat avec cette option. Cette icone de vérouillage est en bas à droite de votre chat. S'il est grisé, vous pouvez bouger votre chat et s'il n'est pas grisé, vous pouvez bouger ce panneau **(default:on)
  Note:** Lorsque vous cachez cette icone, l'ancien statu de l'icone est gardé. Donc s'il est grisé avant que vous cachez l'icone de verrouillage, le chat pourra toujours bouger après que vous ayez caché cette icone

 - **Follow environement rotation** : Lorsque vous jouez des maps 90/360°, le chat peut vous suivre avec la rotation des notes **(default:On)**
 - **Show viewer count** :
  <picture style="display:flex;">
    <img alt="BeatSaberPlus_Chat_viewer_offline" src="Pictures/Chat/BeatSaberPlus_Chat_viewer_offline.png"  width="100px">
  </picture>Cette icone est à coté de votre chat en bas à droite. Lorsque vous être en streaming, vous pouvez afficher le nombre de viewers ici.
  **(default:on)**

 - **Filter viewers commands** : Les commandes de viewers commençant par "!" sont automatiquement cachés. Si votre bot est configuré avec "!" au début de ses phrases, il peut aussi être caché  **(default:Off)**
 - **Show follow events** : Les événements de suivi sont mis en évidence dans votre chat en jeu. Le nom du follower s'affiche **(default:On)**
 - **Show subscription events** : Les événements d'abonnement sont mis en évidence dans votre chat en jeu. Le nom de la personne s'étant abonné s'affiche **(default:On)**
 - **Show bit cheering events** : Les événements de bits sont mis en surbrillance dans votre chat en jeu. Le nom de a personne offrant des bits est affiché avec le nombre de bits **(default:On)**
 - **Show channel points event** : Les événements de points de chaine sont mis en évidence dans votre chat en jeu. Le nom du point de chaine est affiché avec le nombre de points **(default:On)**
 - **Filter broadcaster commands** : <!--The broadcaster commands like the bot answers are hidden-->


 Vous pouvez maintenant pleinement utiliser votre module !!
[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)