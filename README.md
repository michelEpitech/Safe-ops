# Safe-ops

Ce readme décrit la stack technique, les composants et la surface d'attaque de l'application VAmPI (API REST volontairement vulnérable).

## Cartographie de l'application

### 1. Stack technique

| Langage = Python 3.11 
| Framework = Flask 2.2 + Connexion 2.14 (routes générées depuis la spec OpenAPI) 
| Base de données = SQLite (`database/database.db`) via SQLAlchemy 2.0 
| Authentification = JWT (PyJWT, HS256, clé `SECRET_KEY = 'random'`) 
| Documentation = OpenAPI 3 + Swagger UI (`/ui`) 
| Déploiement = Docker (image `python:3.11-alpine`), docker-compose 
| CI = GitHub Actions (build multi-arch et push de l'image sur Docker Hub, sur la branche `master`) 

### 2. Arborescence

```
VAmPI/
├── app.py                 # Point d'entrée : lit les variables d'env, lance le serveur (port 5000, debug=True)
├── config.py              # App Connexion/Flask, config SQLite, SECRET_KEY, chargement d'openapi3.yml
├── api_views/             # Contrôleurs (logique des endpoints)
│   ├── main.py            #   /createdb, /
│   ├── users.py           #   /users/v1/*, /me
│   ├── books.py           #   /books/v1/*
│   └── json_schemas.py    #   Schémas de validation des requêtes
├── models/                # Modèles SQLAlchemy
│   ├── user_model.py      #   Table users + génération/vérification JWT
│   └── books_model.py     #   Table books
├── database/              # Fichier SQLite (créé par /createdb)
├── openapi_specs/         # openapi3.yml (routage) + collection Postman
├── Dockerfile
├── docker-compose.yaml    # 2 instances : sécurisée (5001) / vulnérable (5002)
└── requirements.txt
```

### 3. Configuration

| Variable d'env | Défaut | Rôle |
|---|---|---|
| `vulnerable` | `1` | `1` = code vulnérable, `0` = version corrigée |
| `tokentimetolive` | `60` | Durée de vie du JWT (secondes) |

### 4. Modèle de données

- **users** : `id`, `username`, `password` (en clair), `email`, `admin`
- **books** : `id`, `book_title` (unique), `secret_content`, `user_id` → users.id

`/createdb` crée 3 utilisateurs (`name1`, `name2`, `admin`), chacun avec un livre.

### 5. Endpoints

| Méthode | Route | Auth | Description |
|---|---|---|---|
| GET | `/` | – | Accueil |
| GET | `/createdb` | – | Crée et remplit la base |
| GET | `/users/v1` | – | Liste des utilisateurs |
| GET | `/users/v1/_debug` | – | Tous les utilisateurs avec mot de passe et rôle admin |
| POST | `/users/v1/register` | – | Inscription |
| POST | `/users/v1/login` | – | Connexion, retourne un JWT |
| GET | `/me` | JWT | Profil de l'utilisateur connecté |
| GET | `/users/v1/{username}` | – | Détail d'un utilisateur |
| DELETE | `/users/v1/{username}` | JWT (admin) | Suppression d'un utilisateur |
| PUT | `/users/v1/{username}/email` | JWT | Modifie l'email de l'utilisateur connecté (`{username}` ignoré) |
| PUT | `/users/v1/{username}/password` | JWT | Modification du mot de passe |
| GET | `/books/v1` | – | Liste des livres |
| POST | `/books/v1` | JWT | Ajout d'un livre |
| GET | `/books/v1/{book_title}` | JWT | Contenu secret d'un livre |

### 6. Vulnérabilités connues

Activées uniquement avec `vulnerable=1` :

| Vulnérabilité | Localisation |
|---|---|
| Injection SQL | `GET /users/v1/{username}` → `models/user_model.py` (`get_user`) |
| Mass assignment (devenir admin) | `POST /users/v1/register` (champ `admin`) |
| Énumération des utilisateurs et mots de passe | `POST /users/v1/login` (messages d'erreur distincts) |
| BOLA : lecture du secret des livres d'autrui | `GET /books/v1/{book_title}` |
| BOLA : changement du mot de passe d'autrui | `PUT /users/v1/{username}/password` |
| ReDoS | `PUT /users/v1/{username}/email` (regex de validation) |

Toujours présentes, même avec `vulnerable=0` :

| Vulnérabilité | Localisation |
|---|---|
| Exposition des mots de passe | `GET /users/v1/_debug` (sans authentification) |
| Mots de passe stockés en clair | `models/user_model.py` |
| JWT signé avec une clé faible | `config.py` (`SECRET_KEY = 'random'`) |
| Pas de limitation de débit | Tous les endpoints (notamment `/login`) |
| Serveur Flask en mode debug | `app.py` (`debug=True`) |
