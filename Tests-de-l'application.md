# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

## Tests unitaires : Bilan

<!---
Pour vérifier le bon fonctionnement d'une partie précise du logiciel (fonction)
--->

### Nombre de test

### Choix des valeur d'input

### Tableaux input/oput utilisés pour la construction des tests

### Couverture des tests

### Lien vers le code des tests en question

## Tests d'intégration : Bilan

<!---
[A indiquer :
- le nombre de test,
- la méthodologie pour le choix des valeurs d'input,
- les tableaux input/output utilisés pour construire les tests
- si possible la couverture des tests concernés.
- Le lien vers le code des tests en question
]

Pour vérifier le bon fonctionnement d'une partie précise du logiciel (fonction)

### Nombre de test

### Choix des valeur d'input

### Tableaux input/oput utilisés pour la construction des tests

### Couverture des tests

### Lien vers le code des tests en question

--->

Premièrement nous utilisons Postman pour effectuer des tests d'intégration sur les routes du Backend.

Voici l'interface Postman avec les routes que nous testons:

![image](https://user-images.githubusercontent.com/71372371/166101993-6b455c8a-b9e7-4800-8192-7efca7aa5456.png)

Pour chaque route, nous pouvons effectuer un type de requête (POST, GET, etc) et écrire du code pour tester la route et les données qu'elle retourne.

## Tests end-to-end : Bilan

<!---
[A indiquer :
- le nombre de test,
- la méthodologie pour le choix des valeurs d'input,
- les tableaux input/output utilisés pour construire les tests
- si possible la couverture des tests concernés.
- Le lien vers le code des tests en question
]

Pour vérifier le bon fonctionnement d'une partie précise du logiciel (fonction)

### Nombre de test

### Choix des valeur d'input

### Tableaux input/oput utilisés pour la construction des tests

### Couverture des tests

### Lien vers le code des tests en question

--->

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Michaël - US02 Ajouter des voitures

[Bilan personnel de la réalisation des tests de l'US implémentée. ]

Pour l'API et ses routes, nous avons utilisé Postman pour les tester.
En testant les différentes routes, j'essaye de couvrir le plus de cas possible.
La route `http://localhost:3001/api/cars` présente un cas plus particulier car il faut aussi vérifier les données quelle renvoie.

[Lien vers le code de test produit par l'étudiant]

### Tests effectués

Test de la route POST `http://localhost:3001/api/cars`:

[Lien du test sur Postman](https://www.postman.com/car-rental-504589/workspace/car-location/request/19175256-e9022720-6a6b-40c7-bc42-d339dd61aaf2)

Test de la route POST `http://localhost:3001/api/car/1/images`:

[Lien du test sur Postman](https://www.postman.com/car-rental-504589/workspace/car-location/request/19175256-782ed901-e256-4576-8e90-52a75550abed)

[Tableau de valeurs input/output utilisés pour chaque test]

[Tableau de valeurs input/output utilisés pour chaque test]

| Input data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Output status | Output data    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-----------: | -------------- |
| `{ "brand": "Renault", "model": "Clio", "year": "2015", "price": "12000", "description": "Coupe", "color": "Blanc", "seats": "5", "doors": "5", "transmission": "Manuelle", "fuel": "Essence", "mileage": "100", "available": "true", "location": "Paris", "images": [ "https://www.renault.fr/medias/sys_master/root/h1b/h1c/h00/1089724681849/renault-clio-2015-blanc-1-1.jpg", "https://www.renault.fr/medias/sys_master/root/h1b/h1c/h00/1089724681849/renault-clio-2015-blanc-1-1.jpg" ] }` |      201      | `{ "id": 20 }` |

## Rachid US-01 Afficher les voitures

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]

### Tests effectués

Test de la route GET `http://localhost:3001/api/cars`:

[Lien du test sur Postman](https://www.postman.com/car-rental-504589/workspace/car-location/request/19175256-62eed173-f8c1-4759-abae-c8765af2375c)

[Tableau de valeurs input/output utilisés pour chaque test]

| Input data | Output status | Output data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| :--------- | :-----------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| /          |      200      | <code>[ { "id": 2, "name": "RS3_Gris-Nardo", "price": 100, "brand_id": 2, "color": "Gris Nardo", "doors": 5, "boot_size": 143, "type": "Sportive", "energy": "Essence", "is_automatic": true, "air_conditioning": true, "is_available": true, "passengers": 5, "description": "hello", "number_plate": null, "year": null, "mileage": null, "cars_brands": { "id": 2, "brand": "Audi", "model": "RS 3" } }, { "id": 1, "name": "test50", "price": 50, "brand_id": 7, "color": "test50", "doors": 5, "boot_size": 50, "type": "test50", "energy": "test50", "is_automatic": true, "air_conditioning": true, "is_available": true, "passengers": 5, "description": "testsss50", "number_plate": null, "year": null, "mileage": null, "cars_brands": { "id": 7, "brand": "test50", "model": "test50" } } ]</code> |

## Aymar US06 Choisir la marque de la voiture

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]

### Tests effectués

[Tableau de valeurs input/output utilisés pour chaque test]

## Patson US05 Choisir la plage horaire de location

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]

### Tests effectués

Test de la route GET `http://localhost:3001/api/orders`

[Lien du test sur Postman](https://www.postman.com/car-rental-504589/workspace/34b4c5ce-08fe-4f04-8b99-5eae395c27f9/request/19175256-2d65ad73-1f9a-42a6-9d94-1052c141c9ec)

[Tableau de valeurs input/output utilisés pour chaque test]
| Input data | Output status | Output data |
|:--|:--:|:--|
| startDate: "2022-04-30", <br> startTime: "12:00", <br> endDate: "2022-05-10", <br> endTime: "08:00" | 200 | const shouldAddCars = { <br> name: "okooo", <br> price: 500, <br> brand: "mercedes", <br> model: "1996", <br> color: "okooo", <br> doors: 5, <br> bootSize: 140, <br> type: "okooo", <br> energy: "okooo", <br> isAutomatic: true, <br> isAvailable: true, <br> passengers: 5, <br> airConditioning: true,description: "okooo" <br> }; |
| startDate: "", <br> startTime: "12:00", <br> endDate: "2022-05-10", <br> endTime: "08:00" | 500 | { message: "Internal server error", } |
