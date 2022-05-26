# Stratégie de testing

<!---
[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]
--->

## Méthodologie globale et Technologie:

### Test intégration

Le premier type de test mis en place pour notre application est le test
d'intégration visant à tester chacune des routes déclencheur de requête de notre
application. Pour ce type de test on a utilisé 02 outils :

-   [Mocha/Chai](https://github.com/CardinPatson/Car_Location/tree/master/backend/test)
    qui nous à permet de rédiger directement des tests depuis notre application
    afin de l'automatiser via l'outil Github Action.
    [Mocha/Chai](https://mochajs.org/#getting-started) sont des librairies très
    célèbre utilisé depuis longtemps pour les tests d'application nodejs leurs
    performance vient du leur facilité de compréhension et la simplicité dans la
    rédaction des tests les plus complexe. Une de leur puissance est
    l'automatisation. Les test rédigés avec ces librairies s'adaptent
    parfaitement au outil qui permettent d'automatiser le testing d'application.

-   [Postman](https://www.postman.com/car-rental-504589/workspace/34b4c5ce-08fe-4f04-8b99-5eae395c27f9/request/19175256-62eed173-f8c1-4759-abae-c8765af2375c)
    Outil très puissant et efficace qui nous permettait de tester nos
    différentes routes au cours du developpement de l'application. Les tests sur
    postman sont facile à mettre en place mais la complexité vient lors de
    l'automatisation du processus. Il est complexe de relier les tests effectués
    sur postman au outil d'automatisation en ligne.

Un troisième outil qui a aussi été utilisé est
[thunder client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client)
qui utilise la même stratégie de testing de postman mais reste intégré au
logiciel vscode.

### Tests end to end

Le second type de test implémenté est le test end to end visant à tester chacun
de nos composants depuis le frontend jusqu'au backend. La bibliothèque utilisée
pour la rédaction de ces tests est
[cypress](https://docs.cypress.io/guides/component-testing/introduction#What-is-Component-Testing)
qui nous permet de visualiser nos tests depuis un navigateur.

Les tests end to end sont effectués dans le dossier
[cypress/implementation](https://github.com/CardinPatson/Car_Location/tree/master/frontend/cypress/integration)
et sont principalement là pour tester nos composants réact depuis le front
jusqu'au backend en simulant les di.

### Tests Unitaire

Le troisième type de test est le test unitaire qui vise à tester chaque partie
de l'application. La bibliothèque utilisé pour cest tets est
[react-testing-library] ainsi que la librairie
[redux](https://redux.js.org/usage/writing-tests)

Etant donnée que notre frontend est écrit en react, l'outil est directement
intégré et nous permet de faire des tests qui ne peuvent pas ce faire
manuellement. C'est l'outil le mieux adapté pour tester nos composants réact
ainsi que les fonctions qui proviennent de redux bien que la rédaction des tests
avec celui reste assez complexe car l'application est lié avec la bibliothèque
rédux.

Les tests unitaires sont effectués dans le fichier
[unit.test.js](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/components/test/unit.test.js)
et sont principalement là pour tester les réducteurs de rédux.

<!---
[A indiquer :
- le nombre de test,
- la méthodologie pour le choix des valeurs d'input,
- les tableaux input/output utilisés pour construire les tests
- si possible la couverture des tests concernés.
- Le lien vers le code des tests en question
]

Pour vérifier le bon fonctionnement d'une partie précise du logiciel (fonction)

### Choix des valeur d'input

### Tableaux input/oput utilisés pour la construction des tests

### Couverture des tests

### Lien vers le code des tests en question

--->

# Présentation des test

## Présentation Test d'intégration

### Nombre de test

Nous disposons pour l'instant de 30 tests d'intégration pour les différentes
routes en backend : `/api/users`, `/api/orders` , `/api/cars`. Les tests sont
répertoriés dans le dossier
[test](https://github.com/CardinPatson/Car_Location/tree/master/backend/test)
qui se trouve dans le dossier backend.

Les tests s'effectue de la façon suivante:

1. Nous rédigeons tout d'abord les tests a l'aide des modules
   [Mochajs](https://mochajs.org/), [chai](https://www.chaijs.com/) et
   [supertest](https://www.npmjs.com/package/supertest).

Cette
[article](https://medium.com/nowports-tech/expressjs-and-sequelize-application-tested-with-mocha-chai-supertest-migrations-and-seeds-d306a8ee4add)
de Sebastián Pérez Etchandy nous a servi de base pour la mise en place de
ceux-ci.

2. Puis grâce à sequelize nous créons une base de donnée de test à l'aide des commandes qui se trouve [ici](https://github.com/CardinPatson/Car_Location/blob/master/backend/package.json#L38).

Grâce au [seeders](https://github.com/CardinPatson/Car_Location/tree/master/backend/database/seeders/test)
on insère des données temporaires à l'intérieur de celle-ci. ces données seront
utilisés pour effectuer certains tests qui nécessitent des données au préalale.

3. Lors du `npm run test` on va executer les différentes commandes afin d'éxécuter les tests [ici](https://github.com/CardinPatson/Car_Location/blob/master/backend/package.json#L38)

4. Pour aller plus loin on a un fichier .yml qui nous permet d'automatiser tout le processus lors d'un push ou d'un pull request sur la branche master. Nous créons un base de données de test à chaque fois que l'on lance la commande `npm run test`,


<!---
Premièrement nous utilisons Postman pour effectuer des tests d'intégration sur les routes du Backend.

Voici l'interface Postman avec les routes que nous testons:

![image](https://user-images.githubusercontent.com/71372371/166101993-6b455c8a-b9e7-4800-8192-7efca7aa5456.png)

--->

### Choix des valeurs d'input

Comme repris tout en haut la base de données de test est popularisé bien avant
le lancement donc:


[Lien](https://github.com/CardinPatson/Car_Location/blob/master/backend/test/cars.test.js)
vers le code dest tests en question

#### Tableaux input/output utilisés pour les tests sur la route /api/cars

1. Récupération de toutes les voitures

`GET /api/cars`

Les voitures en output sont celle qui ont été inséré lors de la création de la base de données de test
| Input data                           | Output status |Outputdata                                                                                                                                                                                                      |
| :-------------------------------------------------------------------------------------------------- | :-----------: | :------------------------------------------------------------------------------------------------------------ |
| / |      200      | { <br> id: 3,<br> name: "okooo",<br> price: 500,<br> brand_id: 2,<br>color: "okooo",<br>doors: 5,<br>boot_size: 140,<br>type: "SUV",<br>energy: "Essence",<br>is_automatic: true,<br>air_conditioning: true,<br>is_available: true,<br>passengers: 5,<br>description: "okooo est une belle voiture",<br>number_plate: null,<br>year: null,<br>mileage: null,<br>cars_brands: { id: 2, brand: "mercedes", model: "1996" },<br> };<br> { <br> id: 3,<br> name: "merco",<br> price: 150,<br> brand_id: 1,<br>color: "rouge",<br>doors: 5,<br>boot_size: 143.0,<br>type: "Monospace",<br>energy: "Essence",<br>is_automatic: true,<br>air_conditioning: true,<br>is_available: true,<br>passengers: 4,<br>description: "belle voiture de type sportif",<br>number_plate: null,<br>year: null,<br>mileage: null,<br>cars_brands: { id: 2, brand: "mercedes", model: "1996" },<br> };|




1. Récupération des voitures sur base de la plage horaire

`GET /api/orders?startDate=""&startTime=""&endDate=""&endTime=""`

| Input data                           | Output status |Outputdata                                                                                                                                                                                                      |
| :-------------------------------------------------------------------------------------------------- | :-----------: | :------------------------------------------------------------------------------------------------------------ |
| startDate: "2022-04-30", <br> startTime: "12:00", <br> endDate: "2022-05-10", <br> endTime: "08:00" |      200      | { <br> id: 1,<br> car_id: 1,<br> user_id: 1,<br> date_order: "2022-04-30T12:00:00.000Z",<br> departure_date: "2022-05-05T13:00:00.000Z",<br> return_date: "2022-05-10T08:00:00.000Z",<br> total_price: 800<br> }; |
| startDate: "2022-04-30", <br> startTime: "12:00", <br> endDate: "2022-05-10", <br> endTime: "08:00" |      200      | { <br> id: 1,<br> car_id: 1,<br> user_id: 1,<br> date_order: "2022-04-30T12:00:00.000Z",<br> departure_date: "2022-05-05T13:00:00.000Z",<br> return_date: "2022-05-10T08:00:00.000Z",<br> total_price: 800<br> }; |
| startDate: "", <br> startTime: "12:00", <br> endDate: "2022-05-10", <br> endTime: "08:00"           |      500      | { message: "Internal server error", }                                                                                                                          
[Lien](https://github.com/CardinPatson/Car_Location/blob/master/backend/test/cars.test.js#L65)
vers le code dest tests en question

```js
const shouldGetCars = {
	id: 3,
	name: "okooo",
	price: 500,
	brand_id: 2,
	color: "okooo",
	doors: 5,
	boot_size: 140,
	type: "okooo",
	energy: "okooo",
	is_automatic: true,
	air_conditioning: true,
	is_available: true,
	passengers: 5,
	description: "okooo",
	number_plate: null,
	year: null,
	mileage: null,
	cars_brands: { id: 2, brand: "mercedes", model: "1996" },
};

describe("GET /api/cars/images", async () => {
	it("Should return all cars images", async () => {
		const response = await request(server).get(`/api/cars/images`);
		expect(response.status).to.equal(200);
		expect(response.body).to.deep.include(shouldGetCarsImages);
	});
});
```

2. Ajouter une voiture

` POST  /api/cars`

| Input data                           | Output status |Outputdata                                                                                                                                                                                                      |
| :-------------------------------------------------------------------------------------------------- | :-----------: | :------------------------------------------------------------------------------------------------------------ |
| <br>const shouldAddCars = {<br> name: "okooo",<br> price: 500, brand: "mercedes", model: "1996",<br> color: "okooo",<br>doors: 5,<br>bootSize: 140,<br> type: "SUV",<br>  energy: "Essence",<br> isAutomatic: true,<br> isAvailable: true,<br> isAvailable: true,<br>passengers: 5,<br>airConditioning: true,<br>description: "okooo est une belle voiture",<br> }|      200      |  <br>{id: 2,} |
| <br>const shouldNotAddCars = {<br> name: "okooo",<br> price: 500, brand: "mercedes", model: "1996",<br> color: "okooo",<br>doors: 5,<br>bootSize: 140,<br> type: "",<br>  energy: "Essence",<br> isAutomatic: true,<br> isAvailable: true,<br> isAvailable: true,<br>passengers: 5,<br>airConditioning: true,<br> }|      500      | { message: "empty data", }   |
| |            |  


3. Nous vérifions des requêtes POST en envoyant dans le corps de la requête les
   éléments dont chaque controlleurs à besoin soit pour bien effectué une
   insertion soit pour retourner une erreur bien précise

[Lien](https://github.com/CardinPatson/Car_Location/blob/master/backend/test/admin.test.js)
vers le code des tests en question

-   Exemple : Une requête pour insérer un administrateur dans la base de données
    sur la route `/api/admins` cette route nécessite non seulement la présence
    d'un admin dans la db de test mais aussi que l'utilisateur en question soit
    dans la table des utilisateurs

```js
describe("POST /api/admins", async () => {
	it("Should add admin", async () => {
		const response = await request(server)
			.post("/api/admins")
			.send({
				emailAdmin: "test.toto@gmail.com",
				emailUser: "test.titi@gmail.com",
				passwordAdmin: "Toto1234",
			})
			.set(
				"Authorization",
				`Bearer ${jwt.sign(
					{ user: "test.toto@gmail.com" },
					"SHORT_HASH_PHRASE",
					{
						expiresIn: "24h",
					}
				)}`
			);
		expect(response.status).to.equal(200);
		expect(response.body).to.deep.include({
			result: "Le nouvel administrateur à bien été enregistré",
		});
	});
});
```
                                                   |

### Couverture des tests

Le taux de couverture des tests peut être visualisé sur le schema ci dessous:

![coverage intégration](https://user-images.githubusercontent.com/74672498/168529009-198fe09b-1cb5-41b4-a529-639a9f6ef819.png)

On peut apercevoir que la majorité des fonction qui tourne en backend on bien
été testé

## Présentation Test end to end

<!---
Pour vérifier le bon fonctionnement d'une partie précise du logiciel (fonction)
--->

## Test end to end

### Nombre de test

Nous disposons pour l'instant de 4 tests end to end visant à éprouver les
différentes parties de l'interface utilisateur. Les tests sont répertoriés dans
le même dossier où se trouve dans le composant à tester suivie de .test à la fin
[exemple](https://github.com/CardinPatson/Car_Location/tree/test_front/frontend/src/components/admin).

Pour ce qui est de la technologie on à choisie d'uitliser
[React testing library](https://testing-library.com/docs/react-testing-library/intro/)
car vu qu'on utilise la bibliothèque react comme technologie en frontend, il est
le plus adapté pour tester le plus efficacement nos composants réact en
fournissant des tests internes pour certaines parties de l'application qui ne
peuvent pas être testé manuellement.

### Choix des valeur d'input

Pour ce qui est des choix des valeurs en input on essaie de simuler l'envoie de
données qu'on reçoit normalement depuis le backend afin de savoir si la
construction des composants s'éffectue correctement.

Pour celà on harcode les valeurs nécessaires à la construction des composants
dès le départ. Par exemple pour la construction d'un composant voiture on aura
besoin des informations d'une voiture précise. En temps normale ces valeurs nous
sont fournie par la base de données mais lors de l'éxecution des tests, comme on
a pas accès à la db on fournira les informations d'une voiture afin de
construire directement le composant

Exemple :

```js
const state = {
	cars: [
		{
			air_conditioning: true,
			boot_size: 143,
			brand_id: 2,
			cars_brands: { brand: "Audi", id: 2, model: "RS 3" },
			color: "Gris Nardo",
			description: "hello",
			doors: 5,
			energy: "Essence",
			id: 2,
			is_automatic: true,
			is_available: true,
			mileage: null,
			name: "RS3_Gris-Nardo",
			number_plate: null,
			passengers: 5,
			price: 100,
			type: "Sportive",
			year: null,
		},
	],
};
const rootReducer = combineReducers({
	carState: carReducer,
	userState: userReducer,
});
const store = configureStore({ reducer: rootReducer, preloadedState }); // Celui qui va fournir les valeurs dont les composants react  ont besoin
```

Et pour tester le composant voiture, c'est lui qu'on passera en input suivi des
valeurs qu'on à harcoder pour vérifier que le composant voiture à bien été
construit avec les informations de la voiture passé au préalable.

### Tableaux input/oput utilisés pour la construction des tests

Dans ces tests on vérifie bien si la construction d'un composant réact s'est
bien effectué en passant un composant en input et en vérifiant si quelques
éléments se trouve bien à l'intérieur ce composant.

1. COMPOSANT cars

Dans ce composant on vérifie juste si les valeurs qui se trouve dans le
composant voiture est bel et bien à l'intérieur

Exemple

```js
test("Get Cars", async () => {
    render(
		<Router location={history.location} navigator={history}>
			<Cars />
		</Router>,
		{ carProperty }
	);
    expect(await screen.findByText("Voitures disponibles")).toBeTruthy();
    expect(await screen.findAllByText("Type")).toBeTruthy();
    expect(await screen.findAllByText("Places")).toBeTruthy();
```

| Input data    |     Expected Data      | Output data           |
| :------------ | :--------------------: | :-------------------- |
| `<Cars />`    | "Voitures disponible", | "Voiture disponible"  |
| `<Cars />`    |        "/cars"         | "/cars"               |
| `<Cars />`    |        "Type",         | "Type"                |
| `<AddCars />` | "Ajouter une voiture"  | "Ajouter une voiture" |
| `<AddCars />` |         "Nom"          | "Nom"                 |

### Couverture des tests

Le taux de couverture des tests peut être visualisé via le schema ci dessous:

La majeur partie des fichiers nécessitant des tests ont été correctement testé
comme les fichiers cars.js et order.js qui contiennent toute la logique de
l'application à l'arrivé de l'utilisateur.

![coverage front](https://user-images.githubusercontent.com/74672498/168530770-b9f4faff-3d14-4f0e-b375-25a2dc1a0297.png)

### Lien vers le code des tests en question

Vous pouvez retrouver les quelques tests end to end en cliquant sur ce
[lien](https://github.com/CardinPatson/Car_Location/tree/master/frontend/src/components/test)

## Tests unitaires

### Nombre de tests

Quelques test unitaires ont bien été implémenté. ces tests visent à assurer le
bon fonctionnement de l'application rédux en frontend

Vous pouvez retrouver ces tests via ce
[lien](https://github.com/CardinPatson/Car_Location/blob/master/frontend/src/components/test/car/car.test.js#L67)

Les réducteurs sont ceux là qui vont permettre de gérer les données qu'on recoit
depuis le backend en frontend donc il est nécessaire de s'assurer qu'ils
fonctionnent correctement afin de ne pas avoir des incohérences dans les données
reçues depuis le backend.

Pour le taux de couverture de ces tests vous pouvez vous apercevoir les fichiers
carReducer et userReducer qui ont contiennent les fonctions testées

![coverage reducer](https://user-images.githubusercontent.com/74672498/168531967-997cf95e-bdc5-4282-bc0c-8fc49e678524.png)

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

### Tests d'intégration:

Pour l'API et ses routes, nous avons effectué des tests dans le backend. Ces derniers sont trouvable dans le dossier /backend/test.
Dans le fichier `car.test.js`, on va tester toutes les routes utilisées en rapport avec les voitures. Pour cette US, on va s'intéresser à la route 
`/api/cars` en POST.
On va alors tester que l'ajout d'images fonctionne bien et que le status de réponse est correcte.

Voici les tests effectués:

```js
// POST !!!

/**
 * Ajoute une nouvelle voiture
 *
 * @param {Object} req Objet de requete
 * @param {Object} res Objet de réponse
 * @returns {Object} JSON object
 */
const addCar = async (req, res) => {
	const {
		name,
		price,
		brand,
		model,
		color,
		doors,
		bootSize,
		type,
		energy,
		isAutomatic,
		isAvailable,
		passengers,
		airConditioning,
		description,
	} = req.body;
	const errors = validationResult(req);
	if (!errors.isEmpty()) {
		return res.status(422).json({
			message: "Invalid data",
			errors: errors.array(),
		});
	}

	try {
		//Vérifier si la marque et le modèle existe
		const data = await cars_brands.findOrCreate({
			where: { brand: brand, model: model },
			attributes: ["id"],
		});

		const data2 = await cars.create({
			name: name,
			price: price,
			brand_id: data[0].id, // send for addCar !
			color: color,
			doors: doors,
			boot_size: bootSize,
			type: type,
			energy: energy,
			is_automatic: isAutomatic,
			air_conditioning: airConditioning,
			is_available: isAvailable,
			passengers: passengers,
			description: description,
		});
		return res.status(201).json({ id: data2.dataValues.id });
	} catch (error) {
		return res.status(500).json({
			message: "Internal server error test",
		});
	}
};

/**
 * Ajoute les images d'une voiture
 *
 * @param {Object} req Objet de requête
 * @param {Object} res Objet de réponse
 * @returns {Object} JSON object
 */
const addCarImages = async (req, res, next) => {
	try {
		const car_id = req.params.id;

		//Construire le chemin vers l'image
		const url_prev = `${req.protocol}://${req.get("host")}`;

		//Construire une table avec les idcars et les chemins des images
		const values = req.files.map((x) => {
			return `${url_prev}/images/${x.filename}`;
		});

		const data = await images.create({
			car_id: car_id,
			file_names: values,
		});

		return res.status(201).json({ data });
	} catch (error) {
		return res.status(500).json({
			message: "Internal server error",
		});
	}
};

```

### Tests unitaires:

Dans le frontend cette fois ci, on peut trouver des tests unitaires sur redux. 

Ceux-ci se trouvent dans le dossier `frontend/src/components/test`.

Voici les tests effectués : 

```js
test("should return the car state", () => {
	expect(carReducer(undefined, addCarsInfo(carProperty))).toEqual({
		cars: carProperty,
		images: [],
		filterCars: [],
	});
});

test("should return the image state", () => {
	expect(carReducer(undefined, addCarsImagesInfo(imageProperty))).toEqual({
		cars: [],
		images: imageProperty,
		filterCars: [],
	});
});
```

Avec les paramètres suivants:

```js
const carProperty = {
	air_conditioning: true,
	boot_size: 143,
	brand_id: 2,
	cars_brands: { brand: "Audi", id: 2, model: "RS 3" },
	color: "Gris Nardo",
	description: "hello",
	doors: 5,
	energy: "Essence",
	id: 2,
	is_automatic: true,
	is_available: true,
	mileage: null,
	name: "RS3_Gris-Nardo",
	number_plate: null,
	passengers: 5,
	price: 100,
	type: "Sportive",
	year: null,
};

const imageProperty = {
	car_id: 2,
	file_names: [
		"http://localhost:3001/images/tyler-clemmensen-d1Jum1vVLew-unsplash.jpg1651331740235.jpg",
		"http://localhost:3001/images/kevin-bhagat-3cLpiv8h5so-unsplash.jpg1651331740244.jpg",
	],
	length: 2,
	id: 1,
};
```

Ainsi qu'un test pour la fonction qui rend la page addCars:

```js
test("Get Legend", async () => {
	const history = createMemoryHistory();
	history.push("/cars");
	render(
		<Router location={history.location} navigator={history}>
			<AddCars />
		</Router>
	);
	// const linkElement = screen.getAllByText("Ajouter une voiture");
	// expect(linkElement).toBeInTheDocument();
	expect(await screen.findByText("Ajouter une voiture")).toBeTruthy();
	expect(await screen.findByText("Nom")).toBeTruthy();
	expect(await screen.findByText("Marque")).toBeTruthy();
	expect(await screen.findByText("Modèle")).toBeTruthy();
	// expect(await screen.findAllByRole("button")).toBeDisabled();
});
```

### Tests end-to-end:

```js
describe("TodoList", () => {
	it("renders the AddCars page", () => {
		const history = createMemoryHistory();
		history.push("/add-cars");
		mount(
			<Provider store={store}>
				<Router location={history.location} navigator={history}>
					<AddCars />
				</Router>
			</Provider>,
			{ wrapper: MemoryRouter }
		);
		cy.contains(/Nom/i).should("be.visible");
		cy.contains(/Marque/i).should("be.visible");
		cy.contains(/Modèle/i).should("be.visible");
		cy.contains(/Ajouter une voiture/i).should("be.visible");
	});
});

```

[Tableau de valeurs input/output utilisés pour chaque test]

*Pour la route /api/cars :*

| Input data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Output status | Output data    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-----------: | -------------- |
| `{ "brand": "Renault", "model": "Clio", "year": "2015", "price": "12000", "description": "Coupe", "color": "Blanc", "seats": "5", "doors": "5", "transmission": "Manuelle", "fuel": "Essence", "mileage": "100", "available": "true", "location": "Paris", "images": [ "https://www.renault.fr/medias/sys_master/root/h1b/h1c/h00/1089724681849/renault-clio-2015-blanc-1-1.jpg", "https://www.renault.fr/medias/sys_master/root/h1b/h1c/h00/1089724681849/renault-clio-2015-blanc-1-1.jpg" ] }` |      201      | `{ "id": 20 }` |
|Valeur(s) qui ne respecte(nt) pas les tests définis dans la us et dans le code | 500 | //Pas de retour// |

## Rachid US-01 Afficher les voitures

[Bilan personnel de la réalisation des tests de l'US implémentée. ] [Lien vers
le code de test produit par l'étudiant]

### Tests d'intégration:

Les tests d'intégration sont disponibles dans le fichier /backend/test.

Premièrement, on va tester la route api/cars en GET (qui permet de récupérer la liste des voitures disponibles) comme suit:

```js
describe("GET /api/cars", async () => {
	//CAS OU ON RECUPERE TOUTES LES VOITURES
	it("Should return all cars", async () => {
		const response = await request(server).get("/api/cars/");
		expect(response.status).to.equal(200);
		expect(response.redirect).to.equal(false);
		expect(response.body).to.deep.include(shouldGetCars);

		for (let i = 0; i < response.body.length; i++) {
			let object = response.body[i];
			expect(object["name"]).not.be.undefined;
			expect(object["price"]).not.be.undefined;
			expect(object["brand_id"]).not.be.undefined;
			expect(object["is_automatic"]).not.be.undefined;
			expect(object["Aymar"]).to.be.undefined;
		}
	});
});
```

On test aussi la route api/cars/images en GET également. C'est cette route qui permet de récupérer les images correspondant à une voiture:

```js
describe("GET /api/cars/images", async () => {
	//CAS OU ON RECUPERE TOUTES LES IMAGES DES VOITURES
	it("Should return all cars images", async () => {
		const response = await request(server).get(`/api/cars/images`);
		expect(response.status).to.equal(200);
		expect(response.body).to.deep.include(shouldGetCarsImages);
	});
	it("Should fail to return all cars images", async () => {
		const response = await request(server).get(`/api/cars/images`);
		expect(response.status).to.equal(200);
		expect(response.body).to.deep.include(shouldGetCarsImages);
	});
});
```

### Tests unitaires 

On va tester la fonction qui rend la page cars:

```js
test("Get Cars", async () => {
	const history = createMemoryHistory();
	history.push("/cars");

	render(
		<Router location={history.location} navigator={history}>
			<Cars />
		</Router>
	);

	const clickHandler = jest.fn((evt) => {
		// Create a simulated click event function
		evt.preventDefault();
		evt.stopPropagation();
		history.push("/carDetails");
	});

	//Bind the simulated click event function to the button
	screen.getByText("Détails").onclick = (evt) => clickHandler(evt);

	//Expect on page
	expect(await screen.findByText("Voitures disponibles")).toBeTruthy();
	expect(await screen.findAllByText("Type")).toBeTruthy();
	expect(await screen.findAllByText("Places")).toBeTruthy();
	act(() => {
		userEvent.click(screen.getByRole("button", { name: "Détails" }));
	});
	expect(clickHandler).toHaveBeenCalled(); //Assert that the click envent is called
	expect(history.location.pathname).toBe("/carDetails");
});
```
### Tests end-to-end:

```js
describe("TodoList", () => {
	it("renders the Home page", () => {
		const history = createMemoryHistory();
		history.push("/cars");
		mount(
			<Provider store={store}>
				<Router location={history.location} navigator={history}>
					<Cars />
				</Router>
			</Provider>,
			{ wrapper: MemoryRouter }
		);
		cy.contains(/Audi RS 3/i).should("be.visible");
		cy.contains(/Type/i).should("be.visible");
		cy.contains(/Marque et modèle/i).should("be.visible");
	});
});
```


[Tableau de valeurs input/output utilisés pour chaque test]

*Pour la route GET /api/cars:*

| Input data | Output status | Output data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| :--------- | :-----------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| /          |      200      | <code>[ { "id": 2, "name": "RS3_Gris-Nardo", "price": 100, "brand_id": 2, "color": "Gris Nardo", "doors": 5, "boot_size": 143, "type": "Sportive", "energy": "Essence", "is_automatic": true, "air_conditioning": true, "is_available": true, "passengers": 5, "description": "hello", "number_plate": null, "year": null, "mileage": null, "cars_brands": { "id": 2, "brand": "Audi", "model": "RS 3" } }, { "id": 1, "name": "test50", "price": 50, "brand_id": 7, "color": "test50", "doors": 5, "boot_size": 50, "type": "test50", "energy": "test50", "is_automatic": true, "air_conditioning": true, "is_available": true, "passengers": 5, "description": "testsss50", "number_plate": null, "year": null, "mileage": null, "cars_brands": { "id": 7, "brand": "test50", "model": "test50" } } ]</code> |

*Pour la route GET /api/cars/images*

## Aymar US04 Enlever les voitures

[Bilan personnel de la réalisation des tests de l'US implémentée. ] [Lien vers
le code de test produit par l'étudiant]

### Tests d'integration

Quant aux tests, nous avons d'abord utilisé postman pour exécuter les requêtes de tests d'API.
Par la suite, nous avons effectué les tests dans le dossier backend qui se trouve dans le fichier « backend/test/car.test.js ».

Test pour la route d'enlever les voitures 
```js

describe("DELETE /api/cars", async () => {
	//CAS OU ON SUPPRIME UNE VOITURE
	it("Should fail to delete cars due to wrong param", async () => {
		const response = await request(server).delete(`/api/cars`);
		expect(response.status).to.equal(404);
	});
	it("Should delete cars", async () => {
		const response = await request(server).delete(`/api/cars/3`);
		expect(response.status).to.equal(200);
		expect(response.body).to.deep.include({ data: 1 });
	});
});
```
Test pour la route de modifier les détails de la voiture:
```js
describe("PUT /api/cars", async () => {
	//CAS OU ON MODIFIE LES INFOS DUNE VOITURE
	const shouldModifyCars = {
		newName: "RS3 Gris",
		newPrice: 500,
		newBrand: "mercedes",
		newModel: "1996",
		newColor: "rouge",
		newDoors: 5,
		newBootSize: 140,
		newType: "SUV",
		newEnergy: "Diesel",
		newIsAutomatic: true,
		newAirConditioning: true,
		newIsAvailable: true,
		newPassengers: 5,
		newDescription: "RS3 est une belle voiture",
	};
	it("should fail to modify cars due to wrong param", async () => {
		const response = await request(server)
			.put(`/api/cars`)
			.send(shouldModifyCars);

		expect(response.status).to.equal(404);
	});
	it("should fail to modify cars due to wrong id car", async () => {
		const response = await request(server)
			.put(`/api/cars/999`)
			.send(shouldModifyCars);
		expect(response.status).to.equal(404);
	});
	it("Should successfull modify cars", async () => {
		const response = await request(server)
			.put(`/api/cars/3`)
			.send(shouldModifyCars);
		expect(response.status).to.equal(200);
		expect(response.status).to.equal(200);
		expect(response.body).to.deep.include({
			message: "Car updated",
			modiffCars: [1],
		});
	});
});

```
Test END TO END modifyDetails:
```js
describe("TodoList", () => {
	it("renders the Home page", () => {
		const history = createBrowserHistory();
		history.push("/modifyDetails", {
			from: {
				key: preloadedState.carState.cars[0].id,
				car: preloadedState.carState.cars[0],
				images: carsImages[preloadedState.carState.cars[0].id],
			},
		});
		mount(
			<Provider store={store}>
				<Router location={history.location} navigator={history}>
					<ModifyDetails />
				</Router>
			</Provider>
		);
		cy.contains(/Marque/i).should("be.visible");
		cy.contains(/Prix/i).should("be.visible");
	});
});

```

[Tableau de valeurs input/output utilisés pour chaque test]<br>
Test de route pour les modifications avec PUT ```http://localhost:3001/api/cars```:

| Input data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Output status | Output data    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-----------: | -------------- |
| `  "newName": "test50","newPrice": 50,"newBrand": "test50","newModel": "test50", "newColor": "test50","newDoors": 5,"newBootSize": 50,"newType": "test50","newEnergy": "test50","newIsAutomatic": true,"newIsAvailable": true,"newPassengers": 5,"newAirConditioning": true,</cod"newDescription": "testsss50"` | 200 OK | `{   "data": 1   }` |

Test de route avec la suppression de la voiture avec son ID avec DELETE ```http://localhost:3001/api/cars/1```:

| Input data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Output status | Output data    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-----------: | -------------- |
| /1 | 200 | OK |

Test de route avec la suppression de la voiture avec l'ID qui n'est pas dans la base de donnée DELETE ```http://localhost:3001/api/cars/120```:

| Input data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Output status | Output data    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-----------: | -------------- |
| /120 | 404  | not found |
## Patson US05 Choisir la plage horaire de location

[Bilan personnel de la réalisation des tests de l'US implémentée. ] [Lien vers
le code de test produit par l'étudiant]

### Tests effectués

Test de la route GET `http://localhost:3001/api/orders` avec des query.

[Lien](https://github.com/CardinPatson/Car_Location/blob/master/backend/test/orders.test.js)
pour les test avec mocha et chai
[Lien](https://www.postman.com/car-rental-504589/workspace/34b4c5ce-08fe-4f04-8b99-5eae395c27f9/request/19175256-2d65ad73-1f9a-42a6-9d94-1052c141c9ec)
pour les tests postman

Bilan des Tests

Pour ce qui est du bilan, des tests ont tout d'abord été effectué sur postman
puis à l'aide de la bibliothèque mocha et chai afin d'automatiser le processus
de tests avec l'outil github action. L'ensemble des tests effectués sur la route
/api/orders ont été rédigés afin d'éprouver les différents valeurs de retour de
cette route. Bien évidemment afin de sécuriser au mieux les requêtes des tests
supplémentaires peuvent encore être implémentés:

Les différents cas de figure qui ont été testé sont listé ci-dessous :

-   Cas où le filtre est appliqué correctement: 2 cas de filtre ont été appliqué
    et tous les deux sont passé.

Exemple :
### tests end-to-end:

```js
describe("TodoList", () => {
	it("renders the Home page", () => {
		const history = createMemoryHistory();
		history.push("/cars");
		mount(
			<Provider store={store}>
				<Router location={history.location} navigator={history}>
					<Cars />
				</Router>
			</Provider>,
			{ wrapper: MemoryRouter }
		);
		cy.contains(/Audi RS 3/i).should("be.visible");
		cy.contains(/Type/i).should("be.visible");
		cy.contains(/Marque et modèle/i).should("be.visible");
	});
});
```

### tests unitaire:


```js
it("Should return orders filter on date", async () => {
	//Try to insert parameters
	const shouldFilterOrders = {
		startDate: "2022-04-30",
		startTime: "12:00",
		endDate: "2022-05-10",
		endTime: "08:00",
	};
	const response = await request(server)
		.get("/api/orders/")
		.query(shouldFilterOrders);
	expect(response.status).to.equal(200);
	expect(response.body.orders).to.deep.include(shouldGetOrders1);
});
```

-   Cas où le filtre est mal appliqué du a un mauvais intervalle : 1 cas de
    filtre a été appliqué et l'erreur correpondante est retourné. exemple :

```js
it("Should return 404 due to wrong car", async () => {
	const response = await request(server)
		.post("/api/orders")
		.send(shouldNotAddOrders);
	expect(response.status).to.equal(404);
	expect(response.body).to.deep.include({
		message: "Car not found",
	});
});
```

En tout on a 3 tests pour la route /api/orders avec des paramètres de filtre et
les 3 sont passé correctement avec un taux de couverture sur la route pour cette
route de 83%.

Valeur d'input et résultat attendu Afin de vérifier la récupération des voitures
sur base de la plage horaire, Les tests pour cette partie de l'application sont
divisé en 3 parties :

Les tests destinés à passer : Ceux ci recoivent des valeurs qui sont cohérentes
et qui existent dans la base de données et en sortie on doit recevoir non
seulement un réponse 200 mais aussi l'ensemble des voitures filtrées sur les
valeurs d'input | Input data | Output status | Output data | |:--|:--:|:--| |
startDate: "2022-05-04", <br> startTime: "12:00", <br> endDate: "2022-05-15",
<br> endTime: "08:00" | 200 |{ <br> id: 1, <br> car_id: 1,<br> user_id: 1, <br>
date_order: "2022-04-30T12:00:00.000Z" <br> departure_date:
"2022-05-05T13:00:00.000Z", <br> return_date: "2022-05-10T08:00:00.000Z", <br>
total_price: 800, <br> }; <br> { <br> id: 2, <br> car_id: 2,<br> user_id: 1,
<br> date_order: "2022-0-31T12:00:00.000Z" <br> departure_date:
"2022-05-04T13:00:00.000Z", <br> return_date: "2022-05-15T08:00:00.000Z", <br>
total_price: 7600, <br> };| | startDate: "2022-04-30", <br> startTime: "12:00",
<br> endDate: "2022-05-10", <br> endTime: "08:00" | 200 |{ <br> id: 1, <br>
car_id: 1,<br> user_id: 1, <br> date_order: "2022-04-30T12:00:00.000Z" <br>
departure_date: "2022-05-05T13:00:00.000Z", <br> return_date:
"2022-05-10T08:00:00.000Z", <br> total_price: 800, <br> }; | | startDate: "",
<br> startTime: "12:00", <br> endDate: "2022-05-10", <br> endTime: "08:00" | 500
| { message: "Internal server error", } |

Pour ce qui est des fichiers qui ont été testé on a les fichiers carsSlot.js et
car.js
![coverage cars](https://user-images.githubusercontent.com/74672498/168532375-0454260a-20ec-4db8-8efd-20282724d2e0.png)

on peut bien apercevoir que le taux de couverture pour ces fichiers montre
qu'ils ont été correctement testé.
