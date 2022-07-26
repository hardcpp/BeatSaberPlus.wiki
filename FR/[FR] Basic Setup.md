[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki/Home-FR.md)
#BeatSaberPlus (BS+)

## **Configuration de base**
Lorsque vous lancez votre jeu avec le mod Beat Saber Plus pour la première fois, une page avec ce lien s'ouvre **http://localhost:8339/**(voir l'image ci-dessous)  
IMPORTANT Beat saber doit-être ouvert pour que cette page fonctionne et si vous avez seulement le fichier BeatSaberPlus, cette page ne se lancera pas. Vous devez avoir un des plugin Twitch comme les fichiers **[Chat](https://github.com/hardcpp/BeatSaberPlus/wiki#chat), [ChatEmoteRain](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-emote-rain), [ChatRequest](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-request), et [ChatIntegrations](https://github.com/hardcpp/BeatSaberPlus/wiki#chat-integrations)** pour que cela fonctionne
<picture>
  <img alt="BeatSaberPlus_Twitch_link" src="/BSP/BeatSaberPlus.wiki/Pictures/BeatSaberPlus_Twitch_link.png" width="400px">
</picture>
Vous avez 3 parties sur cette page

#### Etape 1  
Cliquez sur **Get new Token** and an another tab opens.
2 possibilités :
 - Si vous n'êtes pas connectés à Twitch, un formulaire de connection à Twitch apparait. Connectez-vous avec ce formulaire et lorsque vous êtes connecté, vous serez renvoyé sur la page précédente de BS+. L'Oauth[^1] id sera complété
- Lorsque vous êtes déjà connecté à votre compte Twitch, l'identifiant Oauth est complété automatiquement

NOTE : Avec le Chat Request, n'utilisez pas votre compte de stream, mais utilisez un autre compte pour donner une sécurité supplémentaire (avec les autorisations de modérateur et d'éditeur). Le compte utilisé sera votre bot.
Si vous utilisez votre compte de stream, vous disposez d'un bouton de sécurité dans le Chat Request pour protéger votre compte et votre diffusion des utilisateurs mal intentionnés
#### Etape 2
Dans la partie **Twitch Channels**, vous pouvez ajouter plusieurs chaines Twitch. Les chaines ajoutés sont donc surveillés par le bot. Vous pouvez les retirer à tout moment par le biais de cette page.
Lorsque vous ajoutez votre première chaine dans **Channel 1**, une seconde entrée apparait quand votre premier entrée est complété. Vous n'êtes pas obligé de compléter cette deuxième entrée
#### Etape 3
Lorsque la configuration de votre bot est terminé, vous pouvez vérifier si vous voulez que la page web se lance au démarrage de Beat Saber avec **Launch Web App On Startup** et cliquez sur **Save** pour sauvegarder vos changements

[^1]: L'Oauth id est un identifiant unique permettant au bot de se connecter au compte Twitch associé

[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki/Home-FR.md)