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
2. Dans les propriétés de la nouvelle source, actievr "Read from file" et sélectionne rle fichier dans ce repertoire:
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

Property | Description | Example
------------ | ------------- | -------------
RoomCodeFormat | Formatting of message | Current room code %c

Dans le format, vous pouvez spécifier des variables.

| Variables | Description | Example |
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

1. Dans OBS, ajouter une source Navigateur.
2. todo...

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

| Name | Description
|---|---|
| _type | Message type |
| ProtocolVersion | Protocol version of the overlay system |
| GameVersion | Current version of the game |
| LocalUserName | Current user name |
| LocalUserID | Current user ID (Steam/Occulus) |

<br/>

**RoomJoined**
```json
{
   "_type":"event",
   "_event":"RoomJoined"
}
```
| Name | Description
|---|---|
| _type | Message type |
| _event | Event type |

<br/>

**RoomLeaved**
```json
{
   "_type":"event",
   "_event":"RoomLeaved"
}
```
| Name | Description
|---|---|
| _type | Message type |
| _event | Event type |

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
| Name | Description
|---|---|
| _type | Message type |
| _event | Event type |
| PlayerJoined.LUID | Server session ID for the player who joined |
| PlayerJoined.UserID | User ID (Steam/Occulus) of the player who joined |
| PlayerJoined.UserName | User name of the player who joined |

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
| Name | Description
|---|---|
| _type | Message type |
| _event | Event type |
| PlayerLeaved.LUID | Server session ID for the player who leaved |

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
| Name | Description
|---|---|
| _type | Message type |
| _event | Event type |
| Score.LUID | Server session ID for the player |
| Score.Score | Current score|
| Score.Accuracy | Current multiplied accuracy |
| Score.Combo | Current combo |
| Score.MissCount | Miss & bad cut count for the player |
| Score.Failed | Did the player failed the map? |
| Score.Deleted | Did the player quitted the map? |

<br/>

[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)