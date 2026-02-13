# AvenirLab Backend

Backend Symfony 6.4 pour l'application AvenirLab avec authentification JWT.

## Fonctionnalités

- ✅ Authentification par email et mot de passe
- ✅ Inscription (Register)
- ✅ Connexion (Login)
- ✅ JWT Authentication
- ✅ CORS configuré
- ✅ Validation des données

## Prérequis

- PHP 8.1 ou supérieur
- Composer
- SQLite (par défaut) ou MySQL/PostgreSQL

## Installation

1. Installer les dépendances :
```bash
composer install
```

2. Configurer la base de données dans `.env.local` :
```env
DATABASE_URL="sqlite:///%kernel.project_dir%/var/data.db"
```

Ou pour MySQL :
```env
DATABASE_URL="mysql://user:password@127.0.0.1:3306/avenirlab?serverVersion=8.0"
```

3. Générer les clés JWT (déjà fait) :
```bash
php bin/console lexik:jwt:generate-keypair
```

4. Exécuter les migrations :
```bash
php bin/console doctrine:migrations:migrate
```

## API Endpoints

### Inscription (Register)

**POST** `/api/register`

Body (JSON):
```json
{
  "email": "user@example.com",
  "password": "password123",
  "roles": ["ROLE_USER"] // Optionnel, par défaut ROLE_USER
}
```

Réponse (201 Created):
```json
{
  "success": true,
  "message": "Utilisateur créé avec succès",
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "roles": ["ROLE_USER"]
    },
    "token": "eyJ0eXAiOiJKV1QiLCJhbGc..."
  }
}
```

### Connexion (Login)

**POST** `/api/login`

Body (JSON):
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Réponse (200 OK):
```json
{
  "success": true,
  "message": "Connexion réussie",
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "roles": ["ROLE_USER"]
    },
    "token": "eyJ0eXAiOiJKV1QiLCJhbGc..."
  }
}
```

### Profil utilisateur (Me)

**GET** `/api/me`

Headers:
```
Authorization: Bearer {token}
```

Réponse (200 OK):
```json
{
  "success": true,
  "data": {
    "id": 1,
    "email": "user@example.com",
    "roles": ["ROLE_USER"]
  }
}
```

## Structure du projet

```
AvenirLab-Backend/
├── config/
│   ├── packages/
│   │   ├── security.yaml      # Configuration Security + JWT
│   │   ├── lexik_jwt_authentication.yaml
│   │   └── nelmio_cors.yaml
│   └── jwt/                    # Clés JWT
├── migrations/                 # Migrations Doctrine
├── src/
│   ├── Controller/
│   │   └── Api/
│   │       └── AuthController.php  # Login, Register, Me
│   ├── Entity/
│   │   └── User.php           # Entité User
│   └── Repository/
│       └── UserRepository.php
└── var/
    └── data.db                # Base de données SQLite
```

## Configuration CORS

Les origines autorisées par défaut :
- `http://localhost:3000`
- `http://localhost:5173`
- `http://localhost:5174`

Pour modifier, éditez `config/packages/nelmio_cors.yaml`.

## Tests

Pour tester l'API avec curl :

### Inscription
```bash
curl -X POST http://localhost:8000/api/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'
```

### Connexion
```bash
curl -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'
```

### Profil
```bash
curl -X GET http://localhost:8000/api/me \
  -H "Authorization: Bearer {token}"
```

## Développement

Démarrer le serveur de développement :
```bash
symfony server:start
```

Ou avec PHP built-in server :
```bash
php -S localhost:8000 -t public
```

## Technologies utilisées

- Symfony 6.4
- Doctrine ORM
- Lexik JWT Authentication Bundle
- Nelmio CORS Bundle
- Symfony Security

## Auteur

Créé pour AvenirLab
