# Dev Web - Groupe : G12 - Projet : Pro-Car Rental

## Membres du groupe

Nom | Pseudo Github | US décrite | US implémentée 
:-: | :-: | :-: | :-: 
Abderrachid BELLAALI | [@Rachiid007](https://github.com/Rachiid007) | [Afficher les voitures](https://github.com/CardinPatson/Car_Location/issues/1) | [Lien US]
Patson TIAKO | [@CardinPatson ](https://github.com/CardinPatson)| [Choisir la plage horaire de location](https://github.com/CardinPatson/Car_Location/issues/4) | [Lien US] 
Aymar HAKIZIMANA | [@HaAymar](https://github.com/HaAymar) | [Choisir la marque de la voiture](https://github.com/CardinPatson/Car_Location/issues/12) | [Lien US] 
Michaël POURBAIX | [@Pourbaix](https://github.com/Pourbaix) | [Ajouter des voitures](https://github.com/CardinPatson/Car_Location/issues/2) | [Lien US] 


## Description du projet

L'objectif est de créer une application Web de location de voiture, avec un espace membre et un panneau administratif pour la gérer.

## Technologies choisies

* Backend : NodeJS-Express
* Frontend : React Redux
* Base de données : PostgreSQL


## Site du projet

[Notre projet](http://localhost:3001/)

## Liens vers les outils

* [Gestionnaire de tâches](https://trello.com/b/5oWHkTrw/carrental)
* [Gestionnaire de temps](https://clockify.me/projects?archived=ACTIVE&billable=NONE&containsClient=true&containsUser=true&page=1&limit=50&sortColumn=NAME&sortOrder=ASCENDING)
* [Vidéo de présentation du projet final](https://url_to_fill)
* [Maquette du site](https://app.mockplus.com/team/invitation/QuOOEqvYn0R)
* [Schéma de base de données](https://dbdiagram.io/d/62110b44485e433543e08953)

# Organisation du groupe

Nous organisons des réunions hebdomadaires via un serveur discord. Durant ces réunions nous discutons de l'avancement du projet, des prochaines tâches à réaliser et nous nous concertons sur certains sujets.
Ces réunions sont aussi un moment très opportun pour faire une auto-évaluation de notre travail et compléter les différents points présents dans le git.

Une réunion dure en moyenne 4h00 mais bien évidemment nous allons bien au delà de sa celà nous permet d'être beaucoup plus productif . Durant ces réunions, nous répartissons les tâches de manière équitable. Durant ces réunions nous faisons aussi le point sur celles-ci qui sont déjà terminé et celle qui nécessite un travail collaboratif.

### Utilisation du workflow git

- Branche Github

La création d'une branche github se fait lorsque plusieurs personnes on besoin de travail differente partie du code ex: pour une fonctionnalité qui vient d'être implémenté mais qui n'est pas completement fonctionnelle mais la personne a besoin de sauvegarder son avancement dans la fonctionnalité et une autre personne qui à besoin du code completement fonctionnelle pour avancer sur une autre partie du code. 

La personne dont la fonctionnalité n'est pas complètement fonctionnelle créera une branche afin de rendre sa fonctionnalité fonctionnelle, Bien évidement si cette fonctionnalité nécessite un travail collaboratif tout le groupe n'hésite pas à se déplacer sur la nouvelle branche afin de terminer la fonctionnalité

- Pull Request

Lorsqu'une fonctionnalité est terminé sur une nouvelle branche le créateur de la branche effectu une pull request afin de merger sa fonctionnalité dans la branche principale `master`. Si la pull request nécessite une resolution de conflit ou review du code le créateur de la branche peut désigner un reviewer qui va se charger de relire le code avec le créateur de la branche et de l'aider à résoudres les conflits

- GitHub Action:

Dans le [GitHub Action](https://github.com/CardinPatson/Car_Location/projects/1) On a 6 parties:

1. Backlog : qui contient toutes les users stories du projet avec un lien vers les issues correspondantes

2. To do 

3. In Progress 

4. To Test

5. Testing

6. Done

Nous utilisons aussi un générateur de nombres aléatoires pour nous répartir les sections du wiki. 


# Outils utilisés

* [Github Project](https://github.com/CardinPatson/Car_Location/projects/1)
* [Clockify](https://app.clockify.me/tracker)
* Discord

## Git 

Nous utilisons git pour poster nos changement ou addition au code de manière classique c'est-à-dire avec des PUSH, ADD, COMMIT, etc.

Pour chaque commit nous essayons de suivre la nomenclature:

- [FIX] : Quand un bug ou un problème a été identifié et fixé dans la projet
- [ADD] : Quand une fonctionnalité a été terminé ou un nouveau fichier a été ajouté 
- [DEL] : Quand une fonctionnalité ou un fichier a été supprimer
- [UPG] : Quand une fonctionnalité a été amélioré
- [PEND] : Quand une fonctionnalité a été entamé mais est toujours en phase de réalisation
- [REF] : Quand la structure du code ou d'une fonctionnalité a été modifié


Pour le Workflow le système de branche de git le client le plus utilisé pour l'instant est le Git bash, Pour l'instant, Lorsqu'un membre de l'équipe travaille sur une partie du projet il le mentionne dans le channel discord. 

Le système de branche nous permettra par la suite de de travailler simultanément sur une même partie du projet et ensuite de merger ou de rebase les différentes branches sur la branche principale. Cependant cela inclu une quantité astronomique de conflits.
De manière général deux cas existent:
- Si deux personnes ou plus travaillent sur une même fonctionnalité, on crée alors une branche pour cette fonctionnalité.
- Cependant, si une seule personne travaille sur la feature, il n'est pas nécessaire de créer une branche et les changements sont alors directement commit sur la branche master.


## Gestionnaire de tâches

Le gestionnaire de tâche utilisé est [Github Project](https://github.com/CardinPatson/Car_Location/projects/1). 

Il nous permet de planifier les tâches à réaliser dans la semaine, lorsqu'un membre de l'équipe entamé une nouvelle tâche, elle est déplacé dans la partie [inProgress](https://github.com/CardinPatson/Car_Location/projects/1), La partie [Todo](https://github.com/CardinPatson/Car_Location/projects/1) est réservé aux tâches en attente qui doivent être faites en priorité mais pas encore entamé. Lorsqu'une tâche est terminé elle est automatiquement déplacé dans la partie [Done](https://github.com/CardinPatson/Car_Location/projects/1). Pour les parties en test on les retrouvera dans [Testing](https://github.com/CardinPatson/Car_Location/projects/1).

### Différents tags:

- Documentation: Utilisé pour préciser les us qui sont documentées.
- TAG DE NOM: Utilisé pour préciser quel est le membre du groupe qui gère la US.

## Autres outils

[Quels autres outils ont été utilisés?  Pourquoi?]
