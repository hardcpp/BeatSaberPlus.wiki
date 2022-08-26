[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)

todo...

<br/>

# **1 - Interface**
<picture style="display:flex;">
  <img alt="BeatSaberPlus_MultiplayerPlus_Interface1" src="Pictures/MultiplayerPlus/interface1.jpg"  width="500px">
</picture>
<picture style="display:flex;">
  <img alt="BeatSaberPlus_MultiplayerPlus_Interface2" src="Pictures/MultiplayerPlus/interface2.jpg"  width="500px">
</picture>

<br/>

# **2 - General settings**
<picture style="display:flex;">
  <img alt="BeatSaberPlus_MultiplayerPlus_SettingsLobby" src="Pictures/MultiplayerPlus/settingsLobby.jpg"  width="500px">
</picture>
<picture style="display:flex;">
  <img alt="BeatSaberPlus_MultiplayerPlus_SettingsGameplay" src="Pictures/MultiplayerPlus/settingsGameplay.jpg"  width="500px">
</picture>
<picture style="display:flex;">
  <img alt="BeatSaberPlus_MultiplayerPlus_SettingsAvatar" src="Pictures/MultiplayerPlus/settingsAvatar.jpg"  width="500px">
</picture>
<picture style="display:flex;">
  <img alt="BeatSaberPlus_MultiplayerPlus_SettingsCommands" src="Pictures/MultiplayerPlus/settingsCommands.jpg"  width="500px">
</picture>

<br/>

# **3 - Chat commands**
## User commands

### !room
`Example: !room`

Va afficher le code de la room actuelle

<br/>

# **4 - OBS integration (Room code)**
1. Dans OBS, ajouter une source Text (GDI+).
2. Dans les propriétés de la nouvelle source, actievr "Lire à partir d'un fichier" et sélectionne rle fichier dans ce repertoire:
```
<Votre-Installation-De-Beat-Saber>/UserData/BeatSaberPlus/MultiplayerPlus/RoomCode.txt
```
3. Editer les propriétés visuelles comme vous voulez

<br/>

**Configuring the content of the text file**

Trouver le fichier BeatSaberPlus.ini dans votre dossier UserData dans votre installation de BeatSaber.
```
<Votre-Installation-De-Beat-Saber>/UserData/BeatSaberPlus/MultiplayerPlus/Config.json
```

Dans ce fichier, il y a une ligne que vous pouvez éditer:

Propriété | Description | Exemple
------------ | ------------- | -------------
RoomCodeFormat | Formatting of message | Current room code %c

Dans le format, vous pouvez spécifier des variables.

| Variables | Description | Exemple |
|---|---|---|
| %c | Code of the room | GUV87 |

Par exemple, vous pouvez modifier le format comme ceci:

```json
"RoomCodeFormat": "Current room code %c",
```

et le texte du fichier s'affiche comme ceci:

```
Current room code GUV87
```

<br/>

# **5 - OBS integration (Leaderboard overlay)**

**Obtenir le lien de l'overlay**

Prenez l'overlay de votre choxi, par exemple depuis :
–	[https://theblackparrot.me/bs/#overlays](https://theblackparrot.me/bs/#overlays) (TheBlackParrot)
–	[https://github.com/HyldraZolxy/BeatSaber-Overlay#beatsaber-overlay](https://github.com/HyldraZolxy/BeatSaber-Overlay#beatsaber-overlay) (HyldraZolxy)

Suivez les étapes pour la configuration de l'overlay afin qu'il ressemble à ce que vous souhaitez (Echelle, position, ...) et copiez le lien donné

**Ajouter au logiciel de stream**

Dans votre logiciel de streaming ( OBS, Streamlabs, …) ajoutez une nouvelle source de navigateur dans la source de la scène désiré et collez le lien obtenu depuis l'étape précédente

La résolution de l'overlay doit correspondre à la résolution de sortie du stream : 1920x1080 si votre stream est en 1080p, 1080x720 si votre stream est en 720p, etc...

Exemple :  

<picture style="display:flex;">
  <img alt="BSP_OBS_SETUP" src="/Pictures/MultiplayerPlus/BSP_OBS_SETUP.png"  width="500px">
</picture>

IMPORTANT : Ne touchez pas à la customisation du css, cela peut faire disfonctionner l'overlay ou causer des soucis d'affichage

**Vous êtes prêt pour continuer !**  

Vous pouvez tester si cela fonctionne en lançant votre jeu et en vérifiant dans votre logiciel de streaming avec la source du navigateur actif

<br/>

# **6 - Websocket protocol**

**Endpoint**

Le serveur du websocket commencera à écouter lorsque le jeu démarrera
```
ws://localhost:2948/socket
```

**Handshake**

Quand un client se connecte, il reçoit un paquet handshake avec les informations suivantes
```json
{
   "_type":"handshake",
   "ProtocolVersion":1,
   "GameVersion":"1.24.0",
   "LocalUserName":"HardCPP",
   "LocalUserID":"76561198025265829"
}
```

| Nom | Description
|---|---|
| _type | Le type de message |
| ProtocolVersion | La version du protocole du système d'overlay |
| GameVersion | La version actuelle du jeu |
| LocalUserName | Le nom d'utilisateur actuel |
| LocalUserID | ID d'utilisateur actuel (Steam/Occulus) |

<br/>
<hr/>
<br/>

**RoomJoined**
```json
{
   "_type":"event",
   "_event":"RoomJoined"
}
```
| Nom | Description
|---|---|
| _type | Le type de message |
| _event | Le type d'event |

<br/>
<hr/>
<br/>

**RoomLeaved**
```json
{
   "_type":"event",
   "_event":"RoomLeaved"
}
```
| Nom | Description
|---|---|
| _type | Le type de message |
| _event |  Le type d'event  |

<br/>
<hr/>
<br/>

**RoomState**
```json
{
   "_type":"event",
   "_event":"RoomState",
   "RoomState":"SelectingSong"
}
```
| Name | Description
|---|---|
| _type | Le type de message |
| _event | Le type d'event |
| RoomState | Statut de la room |

<br/>

Enum RoomState:
| Name | Description
|---|---|
| None | Statut null par défaut |
| SelectingSong | Joueurs étant dans le lobby pour sélectionner une musique |
| WarmingUp | Joueurs en téléchargement ou en chargement de map |
| Playing | Au moins un joueur joue encore |
| Results | Le lobby est en mode résultats  |

<br/>
<hr/>
<br/>

**PlayerJoined**
```json
{
   "_type":"event",
   "_event":"PlayerJoined",
   "PlayerJoined":{
      "LUID":1,
      "UserID":"76561198025265829",
      "UserName":"HardCPP"
   }
}
```
| Nom | Description
|---|---|
| _type | Le type de message |
| _event |  Le type d'event  |
| PlayerJoined.LUID | ID de session server pour le joueur qui a rejoint |
| PlayerJoined.UserID | ID d'utilisateur (Steam/Occulus) du joueur qui a rejoint |
| PlayerJoined.UserName | Le nom d'utilisateur du joueur qui a rejoint |

<br/>
<hr/>
<br/>

**PlayerLeaved**
```json
{
   "_type":"event",
   "_event":"PlayerLeaved",
   "PlayerLeaved":{
      "LUID":1
   }
}
```
| Nom | Description
|---|---|
| _type | Le type de message |
| _event | Le type d'event |
| PlayerLeaved.LUID | ID de session server pour le joueur qui a quitté |

<br/>
<hr/>
<br/>

**Score**
```json
{
   "_type":"event",
   "_event":"Score",
   "Score":{
      "LUID":1,
      "Score":42,
      "Accuracy":0.9565,
      "Combo":17,
      "MissCount":36,
      "Failed":true,
      "Deleted":false
   }
}
```
| Nom | Description
|---|---|
| _type | Le type de message |
| _event | Le type d'event |
| Score.LUID | ID de session server pour le joueur |
| Score.Score | Le score actuel |
| Score.Accuracy | Précision multipliée actuelle |
| Score.Combo | Combo actuelle |
| Score.MissCount | Le nombre de miss et de mauvais cut pour le joueur |
| Score.Failed | Le joueur a-t-il raté la map? |
| Score.Deleted | Le joueur a-t-il quitté la map? |

<br/>
<hr/>
<br/>

[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)