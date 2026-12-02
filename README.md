# Mini-CMS

## Description

Mini-CMS est le projet fil rouge de l'Atelier Framework Côté Serveur (Laravel 13, PHP 8.3+), 3e année MDW, ISET Sidi Bouzid.

Auteur : Hayfa Hichri, groupe MDW33.

Le projet est une petite plateforme de publication : des pages publiques pour lire les articles, un back-office pour les gérer, une authentification avec deux rôles (administrateur et auteur) et une API JSON protégée par des jetons Sanctum. Les tests sont écrits avec Pest. Chaque session du cours se termine par un tag Git (`lab-01`, `lab-01b`, puis un tag par session).

## Fonctionnalités

- Pages publiques : accueil, à propos, heure du serveur, liste paginée des articles, détail d'un article.
- Filtres des articles par année, par catégorie et par tag.
- Back-office des articles : création, modification, suppression et publication/dépublication, réservé aux utilisateurs connectés.
- Un auteur ne peut modifier ou supprimer que ses propres articles ; un administrateur peut tout gérer.
- Back-office des catégories et des tags, réservé aux administrateurs.
- Inscription, connexion (avec case « se souvenir de moi ») et déconnexion.
- API JSON en lecture libre : articles paginés (filtres `category` et `tag`), catégories et tags avec leur nombre d'articles publiés.
- API JSON en écriture protégée par jeton : création, modification et suppression d'articles, avec les mêmes règles de validation et d'autorisation que le site.
- Messages de validation en français, pages d'erreur 404 et 503 dans le layout du site.
- Tests Pest : lecture de l'API, écriture de l'API, accès administrateur, visibilité des articles et autorisations.

## Installation

Prérequis : PHP 8.3 ou plus avec les extensions curl, fileinfo, mbstring, openssl, pdo_sqlite, sqlite3 et zip, Composer, Node.js LTS avec npm, et Git. La base de données est SQLite.

### Bash

```bash
git clone https://github.com/Hayfa-Hichri/mini-cms.git
cd mini-cms
composer install
npm install
npm run build
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate:fresh --seed
php artisan test
composer run dev
```

### PowerShell

```powershell
git clone https://github.com/Hayfa-Hichri/mini-cms.git
cd mini-cms
composer install
npm install
npm run build
copy .env.example .env
php artisan key:generate
New-Item database\database.sqlite -ItemType File
php artisan migrate:fresh --seed
php artisan test
composer run dev
```

La commande `php artisan migrate:fresh --seed` vide la base avant de la remplir : elle sert à reconstruire les données de démonstration sur un clone neuf. `composer run dev` lance le serveur PHP, Vite et la file d'attente. Ouvrir ensuite http://localhost:8000 (adresse de l'application, différente de celle de Vite sur le port 5173).

## Comptes de test

Le seeder crée les comptes suivants. Tous les mots de passe sont `password`.

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Administrateur | `test@example.com` | `password` |
| Auteur | e-mails aléatoires générés par la factory | `password` |

Pour afficher les e-mails des auteurs créés par le seeder :

```bash
php artisan tinker --execute="App\Models\User::where('role', 'author')->pluck('email')"
```

Le seeder crée aussi des catégories, des tags, 9 articles publiés et 3 brouillons. Pour repartir de zéro : `php artisan migrate:fresh --seed`.

## API

### Endpoints

Toutes les adresses sont préfixées par `/api`. La colonne « Jeton » indique si l'en-tête `Authorization: Bearer <jeton>` est obligatoire.

| Méthode | URI | Jeton | Rôle |
|---|---|---|---|
| GET | `/api/posts` | non | Liste paginée des articles publiés, avec `?category=<slug>`, `?tag=<slug>` et `?per_page=` (1 à 50). |
| GET | `/api/posts/{post}` | non | Détail d'un article publié. |
| POST | `/api/posts` | oui | Créer un article, réponse `201`. |
| PUT/PATCH | `/api/posts/{post}` | oui | Modifier un article, réponse `200`. |
| DELETE | `/api/posts/{post}` | oui | Supprimer un article, réponse `204`. |
| GET | `/api/categories` | non | Catégories avec le nombre d'articles publiés. |
| GET | `/api/categories/{category}` | non | Détail d'une catégorie. |
| GET | `/api/tags` | non | Tags avec le nombre d'articles publiés. |
| GET | `/api/tags/{tag}` | non | Détail d'un tag. |
| POST | `/api/login` | non | Connexion, réponse `201` avec un jeton. |
| POST | `/api/logout` | oui | Révoque le jeton utilisé, réponse `204`. |
| GET | `/api/user` | oui | Compte associé au jeton. |

Les réponses de liste sont des collections JSON avec `data`, `links` et `meta` (pagination).

### Authentification par jeton

La connexion accepte un corps JSON `email` / `password` :

```http
POST /api/login
Content-Type: application/json

{
    "email": "test@example.com",
    "password": "password"
}
```

La réponse contient un jeton Sanctum :

```json
{
    "token": "1|un-jeton-tres-long",
    "token_type": "Bearer"
}
```

Ce jeton s'envoie ensuite dans l'en-tête de chaque requête protégée :

```http
Authorization: Bearer 1|un-jeton-tres-long
Accept: application/json
```

La déconnexion révoque uniquement le jeton présenté : un jeton déjà révoqué ou absent provoque une réponse `401`. Le groupe `api` n'utilise ni session ni cookie : chaque client doit donc envoyer son jeton à chaque requête.

### Codes d'erreur

Les erreurs sont renvoyées en JSON, avec un champ `message` (et un champ `errors` pour les erreurs de validation).

| Code | Quand |
|---|---|
| `401` | Jeton absent, invalide ou révoqué sur une route protégée. |
| `403` | Jeton valide, mais l'utilisateur n'a pas le droit : article d'un autre auteur, ou compte non administrateur. |
| `404` | Article, catégorie ou tag inconnu. |
| `422` | Validation échouée (champ manquant, slug déjà pris, corps trop court…) ou slug inconnu dans `?category=` ou `?tag=`. |

### Exemple curl.exe

Après avoir obtenu un jeton avec `POST /api/login`, on révoque ce jeton avec :

```bash
curl.exe -X POST -H "Accept: application/json" -H "Authorization: Bearer VOTRE_JETON" http://localhost:8000/api/logout
```

La réponse `204` n'a pas de corps : la commande n'affiche donc rien. Remplacer `VOTRE_JETON` par un jeton réel obtenu dans Postman ; ne jamais écrire un vrai jeton dans ce fichier.

## Captures d'écran

### Session 01

![Page d'accueil de Mini-CMS](screenshots/s01-accueil.png)

![Sortie de php artisan route:list](screenshots/s01-route-list.png)

### Session 02

![Page À propos](screenshots/s02-a-propos.png)

### Session 03

![Page d'accueil avec le layout](screenshots/s03-accueil.png)

![Liste des articles](screenshots/s03-articles.png)

![Détail d'un article](screenshots/s03-article.png)

### Session 04

![Liste des articles](screenshots/s04-articles.png)

### Session 05

![Liste paginée des articles](screenshots/s05-articles.png)

![Formulaire avec erreurs de validation](screenshots/s05-formulaire.png)

### Session 06

![Formulaire de modification prérempli](screenshots/s06-modification.png)

![Confirmation de suppression](screenshots/s06-suppression.png)

### Session 07

![Liste des articles avec leur catégorie, leur auteur et leurs tags](screenshots/s07-liste-relations.png)

![Page d'un article avec ses tags et les articles de la même catégorie](screenshots/s07-detail-tags.png)

### Session 08

![Formulaire de modification avec la catégorie et les tags](screenshots/s08-formulaire-relations.png)

![Page des articles d'une catégorie](screenshots/s08-page-categorie.png)

### Session 09

![Page d'un article avec le message flash « Article créé. »](screenshots/s09-message-flash.png)

![Page Article introuvable pour un identifiant inexistant](screenshots/s09-article-introuvable.png)

### Session 10

Back-office des catégories et des tags, messages de validation en français, pages 404 et 503 dans le layout du site.

![Formulaire de catégorie envoyé vide, avec les messages de validation en français](screenshots/s10-validation.png)

![Page 404 du site pour une adresse inconnue](screenshots/s10-404.png)

### Session 11

![Barre de navigation d'un utilisateur connecté, avec le message « Vous êtes connecté. »](screenshots/s11-connexion.png)

![Page 403 quand un auteur ouvre la modification de l'article d'un autre auteur](screenshots/s11-interdit.png)

### Session 12

![Page 403 « Réservé aux administrateurs. » pour un compte auteur sur /admin/tags](screenshots/s12-admin-interdit.png)

![Barre de navigation d'un compte auteur, sans les liens Catégories et Tags](screenshots/s12-menu-auteur.png)

### Session 13

![Postman : réponse JSON de GET /api/posts?per_page=2, avec data, links et meta](screenshots/s13-postman-liste.png)

![Postman : réponse 422 de GET /api/posts?per_page=500, avec le message en français](screenshots/s13-postman-422.png)

### Session 14

![Postman : POST /api/posts avec un jeton Bearer, onglet Body, réponse 201 Created](screenshots/s14-postman-201.png)

![Postman : PUT sur l'article d'un autre auteur, réponse 403](screenshots/s14-postman-403.png)

## Choix d'architecture

### Pourquoi les écritures de l'API passent par PostPolicy

La création, la modification et la suppression d'un article sont soumises aux mêmes règles sur le site et dans l'API. Ces règles vivent dans une seule classe, `PostPolicy` : un auteur peut modifier son propre article, un administrateur peut modifier tous les articles. Du côté du site, le contrôleur et les Form Requests appellent `$this->authorize()` ; du côté de l'API, `UpdatePostRequest::authorize()` vérifie `$this->user()->can('update', $this->route('post'))` et `destroy` appelle `Gate::authorize('delete', $post)`. L'intérêt est qu'il n'existe qu'un seul endroit à corriger si la règle change : les deux portes changent ensemble, et l'API ne peut pas devenir un raccourci qui contourne les droits du site. C'est aussi pour cela que l'ordre des contrôles est important : l'authentification répond `401`, puis la policy répond `403`, et seulement ensuite la validation répond `422`.

### Pourquoi preventLazyLoading est activé

Quand une relation est lue dans une boucle sans chargement anticipé, Eloquent exécute une requête par élément : c'est le problème N+1. Sur une liste de vingt articles, cela peut faire vingt requêtes supplémentaires pour la catégorie ou les tags, sans que rien ne le signale. Dans `AppServiceProvider`, l'option `Model::preventLazyLoading(! app()->isProduction())` transforme ce problème silencieux en erreur visible pendant le développement : on est donc obligé d'utiliser `with()`, `load()` ou `withCount()`. En production l'option est désactivée, pour qu'une relation oubliée ne casse pas le site devant un visiteur. Comme la même détection s'applique aux tests, un test qui passe garantit aussi que les relations sont chargées correctement.

### Pourquoi l'API utilise des jetons et non la session

Le groupe de routes `api` est sans état : il n'ouvre ni session ni cookie. Or un client qui n'est pas un navigateur (une application, un script, Postman) ne peut pas conserver un cookie de session comme le ferait un navigateur. Le jeton Sanctum résout ce problème : le client s'authentifie une fois avec `POST /api/login`, reçoit un jeton, puis le présente dans l'en-tête `Authorization: Bearer` à chaque requête. Chaque appareil possède son propre jeton, et `POST /api/logout` ne révoque que celui qui est présenté : les autres appareils restent connectés. C'est plus adapté qu'une session à une API consommée par plusieurs types de clients.
