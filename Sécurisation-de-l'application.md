# Analyse de la sécurité

## Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.]

Nous avons découpé notre site en 4 composantes principales:

1. La base de données qui fournis les données et c'est ce qui rend notre site dynamique.
2. Le backend qui, grâce à l'api , effectue les requêtes vers la base de données.
3. Le frontend qui offre un visuel au client et permet de récupérer les informations qu'il fournit.
4. Le serveur web qui va héberger le site web à proprement dis (back et front).

## Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  


Classez ces menaces en fonction du risque.]

### Base de données (Rachid): 

- Le port de la DB ne doit pas être exposé à internet: 

- Pas de mots de passes en clair dans le GitHub:

- Buffer overflow:

- Déni de service:  

Surcharger les ressources d’une base de données afin de faire tomber le serveur  

Risque : Extorsion des données, plantage de serveur  

### Backend (Patson):

- Injections SQL:

- Faille XSS: 

Chiffrement des données sensibles (sha-512) 


### Frontend (Aymar):

- Injection CSS: 

- XSS: 

- CSRF: 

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

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

### Base de données (Rachid):

### Backend (Patson):

### Frontend (Aymar):

### Serveur web (Michaël): 

1. Mise en place de l'HTTPS pour crypter les données.

2. Mise en place d'un système qui propose un nombre limité de connections par minute.

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

Voici les outils qui sont/serons utilisé pour valider la sécurisation de notre site:

- Zed Attack Proxy 

- Immuniweb 

- Web cookies Scanner 

- HostedScan 

- https://wapiti-scanner.github.io 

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

- Directement, comme un nom, une adresse ou un numéro de téléphone.

- Indirectement, comme un produit qui est consommé, un hobby, etc.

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

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
