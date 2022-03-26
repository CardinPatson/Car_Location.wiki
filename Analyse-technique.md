# Architecture 

[Schéma représentant l'architecture de l'application Web]

![test](https://user-images.githubusercontent.com/71372371/158023979-8632bfe6-15a6-44cd-852f-5abd95db4e49.png)

## Explication du schéma de l'application web.

### 1. Le client intéragit avec le Frontend (point 1 et 2):

> Les pages de l'application web permettent d'informer le client en fournissant la page web proprement dite (point 2) et également de récupérer des informations qu'il aura données comme pour la réservation d'une voiture par exemple (point 1).

### 2. L'admin interragit avec le Frontend (point 9 et 10):

> Les pages utilisateurs sont visibles à l'admin pour des raisons de maintenance mais également des pages administratives qui lui permettent de maintenir l'état du site à jour. L'administrateur peut donner des informations au frontend (point 10) comme pour l'ajout de voiture par example et aussi en reçevoir comme l'affichage des pages (point 9).

### 3. Le frontend interragit avec l'API (point 3 et 4):

> Le frontend peut , grâce à l'API,  interragir avec le Backend , via le biai de endpoint ou point de terminaison, pour permettre au frontend d'initier des appels de ressources et des envois de ressources vers la DB.
Le frontend utilise le routage pour interragir avec l'API.

### 4. L'API interragit avec le backend (point 5 et 6):

> L'API peut rediriger les requêtes initiées par le frontend avec le endpoint (et donc par un utilisateur du site) , et les transformer en requête SQL proprement dites.
L'API utilise des requêtes HTPP (methodes POST, GET, etc) pour interragir avec le backend.

### 5. Le backend interragit avec la DB (point 7 et 8):

> Le backend peut, via des requêtes SQL insérer des données dans la DB (point 7) ou seulement en récupérer (point 8).

# Backend : NodeJS-Express

## 1. Justification du choix 

Express est un framework sortit en 2010, qui permet de construire des applications web basées sur nodeJS.
Grâce aux méthodes utilitaires http et de middleware qui sont à disposition, la création d'une API est simple et rapide.

## Avantages de **NodeJS-Express**:

- NodsJs-Express travaille en asynchrone ce qui lui permet de continuer son exécution et de ne pas devoir attendre qu'un module ai fini, 
- Il est fort utilisé dans les grandes entreprises, 
- Il possède une communauté très active de développeurs, 
- Il peut prendre en charge plusieurs requêtes du à sa caractéristique asynchrone, 
- Il intègre un serveur.


### Comparaison avec **PHP** (symfony):

- La caractéristique asynchrone d'Express lui procure une vitesse d'exécution et des performances plus importantes que PHP, 
- La courbe d'apprentissage de Symphony est extrêmement rude, en effet ce framework est connu pour être assez dur à comprendre,
- L'initialisation d'un projet avec Express est extrêmement simple et par extension plus simple qu'avec symfony,
- L'asynchronicité d'Express permet également une meilleur gestion des requêtes qu'avec Symphony.


### Comparaison avec **Django**:

- NodeJs offre la possibilité de travailler en asynchrone contrairement à Django,
- Cette caractéristique rend Express beaucoup plus rapide que Django,
- Express est plus adapté à des petits projets de développement contrairementà Django qui est plus utile et utilisé dans les grands pojets web,
- Beaucoup de module fonctionnant avec Django sont assez ancien et provoque parfois des problèmes compatibilité avec des modules plus récent. Ce problème est moins présent avec express.
- Express n'impose pas d'architecture spécifique pour les websApps, le développeur est libre de choisir (avec django on travaille avec le model MVT).


### Sources:

- [Point n°1 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)
- [Point n°2 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)
- [Point n°3 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)

## 2. Organisation du code


* `/backend` : accueillera tous les fichiers js et sql du backend de notre application
* `/controllers` : accueillera tous les fichiers js qui vont effectuer les requêtes vers la base de données et obtenir les reponses
* `/middlewares` : acceuillera tous les fichiers js qui vont vérifier les requêtes (ex authentification de l'utilisateur via token ) 
* `/routes` : acceuillera tous les fichiers js qui vont contenir nos routes et faire la liaison avec le dossier controller 
* `/app.js` : fichier d'initialisation de l'application express contient tous les middlewares pour effectuer des requêtes vers des routes
* `/server.js` : Fichier d'initialisation du server http  
* `/db.sql` :  Fichier sql de creation de la base de données postgresql
* `/db_dump.sql` : Fichier sql qui contient toutes les modifications effectué depuis le départ sur la base de données postgresql 
```
    /backend
        /controllers
            car.js
        /middleware
        /routes
            car.js
        app.js
        db.js
        db.sql
        db.dump.sql
        package.json
        package-lock.json
        server.js
```

## 3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

## 4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

L'API contient des points de terminaisons pour les utilisateurs et les voitures
Les Points de terminaison suivant déclenchent des requêtes vers la base de données. Dans le cas d'un problème, L'API renvoie une erreur 400. Ci-dessus les différents points de terminaison 

## Point de terminaison pour les voitures

### 1. Recupérer toutes les voitures

* ### Description
Tous les utilisateurs inscris ou non inscris pourra visualiser la liste de toutes les voitures disponibles dans la base de données. 

Le point de terminaison suivant déclenche une requête allant chercher toutes les voitures dans la DB et sera utilisé lors du chargement de la page /cars.

```
Get /api/cars
```

* ### [Paramètres](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#Paramètres)

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
|            |                    |                  |             |


* ### [Exemple de code](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#Exemple-de-code-1)

**Frontend ([@Axios](https://github.com/axios/axios#example))**

```js
Axios.get("https://localhost:3001/api/cars")
  .then((res)=>{
   console.log(res)
}).catch((err)=>{
   console.err(err)
})
```

**Réponse**
```
Status: 200 OK
```

```json
{
    "name" : "Audi RS3",
    "price" : 500,
    "brand": "Mercedes",
    "model": "Class A",
    "color": "Gray",
    "doors": 4,
    "boot_size": 150,
    "type": "suv",
    "energy": "essence",
    "is_automatic": true,
    "passengers": 5,
    "air_conditioning" : true,
    "description" : "exemple de description de voiture"
}
```

**Ressource introuvable**
```
Status: 404 Not Found
```

### 2. Recupérer des voitures sur base de la plage horaire

* ### Description
Tous les utilisateurs inscris ou non inscris pourront filter les voitures sur base de la plage horaire de location. 

Le point de terminaison suivant déclenche une requête allant chercher toutes les voitures dans la DB et sera utilisé lors du chargement de la page /cars.

```
Get /api/cars-slot?startDate="2022-04-12"&startHours="11:15"&endDate="2022-04-13"&endHours="12:20"
```
**Frontend ([@Axios](https://github.com/axios/axios#example))**

```js
Axios.get("https://localhost:3001/api/cars-slot")
  .then((res)=>{
   console.log(res)
}).catch((err)=>{
   console.err(err)
})
```
* ### [Paramètres](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#Paramètres)

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
| `accept`      |        string        |      headers |            |

### 3. Recupérer des voitures sur base de la marque et du modèle

* ### Description
Tous les utilisateurs inscris ou non inscris pourront filtrer les voitures sur base de la marque et du modèle de la voiture. 

Le point de terminaison suivant déclenche une requête allant filtrer les voitures dans la DB sur base des critères reçus il sera utilisé lors dans la page /cars lorsque seul la marque et le modèle ont été ajuster par l'utilisateur au niveau du pannel des filtres dans la page /cars.

```
Get /api/cars-brand?brand="mercedes"&model="classe 1"
```

* ### [Paramètres](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#Paramètres)

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
| `accept`      |        string        |      headers |            |

**Frontend ([@Axios](https://github.com/axios/axios#example))**

```js
Axios.get("https://localhost:3001/api/cars/getBrandCars")
  .then((res)=>{
   console.log(res)
}).catch((err)=>{
   console.err(err)
})
```
### 4. Recupérer des voitures sur base de la plage horaire, de la marque et du modèle

* ### Description
Tous les utilisateurs inscris ou non inscris pourront filtrer les voitures sur base de la plage horaire de location en plus de la marque et du modèle. 

Le point de terminaison suivant déclenche une requête filtrant les voitures dans la DB sur base des critères entré par l'utilisateur il sera utilisé lors du clique sur le bouton de filtre dans la page /cars (L'utilisateur ayant ajusté la marque, le modèle et la plage de location).

```
Get /api/cars-slot-brand?startDate="2022-04-12"&startHours="11:15"&endDate="2022-04-13"&endHours="12:20"&brand="mercedes"&model="classe 1"
```

* ### [Paramètres](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#Paramètres)

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
| `accept`      |        string        |      headers |            |

**Frontend ([@Axios](https://github.com/axios/axios#example))**

```js
Axios.get("https://localhost:3001/api/cars/getSlotBrandCars")
  .then((res)=>{
   console.log(res)
}).catch((err)=>{
   console.err(err)
})
```

### 4. Ajouter une voiture 

* ### Description
L'insertion des voitures n'est effectué que par l'administrateur du site

Le point de terminaison suivant déclenche une requête inserant une voiture dans la DB et sera utilisé lors du clique sur le bouton de soumission du formulaire d'insertion dans la la page /addCars visible que par l'administrateur.

```
POST /api/car
```

* ### Paramètres

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
| `accept`      |        string        |      headers |      Le type de contenu qu'accepte la requête Application/json      |
| `name`       |        string        |      query    |        Nom descriptif du véhicule        |
| `price`       |        float        |      query    |        **obligatoire**   Prix de location par jour     |
| `brand`       |        string        |      query    |     **obligatoire**      Marque du véhicule      |
| `model`       |        string        |      query    |         **obligatoire**   Modèle du véhicule     |
| `color`       |        string        |      query    |           **obligatoire**  Coloration du véhicule    |
| `doors`       |        integer        |      query    |        **obligatoire**    Nombre de porte du véhicule     |
| `boot_size`       |        integer        |      query    |     **obligatoire**  La taille du coffre de la voiture en kg          |
| `type`       |        string        |      query    |         **obligatoire** Ex : SUV, Electrique , etc..       |
| `energy`       |        string        |      query    |        **obligatoire**   Le type d'energie que consomme le vehicule (Essence, diesel, ...)      |
| `is_automatic`       |        boolean        |      query    |     **obligatoire**  Permet de spécifier si la voiture est automatique ou manuel          |
| `passengers`       |        integer        |      query   |           **obligatoire**   Nombre de passager que peut supporter le véhicule   |
| `air_conditionning`       |        boolean        |      query    |       **obligatoire**   Spécifie si le véhicule est doté d'une air conditionné       |
| `description`       |        string        |      query    |      Texte permettant de décrire brievement le véhicule a rajouter          |

* ### [Exemple de code](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique/#exemple-de-code-2)

**Frontend**

```js
axios.post('/api/car', data {
    headers : { '
    "Content-Type": 'Application/json'
    }
  })
  .then((response)=> {
    console.log(response);
  })
  .catch((error)=> {
    console.log(error);
  });
```


**Réponse**
```
Status: 200 OK
```

**Ressource introuvable**
```
Status: 404 Not Found
```


### 5. Ajouter des images de véhicule 

* ### Description
L'insertion des images de véhicules n'est effectué que par l'administrateur du site

Le point de terminaison suivant déclenche une requête inserant des images de véhicules dans la table des images et sera utilisé lors du clique sur le bouton de soumission du formulaire d'insertion dans la la page /addCars visible que par l'administrateur.

```
POST /api/car-images/
```

* ### Paramètres

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
| `accept`      |        string        |      headers |      Le type de contenu qu'accepte la requête multipart/form-Data      |
| `name`       |        string        |      query    |        Nom descriptif du véhicule        |

### 6. Mise à jour d'une voiture dans la base de données

```
POST /api/cars/updateCars
```

* ### Paramètres

| Name          |     Type        |      Dans   |   Description |
|------------|:------------------:|:----------------:|:------------|
| `accept`      |        form        |      headers |   Precision sur le type de contenu qu'accepte la requête         |

* ### [Exemple de code](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique/_edit#exemple-de-code-2)

**Frontend**

```js
Axios.post("https://localhost:3001/api/cars/updateCars").then((res)=>{
  //console.log(res) 
}).catch((err)=>{
  //console.err(err)
})
```

**Réponse**

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : PostgreSQL

1. Justification du choix

* DB Relationnelle : Puisque les données doivent être ordonnées et structurées et que des relations doivent exister entre les différentes données, il est essentiel d’utiliser une base de données SQL afin de garantir l’organisation de ces dernières.

Ainsi nous avons dû choisir entre MySQL et PostgreSQL, ce sont les deux BDD relationnelles les plus utilisées, nous avons fini par choisir PostgreSQL pour les raisons suivantes:
* Type de données avancé : PostgreSQL supporte les types MySQL et ajoute des types plus avancés tels que JSON, Array, ... Alors que pour avoir une relation 1-N, on devrait normalement créer une table supplémentaire.
* Réplication : PostgreSQL permet d'avoir 2 ou plusieurs bases de données répliquées, pour avoir le Load-Balancing et la redondance.
* Performance en concurrence: PostgreSQL est optimisée pour les requêtes parallèles, notamment la lecture par index. Étant donné que sur une application web on aurait des connexions simultanées pour chaque utilisateur, cette optimisation est nécessaire.
* Légèreté & performance : une base de données légère convient plus à notre hébergement client et mutualisé. PostgreSQL est moins vorace que ses concurrents, tant pour la RAM que pour le CPU. Malgré sa faible consommation de RAM, il demeure très performant par rapport à MySQL.
[Source](https://itnext.io/benchmark-databases-in-docker-mysql-postgresql-sql-server-7b129368eed7)
* Odoo l'utilise ;)

PostgreSQL jouit d’une solide réputation en matière de fiabilité, de robustesse des fonctionnalités et des performances.

Schéma de notre base de données :
![](https://github.com/CardinPatson/Car_Location/blob/master/DB_schema.png)

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend : ReactJS

## Qu'est ce que REACT ?

React est une bibliothèque Javascript frontend open source créé par Facebook en 2013. L'objectif principal de cette librairie est de faciliter la création d'applications Web d'une seule page.

## 1. Justification du choix du framework JS

Permet de créer des interfaces utilisateur ou des composants d’interface utilisateur rapides et interactifs pour les utilisateurs d’applications web et mobiles.

**DOM Virtuel** : générer le DOM ("Document Object Model", structure des éléments qui sont générés dans le navigateur web lors du chargement d’une page) de manière dynamique, ce qui nous permet de visualiser les changements de données sans devoir recharger/render à nouveau la page entière, mais seulement le composant qui a été mis à jour.

**Grande communauté** : soutenu par une large communauté, ce qui nous permet d’avoir un grand nombre de libraires disponibles.

**Composants réutilisables** : Elle est constituée de composants qui sont réutilisables, ce qui rend l’application plus évolutive et plus facile à maintenir car les erreurs se produisent dans la fonctionnalité du composant lui-même.

Ces avantages permettent d’améliorer l’expérience de l’utilisateur lors de la navigation dans l’application web, la rapidité du chargement des pages et facilitent la maintenance de l’application.



- On travaille avec des composants indépendants
- Programmation orienté composant 
- Fortement utilisé en entreprise
- Large communauté => source = [Point n°5 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)

### React vs Vue
- React est une bibliothèque or Vue est un framework
- React permet une manipulation du DOM, D'architecturer ses composants et de manager leurs états ce qui permet plus de liberté aux developeurs
- Vue évolue de plus en plus rapidement et est presque au même niveau que react grâce à sa communauté et ses nombreuses bibliothèques tierces.
- React à un style de programmation fonctionnelle : l'état des composants reste immuable or dans vue la mutation de l'objet d'état est possible et déclenche à chaque fois un nouveau rendu de l'interface.

### React vs Angular

- React est une bibliothèque javascript construit à l'aide du JSX or Angular est un framework javascript construit à l'aide de typescript
- Angular est connu pour son ancienneté donc il a une version bien plus stable comparé à réact sortie tout récemment
- React est une bibliothèque or Angular est un framework 


### Sources
- [Point n°6 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)
- [Point n°7 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)
- [Point n°8 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)


## 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Nous avons opté pour le css la bibliothèque [style-components](https://styled-components.com/) qui se rapproche plus du preprocesseur [scss](https://sass-lang.com/) et nous permet d'écrire en même temps du css dans du javascript et inversement du javascript dans du css afin de faciliter la mise en oeuvre de certains styles complexe.

### Comporaison par rapport à [react-bootstrap](https://react-bootstrap.github.io/)

* Meilleur contrôle sur le style de nos composants.Avec [styled-component](https://styled-components.com/) nous ne dépendont pas de style externe comme avec [react-bootstrap](https://react-bootstrap.github.io/).
* Plus grande croissance. Styled components dispose d'une communauté 2 fois plus croissance que react-bootstrap
**Inconvénient**
* Plus de code à écrire. Contrairement à bootstrap qui nous simplifi le code, [styled-component](https://styled-components.com/) demande une meilleur maitrise du css et du javascript


Source => [Point n°9 de la bibliographie](https://github.com/CardinPatson/Car_Location/wiki/Bibliographie)

### Comparaison par rapport au [scss](https://sass-lang.com/)

* styled component est inspiré très fortement du scss mais le fait qu'il peut être combiné avec du js lui procure une performance un peu plus élevé  

## 3. Organisation du code

* `/frontend` : accueillera tous les dossiers et fichiers js du frontend de notre application
* `/frontend/public` : acceuillera tous les dossiers et fichiers utilisé par toute l'application
* `/frontend/public/images` : accueillera toutes les images et icônes qui seront utilisées sur l'interface de l'application
* `/frontend/src` : acceuillera tous les dossiers et fichiers js qui vont contenir le code source de notre application
* `/frontend/src/action` : acceuillera tous les fichiers js qui vont non seulement définir nos actions pour effectuer des requêtes sur le backend mais aussi contenir le code pour effectuer des requêtes vers le backend. 
* `/frontend/src/app` : Contient le code qui va contenir la logique [redux](https://redux-toolkit.js.org/) pour conserver l'état de nos composants react. 
* `/frontend/src/components` :  Contient tous les composants [react]() de notre application : les composants administrateurs et clients
* `/frontend/src/reducer` : Contient les fichiers ([reducteurs](https://redux-toolkit.js.org/api/createReducer)) qui vont nous permettre de modifier l'état de nos composants react à chaque nouvelles actions ex : lors du clique sur un bouton incrémenter, c'est dans ce dossier que l'état de la valeur va être modifié. 
```
    /frontend
        /public
            car.js
        /src
            /action
                actionTypes.js
                carAction.js
            /app
                store.js
            /components
                /admin
                    ...
                ...
            /reducer
                carReducer.js
                index.js
                userReducer
        App.js
        index.js
        index.css
```
## 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### Page d'affichage des voitures
![Screenshot_20220319_125932](https://user-images.githubusercontent.com/74672498/159120226-ee5b8f18-ec28-46da-9576-641a416e40dd.png)

### Page d'accueil du site
![Screenshot_20220319_130119](https://user-images.githubusercontent.com/74672498/159120506-ac4a6337-f66b-4b31-a39d-fc567decb844.png)

### Page d'ajout des voitures
![Screenshot_20220319_130217](https://user-images.githubusercontent.com/74672498/159120311-ad1a57ee-da95-4916-a8e8-cff2c6b73cbe.png)

### Page de réservation
![Screenshot_20220319_130457](https://user-images.githubusercontent.com/74672498/159120368-43b3df93-b5c4-4f0d-84e6-bbeb699d8ffc.png)


## 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]

Dans la partie [Ajouter des voitures](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#page-dajout-des-voitures) L'administrateur peut rajouter des voitures via le formulaire mis à sa disposition. Lorsqu'il clique sur le bouton envoyer, dans le cas où

* Tous les champs obligatoires ne sont pas complété: un message d'erreur adéquat est affiché à l'écrans
* Tous les champs obligatoires ont été complété:  
1. Toutes les informations du formulaire sont mises dans un objet qui est tramis via un `dispatch(addCarsProperty(property))` dans le fichier [addCars.js](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/components/admin/addCars.js) à l'action asynchrone [`addCarsProperty`](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/action/carAction.js#L21)

2. L'action [`addCarsProperty`](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/action/carAction.js#L21) déclenche une requête asynchrone vers le backend sur le endpoint [`POST api/car`](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#4-ajouter-une-voiture) qui va permettre l'insertion de la voiture

3. La requête est transmise au controllers [addCars](https://github.com/CardinPatson/Car_Location/blob/master/backend/controllers/car.js#L43), qui transmet une requête sql vers la base de pour insérer les information de la voiture.

4. Une fois les infos du formulaire bien insérer une deuxieme [requête](https://github.com/CardinPatson/Car_Location/blob/master/backend/controllers/car.js#L138) est enclenché cette fois si pour insérer les images de la voiture si dans le formulaire d'insertion l'administrateur a uploadé des images du véhicule.

5. Une fois toutes les infos du véhicules bien inseré, celà déclenche le rafraichissement de la page [cars](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#page-daffichage-des-voitures) qui fait une requete vers la db allant chercher toutes les nouvelles voitures dans la db.

6. Cette requête est enclenchée via le [`dispatch(getCarsProperty())`](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/components/cars.js#L305) dans le fichier `/frontend/src/components/cars.js`  qui exécute la fonction asynchrone [getCarsProperty](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/action/carAction.js#L66)

7. Dans la fonction getCarsProperty on fait de nouveau une requête vers la db sur le endpoint [`GET api/cars`](https://github.com/CardinPatson/Car_Location/wiki/Analyse-technique#1-recup%C3%A9rer-toutes-les-voitures) qui va exécuter le controller [getCars](https://github.com/CardinPatson/Car_Location/blob/master/backend/controllers/car.js#L7)