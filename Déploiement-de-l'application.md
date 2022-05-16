# Choix du serveur d'hébergement
<!---
[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]
--->
Comme serveur d'hébergement nous avons opté pour [firebase](https://firebase.google.com/) qui héberge la partie frontend de notre application en nous fournissant directement un domaine et en sécurisant directement le site web en https disposible via ce lien https://car-rental-345808.web.app/

Comme on peut le voir firebase implémente directement l'https au niveau de notre site ce qui ammène une couche supplémentaire de sécurité.

L'hébergement du site est gratuit tant que la taille de notre application ne dépasse pas la limite qu'ils imposent. Ils nous garantie ainsi l'accéssibilté peut importe la localisation et implémente des métriques qui nous permet de surveiller le traffic sur notre site. 

# Configuration du serveur

Shéma explicatif de la configuration du serveur

![securisation](https://user-images.githubusercontent.com/74672498/167414248-5b76d699-d6d2-4d7c-bdb9-073566b28177.png)


## FrontEnd

Pour la configuration du serveur d'hébergement du frontend il est totalement controlé par le site firebase hosting. 

On transmet juste les fichiers de building ainsi que les images et ressources nécessaires au fonctionnement dans la partie hosting de firebase et à chaque mise à jour il remplace les fichiers de build par les fichiers mis à jour.

![firebase_deploiement](https://user-images.githubusercontent.com/74672498/167405036-419c6786-33cc-4b9d-899e-f54eb713bc1a.png)

## BackEnd 

Pour ce qui est de l'hébergement de la partie backend de l'application on utilise un VPS accessible sur une adresse IP. le frontEnd fait appel à la partie backend via l'ip du VPS accessible en public sur un port spécifique. Le BackEnd contacte la base de données via l'ip du VPS sur le port de la base de donnée protégé bien sûr par un firewall.

configuration: 

1. Faire un pull automatique de la branche master à chaque mise à jour de l'application (push / pull request)

2. Le serveur est automatiquement mis à jour via nodemon :
 
````
nodemon server
``` 

- Sécurité base de données: Dans la configuration de la base de données, on autorise que l'ip du VPS qui est le seul à pouvoir contacter la base de données via le port postgres.

Ci joint le fichier de configuration pour la base de données: 

```
# Database administrative login by Unix domain socket
local   all             postgres                                peer
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# IPv4 local connections:
host    all             all             <IP du VPS>          md5
# IPv6 local connections:
host    all             all             ::1/128                 md5
```
 
# Technique de déploiement
<!---
[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]
--->
Le code est automatiquement build et déployer sur firebase lorsqu'on effectue un push ou une pull request sur la branche principale [master](https://github.com/CardinPatson/Car_Location) de notre application. Etant donné que l'on ne travaille pas directement sur la branche master car elle à été défini comme branche de production, On essaie au mieux de review le code qui doit être ajouter sur celle ci afin d'éviter des crash sur la production.

Voici quelques étapes qui peuvent conduire au déploiement

1. Un fonctionnalité a été implémenté et éprouvé sur une autre branche et est prête à être ajouté à l'application.

2. Une pull request est éffectuée sur la branche master

3. Après une review et une potentielle résolution de conflit sur la branche master, le code est mergé sur celle ci.

4. Les tests automatiques sont d'abord effectués sur la branche master grâce au [fichier de test yml](https://github.com/CardinPatson/Car_Location/blob/master/.github/workflows/integration-test.yml).

5. Un build de l'application est déclenché via le second fichier yml ([firebase-hosting-merge.yml](https://github.com/CardinPatson/Car_Location/blob/master/.github/workflows/firebase-hosting-merge.yml#L37)) 

6. Le déploiement automatique sur firebase est ensuite déclenché grâce au même fichier yml sur la ligne 38 ([firebase-hosting-merge.yml](https://github.com/CardinPatson/Car_Location/blob/master/.github/workflows/firebase-hosting-merge.yml#L38))

Schema procedural:

![deploiement](https://user-images.githubusercontent.com/74672498/167361443-77ad8f72-8314-4b2d-bd03-5ce90d740b3f.png)


Les outils qui sont donc principalement utilisés dans ces étapes sont : 

- La fonctionnalité de hosting de firebase mis en place en quelques étapes : 
1. Installer firebase sur sa machine : `npm install -g firebase`
2. Créer une application firebase : Rendez vous sur le site officiel de firebase et créez votre application .
3. Activez le hosting sur le site de firebase
5. Builder l'application : `npm run build`
4. Liez votre application à celle créez sur le site de firebase:
```bash
firebase init

#choisir votre application et activer le hosting via la ligne de commande

firebase deploy --only hosting
#déployer votre application sur firebase  
```
- Github Action qui nous ammène l'automatisation de tous le processus
- l'API Firebase qui nous permet de mettre à jour l'application lors de l'éxécution de l'action sur github 