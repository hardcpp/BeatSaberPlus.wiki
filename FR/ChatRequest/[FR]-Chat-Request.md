[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)

Le module Chat Request permet aux spectateurs de request des maps au streamer directement dans son chat Twitch. Quand une request est effectuée, elle est ajoutée à la file d’attente. Le streamer n’a donc plus qu’à ouvrir la file d’attente et cliquer directement sur la request pour télécharger et jouer la map.

# **1 - Interface**
![](Pictures/ChatRequest/interface.jpg)

# **2 - Options générales**
![](Pictures/ChatRequest/settings_main.png)

## **User max request**
Nombre maximum de request en attente par personne dans le chat.

## **VIP bonus request**
Nombre de request supplémentaires qu’ont les VIP de la chaîne (cumulable avec le statut d’abonné).

## **Subscriber bonus request**
Nombre de request supplémentaires qu’ont les abonnés de la chaîne (cumulable avec le statut de VIP).

## **History size**
Taille de l’historique des request (garde en mémoire les [x] dernières maps request).

## **Play preview music if downloaded**
Joue un extrait de la musique, si la musique en question est téléchargée lors de la selection.

## **Give moderators power to manage queue**
Donne le droit aux modérateurs de modérer la file d’attente.

## **Queue command show count**
Nombre de musiques affichées lors de la commande « !queue »

## **Queue command cooldown seconds**
Délais (en secondes) avant de pouvoir utiliser de nouveau la commande « !queue »

# **3 - Options Filtres**
![](Pictures/ChatRequest/settings_filters.png)

## **NJS min**
Le NJS (Note Jump Speed) minimum pour qu'une map soit ajoutable à la queue. 
Recherche dans tous les modes de jeu et toutes les difficultés de la map si au moins une  des difficultés à le NJS supérieur au minimum demandé. 

## **NJS max**
Le NJS maximum pour qu'une map soit ajoutable à la queue.
Recherche dans tous les modes de jeu et toutes les difficultés de la map si au moins une des difficultées à son NJS en dessous du maximum demandé.

⚠️ Dans le cas où le NJS maximum et le NJS minimum sont activés simultanément, recherche dans tous les modes de jeu et toutes les difficultés de la map une difficulté avec un NJS supérieur au minimum demandé et un NJS inférieur au maximum demandé. 

## **NPS min**
Le NPS (Notes Par Secondes) minimum pour qu'une map soit ajoutable à la queue. 
Recherche dans tous les modes de jeu et toutes les difficultés de la map si au moins une  des difficultés à le NPS supérieur au minimum demandé. 

## **NPS max**
Le NPS maximum pour qu'une map soit ajoutable à la queue.
Recherche dans tous les modes de jeu et toutes les difficultés de la map si au moins une des difficultées à son NPS en dessous du maximum demandé.

⚠️ Dans le cas où le NPS maximum et le NPS minimum sont activés simultanément, recherche dans tous les modes de jeu et toutes les difficultés de la map une difficulté avec un NPS supérieur au minimum demandé et un NPS inférieur au maximum demandé. 

## **Duration max**
La durée maximum d’une map pour qu’elle soit ajoutable à la file d’attente.

## **Vote min**
Le pourcentage minimum de d’une map pour qu’elle soit ajoutable à la file d’attente.

## **Upload date min**
La date d’upload minimum d’une map pour qu’elle soit ajoutable à la file d’attente.

## **Upload date max**
La date d’upload maximum d’une map pour qu’elle soit ajoutable à la file d’attente.

# **4 - Commandes chat**

## !bsr
Permet de request une map (en y ajoutant le code de la map ou le nom de la map). 
Exemple : !bsr ff9
Exemple : !bsr Smooth Criminal

## !bsrhelp
Permet d’afficher un tutoriel rapide sur “Comment request une map”.

## !oops !wrongsong !wrong
Annule la dernière request.

## !queue
Affiche la liste des maps request non jouées avec la durée totale de la file d'attente.

## !queuestatus
Indique si la queue est ouverte ou fermée (et donc, si on peut ou non request), affiche le nombre de request et durée totale de la file d'attente.

## !link
Affiche le nom de la map actuellement (ou la dernière) jouée ainsi que le nom du mappeur. 
Le bot cherche ensuite si la map est disponible sur BeatSaver, si elle l’est il affichera dans un même temps le lien pour y accéder.

## !modadd
Action réservée aux modérateurs, request une map en ignorant les filtres et la blacklist.

## !att
Action réservée aux modérateurs, request une map directement en haut de la queue.

## !mtt
Action réservée aux modérateurs, déplace une request en haut de la queue (fonctionne uniquement avec le code de la map).

## !block
Action réservée aux modérateurs, permet de blacklist une map de la queue (fonctionne uniquement avec le code de la map). 

## !remove
Action réservée aux modérateurs, retire une request de la queue (fonctionne uniquement avec le code de la map).

## !open
Action réservée aux modérateurs, ouvre la queue (et permet donc de faire des request).

## !close
Action réservée aux modérateurs, ferme la queue (et empêche donc de faire des request).

# **5 - Fichier de base de données**
todo...

# **6 - Intégration OBS**
Avec le logiciel de diffusion (OBS, StreamLabs OBS, etc), il est possible d'ajouter une source textuelle pour afficher la queue. 

**Installation**

Ce guide utilise OBS, mais avec un logiciel similaire, les étapes devraient être semblables.

***Dans OBS***
1. Dans OBS, ajouter une source Text (GDI)+
2. Dans les propriétés de cette source, activer "Read from file" et sélectionner ce fichier ci-dessous:
```
<Your-BeatSaber-Installation-Path>/UserData/BeatSaberPlus/ChatRequest/SimpleQueue.txt
```
Ou celui la pour le status de la queue (ouvert / fermée)
```
<Your-BeatSaber-Installation-Path>/UserData/BeatSaberPlus/ChatRequest/SimpleQueueStatus.txt
```
3. Changer les les paramètres d'apparence à vos goûts

**Configurer le contenu du fichier text**

Trouver le fichier Config.json dans le dossier suivant dans votre installation de Beat Saber:
```
<Your-BeatSaber-Installation-Path>/UserData/BeatSaberPlus/ChatRequest/Config.json
```

Dans ce fichier, il y a deux lignes à modifier:


Propriété | Description | Exemple
------------ | ------------- | -------------
SimpleQueueFileCount | Nombre de chansons à montrer dans la queue | 10
SimpleQueueFileFormat | Formattage de la queue |  %i - [%k] %n
SimpleQueueStatusOpen | Message pour quand la queue est ouverte | Les requests sont ouvertes!
SimpleQueueStatusClosed | Message pour quand la queue est fermée | Les requests ne sont plus acceptées!

Dans la variable de formattage, plusieurs variables sont utilisables:

Variables | Description | Exemple
------------ | ------------- | -------------
%i | Index de la requête | 1
%n | Nom de la chanson de la requête | Say Fanfare!!
%m | Nom du mapper de la chanson | omotea
%r | Nom de la personne qui a fait la requête | Dbqt
%k | Clé BSR de la requête | 976b

Par exemple, il est possible paramètrer ainsi:
```json
"SimpleQueueFileCount": 3,
"SimpleQueueFileFormat": "%i - [%k] %n | %m demandé par %r"
```

et le fichier texte ressemblera à ceci:

```
1 - [976b] Say Fanfare!! | omotea demandé par Dbqt
2 - [25f] DM DOKURO – Reality Check Through The Skull | Rickput demandé par ThisPersonShouldBeBanned
3 - [129bf] Mope Mope | waika demandé par TrollChatViewer
```

[Retourner sur la page d'accueil du Wiki](https://github.com/hardcpp/BeatSaberPlus/wiki)