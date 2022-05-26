# Analyse de la sécurité

## Biens à protéger

<!---
[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.]
--->

Nous avons découpé notre site en 4 composantes principales:

1. La base de données

C'est elle qui nous permet de stocker les données non seulement des utilisateurs mais aussi de toutes les ressources nécessaires au bon fonctionnement du site web. Elle ne doit pas être accessible d'une quelconque façon depuis l'extérieur et doit donc être le plus sécurisé et le plus confidentiel possible car le site dépend des données qu'elles contient.

2. Le backend qui, grâce à l'api , effectue les requêtes vers la base de données.

C'est elle qui est en contact direct avec notre base de données. Une attaque réussite sur le backend causerais beaucoup de dégât et pourra éventuellement donner un accès au ressource de la base de données. Cette partie du site n'est pas visible par les utilisateurs et c'est elle qui va contenir le maximum de vérification possible pour les entrées et sorties des utilisateurs

3. Le frontend qui offre un visuel au client et permet de récupérer les informations qu'il fournit.

4. Le serveur web qui va héberger le site web à proprement dis (back et front).

## Risques

<!---
[Pour chaque élément, indiquez :
  - quelles menaces risquent de l'impacter,
  - avec quelle probabilité
  - et quel impact de l'attaque qui résulterait de cette menace.
--->

Classez ces menaces en fonction du risque.]

### Base de données (Rachid):

-   Le port de la DB ne doit pas être exposé à internet:
    Rendre la base de données accessible uniquement par l'API.

-   Pas de mots de passes en clair dans le GitHub.
-   Changer les mots de passe par défaut.

-   DDoS:
    Une attaque par déni de service distribué, est un type de cyber attaque qui tente de rendre un site Web ou une ressource réseau indisponible en le saturant de trafic malveillant afin de l'empêcher de fonctionner. l'attaquant submerge sa cible avec du trafic Internet indésirable, si bien que le trafic normal ne peut pas atteindre sa destination.

-   Chiffrer les données
    Les données de celui-ci seront cryptées de sorte que dans le pire des cas, même si un attaquant met la main sur notre base de données, il ne sera pas en mesure d'exploiter ses données.

Surcharger les ressources d’une base de données afin de faire tomber le serveur

Risque : Extorsion des données, plantage de serveur

### Backend (Patson):

-   Injections flaws ou SQL:
    Etant donnée que nous utilisons comme base de données postgresql nos requêtes depuis le backend vers la base de donnée se font grâce aux language sql. Et donc des injection sql vers notre backend ne sont pas évitable.

La probabilté de réussite d'une injection sql vers notre backend est de 1 sur une echelle de 1 à 5. S'il advenait qu'un telle attaque réussissent cela conduirait à une extorsion des données utilisateurs en backend ou bien même un contrôle totale sur le site web

-   Broken authentification:

Un mauvaise mise en oeuvre des politiques de sécurité peuvent conduire à un controle totale du site. Elle se produit généralement via:

Un Attaque Bruteforce : Lorsque l'application autorise les mots de passe faible pour l'utilisateur ou l'administrateur. La probabilité de réusssite d'une telle attaque sur notre site est de 1 sur une echelle de 1 à 5. Se référer au [contre-mesure](https://github.com/CardinPatson/Car_Location/wiki/S%C3%A9curisation-de-l'application#backend-patson-1) adopté. Car la réussite d'un telle attaque donnera à l'attaquant un accès non autorisé au site.

Un Détournement de session : Lorsque l'application expose l'id de session ou que cet id de session à une durée de vie illimité. La probabilité de réussite d'un telle attaque sur notre site est de 1.5 sur une echelle de 1 à 5. Se référer au [contre-mesure](https://github.com/CardinPatson/Car_Location/wiki/S%C3%A9curisation-de-l'application#backend-patson-1) adopté. La réussite d'une telle attaque donnera accès à l'attaquant à la session d'un utilisateur et à ses informations personnelles.

Mauvaise configuration CORS qui autorise l'accès non autorisé à l'API. La probabilité de réussie d'une telle attaque sur notre site est de 2 sur une echelle de 1 à 5 La réussite d'un telle attaque donnera accès à l'attaquant au donnée dans la db.

-   Server XSS (Cross Site Scripting)

Lorsqu'un attaquant envoie du code malveillant à plusieurs utilisateurs qui sont rendus par le navigateur de ceux ci. La réussite d'une telle attaque donnera accès à l'attaquant aux informations personnelles de l'utilsateur en question. La probabilité de réussite d'une telle attaque est de 1.5 sur 5. voir les [contres mesures](https://github.com/CardinPatson/Car_Location/wiki/S%C3%A9curisation-de-l'application#backend-patson-1) adopté

### Frontend (Aymar):

#### Injection CSS
*  Dans notre site web, vu qu'on peut voir les données et le code CSS utilise sur le site, il se peut 
avoir de l'injection du code CSS arbitraire. Ce risque pourra arrivé sur une échelle de 1 à 5 (5/5) 

* <b>Impact</b>: L'impact de ce type de vulnérabilité varie en fonction de la charge utile CSS fournie. Cela peut conduire à des scripts intersites ou à une exfiltration de données.<br>
<b>source</b>: [Lien](https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/11-Client_Side_Testing/05-Testing_for_CSS_Injection) 


#### XSS (Cross Site Scripting)
* c'est un faille de sécurité qui va permettre d'injecter des modifications dans une page web qui peuvent provoquer des actions sur les navigateurs web . Ce risque peut se produire sur une échelle de 1 à 5 (4/5)


* <b>Impact</b><br> 
Les attaques XSS peuvent prendre le contrôle du compte de nos clients et voler des informations personnelles telles que des mots de passe, des numéros de compte bancaire , les données d'indentification personnel etc.
#### CSRF (Cross-Site Request Forgery)
* L'attaquant va envoyer à l'utilisateur authentifié une requête HTTP qui est falsifiée qui va pointé sur une  action interne du site, afin que l'utilisateur  entre ses données personnels que l'attaquant va récupérer. L'utilisateur devient alors complice de l'attaque sans même se rendre comptes. Ce risque pourra arriver sur une échelle de 1 à 5 (3/5)

* <b>Impact</b><br>
 Il peut entrainer des relations client endommager, transfert de fonds non autoriser, des vols de donné des utilisateurs et aussi des cookies de session volés.

### Serveur web (Michaël):

**sécuration des données:**

<ul>
<li>
Nos données vont passer en clair dans les réseaux car elle ne seront pas cryptées (à par le mot de passe qui lui est déjà crypté par le code).
Cette situation à de grande chance d'arriver, car juste avec wireshark on pourrait voler des données (5/5 en chance).
</li>
<li>
<b>Impact:</b> <br>
Un vol de données grâce à cette technique aurait un gros impacte sur notre site, car ça toucherai à la vie privée de nos client. Il est donc impératif de mettre en place l'HTTPS pour régler ce problème.

</li>
</ul>

**DoS/DDoS:**

<ul>
<li>
Le DoS est une pratique très répendue qui conciste à connecter un très grand nombre de fois avec un grand nombre d'appareils sur un même serveur. Cette pratique résulte à un crash du serveur qui ne peut pas recevoir autant de requêtes à la fois.
Cette situation à des chances d'arriver (3/5 en chance).
</li>
<li>
<b>Impact:</b> <br>
Une attaque DoS ou DDoS pourait complètement mettre à l'arrêt notre serveur Web et donc arrêter la diffusion de notre site. Cela aurait un énorme impacte coté responsable du site.

</li>
</ul>

## Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place? Indiquez si vous l'avez implémentée ou non, et si oui : comment? Décrivez brièvement les configurations mises en place.]

### Base de données (Rachid):

### Accessible que par le back-end

On a créé un réseau Docker seulement entre le conteneur du backend et la base de données. En outre, nous avons seulement publié le port de serveur NodeJS et non le port de base de données.

### Pas de mot de passe en claire
Puisque notre GitHub est en publique, nous avons utilisé un fichier d'environnement `. env` plutôt que de mettre les informations confidentielles que nous utilisons en publique.

### DDos
Étant données que le port de la base de données n'est pas exposé sur la toile, nous devons pas nous attendre à recevoir des attaques de type dénis de service sur celle-ci. Mais pour renforcer la sécurité, nous avons installé et activé l'application fail2ban sur le VPS pour empêcher les tentatives de connexion répétées.

Il bloque les adresses IP appartenant à des hôtes qui tentent de casser la sécurité du système, pendant une période configurable (mise en quarantaine).
Il ralentit les attaques par force brute, de même que les attaques par déni de service et est également capable de bloquer les attaques distribuées.

Installer le package :
```
sudo apt install fail2ban -y
```

Démarrer le service
```
service fail2ban start
```


### Backend (Patson):

-   Injection flaws ou sql

Afin de combler au mieux cette faille on à opter pour un ORM nommé [sequelize](https://sequelize.org/docs/v6/core-concepts/model-querying-basics/) qui nous permet en backend de ne pas directement ecrire du sql mais d'imposer une couche qui sera traduite tout d'abord en language sql avant d'effectuer des requête dans la base de données ce qui nous permet de ne pas directement ecrire du sql et donc assure un protection contre des injections.

Une autre façon de d'assurer un protection contre un telle attaque est une revus approfondie du code pour vérifier si les requêtes sont effectuées vers la db et retourne des messages d'erreur pas trop verbeux.

-   Broken authentification:

Un Attaque Bruteforce : Afin de contrer cette attaque, on a une première vérification des mots de passe côté frontend pour voir s'ils répondent aux critères exigés puis une seconde vérification côté backend pour renforcer au mieux et eviter le cas où l'attaquant réussi à passer le premier niveau de vérification

Détournement de session : Afin de contrer cette attaque, un délai d'expiration de session est mis en place grâce au token. Lorsqu'un utilsateur se connecte, il a un token jwt à sa disposition qui représente sa session et ce token hashé à partir d'un phrase à une durée de vie de 24h dans le cas où l'utilisateur se déconnecte, le jeton devient directement invalide

Mauvaise configuration CORS : Par défaut l'accès aux ressources est refuser sauf celles qui sont publiques (les voitures) et donc on essaie au mieux de prendre en compte les erreurs CORS lors du developpement de l'application.

-   Server XSS (Cross Site Scripting)

Afin de contrer cette attaque, nous validons d'abord les entrées utilisateurs grâce à la bibliothèque [express-validator](https://express-validator.github.io/docs/) afin de n'autoriser qu'une certaine longueur de caractère ou encore de rendre obligatoire certains champs.

[source](https://geekflare.com/fr/web-backend-security-risk/)

### Frontend (Aymar):
* Protéger le code avec l'OWASP(Open Web Application Security Project): fondation qui sert à prévenir les attaques sur le web
* Filtrer le code avec le Node JS : On a essayé d’adopter des bonnes pratiques de filtrage des données lorsqu’un utilisateur est amené à saisir une donnée quelconque!
 
### Serveur web (Michaël):

1. Mise en place de l'HTTPS:

L'HTTPS apporte un énorme avantage:

IL fournit un certificat SSL pour crypter les données du client comme les login et les mots de passe.


2. Mise en place d'un système qui propose un nombre limité de connections par minute:

Un système comme fail2ban peut être extrêmement efficace contre les attaques DoS ou DDoS. En effet, le principe est assez simple;
Quand un appareil essaye de se connecter beaucoup de fois en très peu de temps sans succès, son ip est bannie pendant une certaine durée.

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise? Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application? Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ]

Voici les outils qui sont/serons utilisé pour valider la sécurisation de notre site:

-   Zed Attack Proxy

-   Immuniweb

-   Web cookies Scanner

-   HostedScan

-   https://wapiti-scanner.github.io

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

### RGPD

Une des contraintes la plus importante en Europe est le RGPD (Règlement général sur la protection des données).

Le RGPD applique des lois concernants l'utilisation des données privées des utilisateurs d'un site ou d'un service web. Elle a été adoptée en 2016 et est appliquée depuis 2018 pour tous site européen et touche également les sites hors-europe avec des clients européens.

Les 3 principales règles sont:

1. Les sites web ne peuvent collecter que les données personnelles utiles à leurs activités professionnelles.
2. Le client doit être informé que ces dites données sont collectées et il doit être en accord avec ce fait.
3. Il faut aussi mettre en place une reconaissance d'un droit à l'oubli. Effectivement, l'utilisateur doit pouvoir retirer ses données personnelles des bases de données en cas d'atteinte à la vie privée.

### Qu'est ce qu'une donnée personnelle ?

C'est une information qui peut identifier une personne de deux manière:

-   Directement, comme un nom, une adresse ou un numéro de téléphone.

-   Indirectement, comme un produit qui est consommé, un hobby, etc.

Certaines données sont sensibles car elles peuvent amener à des préjugés (religion, opinion politique, etc) et c'est pourquoi il faut un accord de la part de l'utilisateur.

https://www.numerama.com/politique/329191-rgpd-tout-savoir-sur-le-reglement-sur-la-protection-des-donnees-si-vous-etes-un-internaute.html#:~:text=Le%20Règlement%20général%20sur%20la%20protection%20des%20données%20(RGPD%20ou,des%20services%20et%20des%20produits.

### Autres contraintes relatives aux sites web dans le monde:

Un site web représentant une entreprise doit obligatoirement préciser:

1. Son nom
2. Son adresse géographique
3. Ses coordonnées de contact directes
4. Son numéro d'entreprise et son numéro de TVA
5. Les codes de conduite auxquels l'entreprise est éventuellement soumise

https://viaverbia.be/fr/actualites/obligations-legales-sites-web-entreprises-belgique

Au niveau des cookies, on doit préciser tous ceux qui sont collecté et indiquer leurs utilitée. Seule les cookies qui ont été validé par le client sont autorisé à être récolté.

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

1. Mise en place d'une section conditions d'utilisation et les contraintes légales.

Dans notre site web nous ajoutons un footer contenant les informations de la société ainsi que les conditions d'utilisation et les contraintes légales.
Également, lorsqu'une personne crée un compte elle doit accepter ces conditions et nous lui proposerons un lien clicable vers celles-ci.

2. Possibilité de supression des données d'un client.

On doit également pouvoir supprimmer les données d'un client à sa demande. Nous prévoyons donc de mettre en place une page permettant à l'administrateur de supprimmer toutes les données en relation avec un des clients du site. 

# Bilan

Selon nous, la sécurisation mise en place est bien car nous avons un certificat HTTPS pour notre site, nous avons également restein l'accès à notre base de données car uniquement le backend pourrait la contacter et non le reste. Par ailleurs, nous nous protégeons contre les attaques DDoS grâce à l'outil `fail2ban`.
