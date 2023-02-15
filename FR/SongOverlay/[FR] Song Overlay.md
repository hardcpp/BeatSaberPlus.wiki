[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)

# SongOverlay
Envoie les informations du jeu à des overlay BS+ compatibles :
- Version du jeu
- État du jeu (menu, en train de jouer)
- Infos de la carte avant de jouer une carte
- Événements de pause ou de reprise
- Événements de score (format JSON)

Ce module crée un WebSocket qui peut être utilisé avec BeatSaberPlus

Pour se connecter au WebSocket, veuillez utiliser l'adresse suivante : `ws://localhost:2947/socket`

## Documentation du WebSocket
Le WebSocket envoie les informations suivantes :

- Infos de connexion initiale :
```json
{
    "_type": "handshake",
    "protocolVersion": 1,
    "gameVersion": "1.27.0_3631158313",
    "playerName": "PLAYER",
    "playerPlatformId": "PLATFORM_ID"
}
```
| Name | Description
|---|---|
| _type | Message type |
| protocolVersion | Type de message |
| protocolVersion | Version du protocole du système WebSocket |
| gameVersion | Version actuelle du jeu |
| playerName | Nom de l'utilisateur actuel |
| playerPlatformId | ID de l'utilisateur actuel (Steam/Occulus) |

<br/>
<hr/>
<br/>

- Game state events:
```json
{
    "_type": "event",
    "_event": "gameState",
    "gameStateChanged": "Menu"
}
```
| Name | Description
|---|---|
| _type | Type de message |
| _event | Type d'événement |
| gameStateChanged | État du jeu (Menu, Playing) |

<br/>
<hr/>
<br/>

- Resume events:
```json
{
"_type": "event",
"_event": "resume",
"resumeTime": 0.021484375
}
```
| Nom | Description |
| --- | --- |
| _type | Type de message |
| _event | Type d'événement |
| resumeTime | Temps à la reprise en seconde |

<br/>
<hr/>
<br/>

- Pause events:
```json
{
    "_type": "event",
    "_event": "pause",
    "pauseTime": 0.021484375
}
```
| Nom | Description |
| --- | --- |
| _type | Type de message |
| _event | Type d'événement |
| pauseTime | Temps à la pause |

<br/>
<hr/>
<br/>

- Map info events:
```json
{
    "_type": "event",
    "_event": "mapInfo",
    "mapInfoChanged": {
        "level_id": "BeThereForYou",
        "name": "Be There For You",
        "sub_name": "ft. Kinnie Lane",
        "artist": "Sedliv",
        "mapper": "",
        "characteristic": "Standard",
        "difficulty": "ExpertPlus",
        "duration": 171904,
        "BPM": 126.0,
        "PP": 0.0,
        "BSRKey": "",
        "coverRaw": "",
        "time": 0.021484375,
        "timeMultiplier": 1.0
    }
}
```
| Name | Description |
|--|--|
| _type | Type de message |
| _event | Type d'événement |
| mapInfoChanged.level_id | ID du niveau |
| mapInfoChanged.name | Nom de la chanson |
| mapInfoChanged.sub_name | Sous-titre de la chanson |
| mapInfoChanged.artist | Artiste de la chanson |
| mapInfoChanged.mapper | Auteur de la carte |
| mapInfoChanged.characteristic | Caractéristique de la difficulté (Standard, OneSaber, NoArrows, 360Degree) |
| mapInfoChanged.difficulty | Difficulté de la carte |
| mapInfoChanged.duration | Durée de la chanson en millisecondes |
| mapInfoChanged.BPM | Battements par minute de la chanson |
| mapInfoChanged.PP | Points de performance |
| mapInfoChanged.BSRKey | Clé BeatSaver |
| mapInfoChanged.coverRaw | Image de couverture brute |
| mapInfoChanged.time | Temps de la map en seconde |
| mapInfoChanged.timeMultiplier | Multiplicateur de temps |


<br/>
<hr/>
<br/>

- Score events:
```json
{
    "_type": "event",
    "_event": "score",
    "scoreEvent": {
        "time": 0.021484375,
        "score": 0,
        "accuracy": 1.0,
        "combo": 0,
        "missCount": 0,
        "currentHealth": 0.5
    }
}
```
| Name | Description |
|---|---|
| _type | Type de message |
| _event | Type d'événement |
| Score.time | Temps actuel de la map en seconde |
| Score.score | Score actuel |
| Score.accuracy | Précision multipliée actuelle |
| Score.combo | Combo actuel |
| Score.missCount | Nombre de mauvaises coupes et de ratés |
| Score.currentHealth | Vie actuelle |

[Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)