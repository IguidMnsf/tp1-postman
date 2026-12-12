# LAB1 — API REST et Postman

Ce laboratoire permet de comprendre les méthodes HTTP, les codes de réponse, les données JSON et les tests Postman. Les requêtes utilisent l'API publique [DummyJSON](https://dummyjson.com) : **aucun serveur local ni base de données ne sont nécessaires**, mais une connexion Internet est indispensable.

## Contenu du dépôt

- `TP1-API-REST-Postman.postman_collection.json` : collection Postman v2.1 avec les requêtes, les tests et les dossiers du TP.
- `Demo-API-Env.postman_environment.json` : environnement Postman prêt à importer.
- `package.json` et `package-lock.json` : commande Newman et dépendances verrouillées.
- `.github\workflows\postman-tests.yml` : exécution des tests sur GitHub Actions.
- `rapport-tp1.md` et `rapport-tp1.pdf` : rapport illustré, observations et interprétation des codes HTTP.
- `captures\` : captures authentiques des requêtes, tests et variables dans Postman Desktop.
- `preuves\execution-newman-500ms.txt` : relevé Newman au seuil de 500 ms ; `preuves\execution-newman.txt` : exécution au seuil CI.

## 1. Prérequis

- Installer [Postman Desktop](https://www.postman.com/downloads/) pour explorer les requêtes graphiquement.
- Pour lancer les tests dans un terminal, installer [Node.js](https://nodejs.org/) version 18 ou ultérieure, avec npm.
- Installer Git pour cloner le dépôt, et disposer d'un accès Internet à `https://dummyjson.com`.

Dans PowerShell, vérifier les outils :

```powershell
node --version
npm --version
git --version
```

## 2. Télécharger le projet

Dans PowerShell, exécuter les commandes suivantes pour créer un dossier et cloner le **dépôt autonome LAB1** :

```powershell
New-Item -ItemType Directory -Force "$HOME\Documents\Labs" | Out-Null
Set-Location "$HOME\Documents\Labs"
git clone https://github.com/IguidMnsf/tp1-postman.git
Set-Location .\tp1-postman
Get-Location
```

Si le dépôt est déjà cloné à cet emplacement, ouvrir plutôt son dossier :

```powershell
Set-Location "$HOME\Documents\Labs\tp1-postman"
git pull --ff-only
Get-Location
```

Les commandes suivantes doivent être lancées depuis le dossier contenant `package.json`. Adapter le chemin si le dépôt a été cloné ailleurs.

Avant Postman, tester la connectivité comme à l'étape 3 du sujet :

```powershell
curl.exe -X GET "https://dummyjson.com/products?limit=5" -H "Accept: application/json"
```

Le JSON contient `products`, `total`, `skip` et `limit`. Dans un navigateur, ouvrir aussi `https://dummyjson.com/products/1` pour consulter un produit.

## 3. Comprendre les requêtes et les réponses

Une requête indique une **méthode**, une **URL** et éventuellement des en-têtes et un corps JSON. Une réponse contient un **statut HTTP** et généralement un corps JSON.

| Méthode et route | Objectif | Réponse attendue |
|---|---|---|
| `GET /products?limit=5` | Lister les cinq premiers produits | `200`, tableau `products` et pagination |
| `GET /products/1` | Lire un produit | `200`, identifiant et titre |
| `GET /products/search?q=phone` | Rechercher des produits | `200`, tableau `products` |
| `GET /products/category/smartphones` | Filtrer une catégorie | `200`, tableau `products` |
| `POST /products/add` | Simuler la création d'un produit | `200` ou `201`, identifiant et valeurs envoyées |
| `POST /users/add` | Simuler la création d'un utilisateur | `200` ou `201`, identifiant et nom |
| `PUT /products/1` | Simuler le remplacement d'un produit | `200`, valeurs mises à jour |
| `PATCH /products/1` | Simuler la modification du prix | `200`, prix mis à jour |
| `DELETE /products/1` | Simuler une suppression | `200` avec `isDeleted: true`, ou `204` |
| `GET /products/99999` | Demander un produit inexistant | `404` attendu |
| `POST /products/add` avec JSON mal formé | Tester une erreur de validation | `400` attendu |

**Important :** les opérations POST, PUT, PATCH et DELETE de DummyJSON sont simulées. Une réponse réussie ne signifie pas que le changement sera conservé par le service. Ne pas envoyer de données personnelles ou de secrets dans les requêtes.

## 4. Importer et utiliser Postman

1. Ouvrir Postman Desktop, cliquer sur **Import**, puis sélectionner `TP1-API-REST-Postman.postman_collection.json` et `Demo-API-Env.postman_environment.json`.
2. Sélectionner l'environnement **Demo API Env** en haut de Postman.
3. Dans **Collections**, ouvrir **LAB1 - Gestion Produits REST** puis **Lecture (GET)**.
4. Ouvrir **1. Lister les 5 premiers produits** et cliquer sur **Send**.
5. Lire le badge de statut `200 OK` et le contenu de l'onglet **Body**. Le tableau `products` contient les produits reçus.
6. Ouvrir **Test Results** : les scripts de la collection affichent les vérifications réussies ou échouées.
7. Exécuter les autres dossiers dans l'ordre. Pour un parcours complet, ouvrir le menu de la collection et choisir **Run collection**, puis **Run**.
8. Après la création du produit, ouvrir l'environnement : `createdProductId` contient l'identifiant renvoyé par le script. DummyJSON simule la création ; cet identifiant ne démontre pas une persistance.

L'environnement contient les variables suivantes :

| Variable | Valeur initiale | Utilisation |
|---|---|---|
| `baseUrl` | `https://dummyjson.com` | Adresse du service distant |
| `productId` | `1` | Produit utilisé par les lectures, modifications et suppressions simulées |
| `createdProductId` | vide | Identifiant renseigné par le script après la création simulée |
| `maxResponseTimeMs` | `500` | Seuil de temps de réponse du premier GET, en millisecondes |

Si Postman contient déjà une ancienne version de l'environnement ou de la collection, réimporter les fichiers mis à jour. Pour modifier le seuil dans Postman, ouvrir l'environnement et changer la valeur actuelle de `maxResponseTimeMs`. Le seuil de l'exercice reste **500 ms** par défaut.

## 5. Exécuter les tests automatisés avec Newman

La collection contient déjà des scripts `pm.test` : Newman les exécute sans interface graphique. Depuis la racine du dépôt, installer les dépendances puis lancer la collection :

```powershell
npm ci
npm test
```

Le résultat montre les **11 requêtes** et, avec la réponse DELETE actuelle de DummyJSON, **22 assertions**. Une réponse `400` ou `404` peut correspondre à un test réussi lorsqu'elle est attendue. Un échec de requête ou d'assertion donne un code de sortie non nul. Le rapport JUnit est créé dans `test-results\newman.xml` ; ce dossier généré n'est pas versionné. Un [relevé d'exécution locale](preuves/execution-newman.txt) est conservé dans le dépôt.

Pour limiter les échecs dus à la latence du réseau et de DummyJSON, `npm test` utilise un seuil de **5 000 ms**, comme la CI. Ce résultat ne démontre pas le respect de l'objectif de 500 ms. Pour vérifier le seuil original de l'exercice :

```powershell
npm run test:exercice
```

`test:exercice` utilise la valeur de `maxResponseTimeMs` dans le fichier d'environnement, soit **500 ms** par défaut. Ce test peut échouer lorsque les autres vérifications réussissent. Le délai maximal de chaque requête reste 15 secondes. Si une requête expire ou si le service est indisponible, corriger la connexion ou réessayer ultérieurement ; ne pas considérer l'exécution comme réussie.

Une exécution réelle de `npm run test:exercice` le 12 décembre 2026 a réussi 22 assertions avec un premier GET à 353 ms. Le Runner Postman a également réussi 22 tests. Les temps de réponse varient : des essais précédents à 617 ms et 704 ms ont échoué sur le test strict.

## 6. Tests sur GitHub Actions

Le workflow `postman-tests.yml` installe les dépendances avec `npm ci`, puis exécute la collection avec le seuil de 5 000 ms lors d'un push, d'une pull request ou d'un lancement manuel :

1. Ouvrir le dépôt [IguidMnsf/tp1-postman](https://github.com/IguidMnsf/tp1-postman), puis l'onglet **Actions**.
2. Sélectionner **Tests Postman**, puis une exécution pour afficher les étapes et les erreurs éventuelles.
3. Dans **Artifacts**, télécharger `rapport-newman` pour consulter le rapport JUnit quand il est disponible.

La CI appelle le véritable service public DummyJSON : elle dépend donc de sa disponibilité et du réseau.

## 7. Captures d'écran

Les captures Postman sont incluses dans le [rapport PDF](rapport-tp1.pdf) et dans `captures\`. Elles montrent notamment la liste des produits, l'erreur 404, les smartphones, les tests, le Runner et les variables.

Pour refaire une capture personnelle, afficher la requête et sa réponse dans Postman, utiliser `Win + Shift + S`, sélectionner la zone, puis enregistrer l'image. Le relevé Newman et les captures du Runner correspondent à des exécutions distinctes.

## 8. Dépannage

**Postman indique « Could not get any response » ou une erreur réseau**

1. Vérifier la connexion Internet : ce TP appelle `https://dummyjson.com`, pas une adresse `localhost`.
2. Dans la requête, vérifier que l'URL commence par `https://dummyjson.com`.
3. Si Postman Web est utilisé, sélectionner un agent qui peut accéder à Internet ou utiliser Postman Desktop.
4. Cliquer de nouveau sur **Send** après quelques instants ; le service ou le réseau peut répondre lentement.

**L'URL contient `undefined` ou la collection ne remplace pas `baseUrl`**

1. Dans la liste en haut à droite de Postman, sélectionner **Demo API Env**.
2. Ouvrir **Environments** et vérifier que `baseUrl` vaut exactement `https://dummyjson.com`.
3. Si la variable n'existe pas, réimporter `Demo-API-Env.postman_environment.json`, puis sélectionner à nouveau l'environnement.

**Une requête avec `productId` échoue**

1. Ouvrir les variables de **Demo API Env** et vérifier que `productId` contient un identifiant numérique.
2. Lancer d'abord la requête qui lit un produit ou refaire l'import de l'environnement pour restaurer sa valeur initiale.
3. Lire l'URL complète affichée dans Postman avant de renvoyer la requête.

**Un test automatique échoue ou une modification semble ne pas être conservée**

1. Lire le statut HTTP et le corps de réponse avant de relancer la requête ; les assertions peuvent dépendre de la réponse réellement reçue.
2. Réessayer si le service distant ou le réseau a répondu lentement.
3. Garder à l'esprit que DummyJSON simule certaines créations, modifications et suppressions. Les changements ne sont pas enregistrés de manière durable ; ce comportement est normal.
4. Si seul le test de délai échoue, comparer le temps mesuré au seuil `maxResponseTimeMs`. Le seuil CI est plus souple et ne prouve pas l'objectif de 500 ms.

**`npm` ou `newman` n'est pas reconnu**

1. Installer Node.js, puis rouvrir PowerShell et vérifier `node --version` et `npm --version`.
2. Se placer dans le dossier contenant `package.json` et exécuter `npm ci`.
3. Lancer `npm test` : aucun Newman installé globalement n'est nécessaire.

**Pour repartir proprement**

1. Vérifier que les deux fichiers JSON sont importés : la collection et l'environnement.
2. Sélectionner **Demo API Env**, puis confirmer `baseUrl`.
3. Ouvrir la collection et exécuter les requêtes dans l'ordre des dossiers.
