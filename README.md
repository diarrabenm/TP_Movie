TP_Movie

L’objectif de ce TP était de créer une mini API HTTP en utilisant Node.js, TypeScript et PostgreSQL.
Cette API permet d’accéder à différentes informations sur des films, notamment :

la liste des films (/movies)

les séances associées à un film (/movies/:id/screenings)

Le projet suit une architecture simple et organisée, avec une séparation claire entre :

Domain : logique métier

Infrastructure : accès à la base de données

Router : gestion des routes HTTP

Les requêtes SQL sont uniquement écrites dans les repositories, afin de garder le reste du code propre.
Pour la validation des données reçues dans les requêtes, la bibliothèque Zod est utilisée afin de sécuriser les entrées au runtime.

Problèmes rencontrés et solutions
1. Conflit de port lors du démarrage du serveur

Au moment de lancer le serveur, l’erreur suivante est apparue :

Error: listen EADDRINUSE: address already in use :::3001

Cette erreur signifie qu’un autre processus utilisait déjà le port 3001.

Pour résoudre ce problème, il a simplement fallu changer le port utilisé par le serveur dans le fichier server.ts.
const PORT = 3003;

2. Différence entre les noms de colonnes de la base et TypeScript

Un autre problème est apparu lors de la correspondance entre les colonnes de la base de données et les propriétés utilisées dans TypeScript.

La base de données utilise le format snake_case :

duration_minutes

release_date

Alors que le code TypeScript utilise le format camelCase :

durationMinutes

releaseDate

Cela provoquait une erreur de type lors de la création des objets.

La solution a été de mapper correctement les données dans le MovieRepository, notamment dans la fonction mapRowToMovie, afin de convertir les noms de colonnes vers les propriétés utilisées dans le code.

Exemple :  
durationMinutes: data.durationMinutes,
releaseDate: data.releaseDate ? new Date(data.releaseDate) : null

3. Gestion des dates

Un problème est également apparu avec les dates stockées dans la base de données, qui apparaissaient toujours null dans les réponses JSON.

Pour corriger cela, il a fallu vérifier que la valeur récupérée est bien une date valide, puis la convertir en format ISO (YYYY-MM-DD) avant de l’envoyer dans la réponse.

let releaseDate: string | null = null;

if (row.releaseDate instanceof Date && !isNaN(row.releaseDate.getTime())) {
  releaseDate = row.releaseDate.toISOString().split("T")[0];
}

Tests des endpoints

Plusieurs endpoints ont été mis en place pour tester le fonctionnement de l’API.

Méthode	Route	Description
GET	/health	Vérifie que le serveur fonctionne
GET	/movies	Retourne la liste des films
GET	/movies/:id	Récupère un film spécifique
POST	/movies	Ajoute un nouveau film
PUT	/movies/:id	Remplace un film existant
PATCH	/movies/:id	Met à jour partiellement un film
DELETE	/movies/:id	Supprime un film
GET	/movies/:id/screenings	Liste les séances d’un film

Ces endpoints ont été testés avec curl afin de vérifier le bon fonctionnement de l’API.

Installation et exécution du projet
1. Cloner le projet
git clone <repo-url>
cd Movie
2. Installer les dépendances
npm install
3. Configurer les variables d’environnement

Créer un fichier .env avec les informations de connexion à la base de données :

DB_HOST=localhost
DB_PORT=5434
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=db
4. Lancer PostgreSQL avec Docker
docker run -d --name db-postgres -p 5434:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=db postgres:17-alpine
5. Démarrer le serveur
npm run dev

Le serveur sera accessible à l’adresse suivante :

http://localhost:3003/
Vérification du fonctionnement

Pour vérifier que tout fonctionne correctement, plusieurs requêtes peuvent être testées.

Vérifier l’état du serveur
curl http://localhost:3003/health
Récupérer la liste des films
curl http://localhost:3003/movies
Créer un nouveau film
curl -X POST http://localhost:3003/movies -H "Content-Type: application/json" -d '{"title":"Nouvelle Film","durationMinutes":120}'
Exemple de réponse

Exemple de réponse retournée par l’endpoint /movies :

[
  {
    "id": 1,
    "title": "Inception",
    "description": "Sci-fi thriller about dreams within dreams.",
    "durationMinutes": 148,
    "rating": "PG-13",
    "releaseDate": "2010-07-16"
  }
]
Remarques

Toutes les erreurs internes du serveur renvoient la réponse suivante :

{"ok":false,"error":"Internal Server Error"}

Les erreurs liées aux données envoyées par le client (JSON invalide, champs manquants, etc.) renvoient un code HTTP 400 accompagné d’un message expliquant le problème.