# Description générale du projet

### 1. Contexte

### 2. Présentation du client et de son domaine d'activité

M. Abdelhak CHAABI est un indépendant, il est représenté par la société EXPERT ASS SRL et aussi un utilisateur non spécialiste de l'informatique.

### 3. Description du besoin

Le client souhaite une application Web de location de voiture. Il aimerait pouvoir mettre à la disposition de ses clients des voitures de location. Il veut bien évidemment permettre à ses clients de louer des voitures mais il souhaite aussi pouvoir en ajouter, en modifier ou en supprimer (panneau Administratif).

### 4. Objectif / valeur ajoutée du projet pour le client

Actuellement, les clients louent des véhicules à travers ces comptes sur les réseaux sociaux (Facebook, Instagram, etc.). Il souhaite devenir plus professionnel et avoir son propre site pour paraître plus crédible auprès de ses clients.

### 5. Contraintes

Le client souhaite que nous établissions un système de paiement en ligne, mais aucun de nous n'a encore mis en place un tel système.

# Contacts avec le client

### 1. Organisation des interactions</h2>

Au cours des réunions avec le client, nous avons discuté des Users Stories les plus importantes, puis nous lui avons montré les premiers maquette à implémenter.

### 2. Compte-rendu des contacts avec le client

| Date | Heure | Eléments discutés | Feedback du client |
|:--:|:------:|:--:|:--:|
| 13/02 | 13 -> 14h | User Stories et priorités | Au début de la réunion, nous avons commencé par montrer au client les US construite à partir du cahier des charges. Ensuite, il nous a fait part de son avis concernant celle-ci ; en globalité elle était bonne pour lui sauf la US "Afficher voiture" qui ne correspondait pas à ses attentes. Les informations des voitures n'étaient pas centralisées dans une seule page mais deux cars il fallait cliquer sur le le nom de chaque voiture pour voir ses images. Le client n'as pas appréciés cette approche. |
| 27/02 | 14 -> 14h43 | Demonstration maquettes | En globalité, le client était satisfait des maquettes proposées mais il a quand même emit des critiques concernant une page qu'il n'a pas aimée ; la page d'accueil car elle était fortement vide, en effet, il souhaiterait y indiquer les informations sur sa société et un résumé sur le fonctionnement du site. Cependant il a beaucoup apprécié la couleur ainsi que le design général du site. |
| 26/03 | 15 -> 16h | Demonstration de l'avancement | Nous avons présenté la page d'accueil, la page d'ajout de voiture et la page contenant la liste des voitures ainsi que les filtres. Pour la page d'accueil Il souhaite qu'ont intégre un courrousel à la page d'accueil ainsi qu'un accordéon. Et pour la page ajouter des voiture, il souhaite qu'on accepte le type de fichier `png`. |
| 04/04 | 12 -> 12h50 | Reformulation page connexion | Pour cette réunion, nous avons présenté au client toute la partie connexion/inscription du site. Celui-ci n'étant pas satisfait de la page connexion car il trouve que les champs ne sont pas assez aérés et que la visibilité n'est pas accrue. |
| 13/04 | 10h30 -> 11h15 | Connexion avec Google | Durant cette réunion le client nous a demandé d'intégrer le système d'authentification "Se connecter avec Google" car selon lui, la plupart des clients ne veulent pas passer beaucoup de temps sur des formulaires et cela facilitera donc l'accès à certaines fonctionnalités comme la possibilité de réserver une voiture. |
| 15/05 | 16h30 -> 17h20| Présentation du produit en fin de dévelopement | Le client est extrénement satisfait du résultat proposé par l'équipe de développement RAMP SRL 😄 Car nous sommes encore étudiants, il a même dit qu'il ferait appel à nous si nos tarifs sont attractifs pour l'évolution de son site. |



# [Backlog](https://github.com/CardinPatson/Car_Location/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX

Différence entre UI et UX :
- UI = Interface utilisateur. Focus sur la conception graphique de l’interface.
- UX = Expérience utilisateur. Focus sur le vécu de l’utilisateur lors de l’utilisation de l’interface.

Notre UI : Nous avons conçu une application web très épurée, intuitive avec des informations sont bien disposées.
Les formulaires sont aussi courts que possible car l'utilisateur n'a pas à y passer beaucoup de temps. Le volet navigation est clair, on comprend facilement comment se déplacer d'une page à l'autre. Notre page d'accueil offre une belle image agréable au regard qui donne à la clientèle le désir de louer et de voyager.

Notre UX : Pour chaque page, notre UX à été optimisé :
* Accueil : La navigation est simple et efficace, nous expliquons au client comment utiliser le site.
* Voitures: Tout est groupé dans la même page (filtres et liste de voitures) afin de faciliter la recherche d'une voiture pour le client. Une vue d'ensemble des caractéristiques de chaque voiture est offerte au client, ce qui lui permet de comparer chaque voiture sans avoir à les inspecter en détail.
* Ajouter voitures : Dans un formulaire unique, l'administrateur a la capacité d'ajouter toutes les informations et images liées à la nouvelle voiture. Lorsque l'ajout d'une voiture est réussi, l'administrateur est averti qu'elle a été ajouté à la BDD, dans le cas échéant un message d'erreur serait affichée.
* Détails voiture : Elles présentent la description complète de la voiture, donc les images et les vidéos pour l'illustrer ainsi que l'ensemble de ses caractéristiques. Et un bouton pour mener à bien le commandement de celle-ci. Il permet à l'utilisateur d'accéder directement aux renseignements essentiels et de la louer facilement.

[Explication de l'ergonomie de votre interface utilisateur, en référence aux principes vus au cours théorique]

2. Design

Le client désire une application en ligne interactive, ergonomique et efficace.

Il souhaite également avoir cette couleur : ![#00a9ff](https://via.placeholder.com/20/00a9ff/000000?text=+) `#00a9ff`.

[Contraintes/choix du client, maquettes du site, polices/palettes choisies, ...]
