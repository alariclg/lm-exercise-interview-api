# Serveur d'authentification JWT

Serveur Express avec authentification JWT et middleware de vérification.

## Installation

```bash
npm install
```

## Démarrage

```bash
npm start
```

Ou en mode développement avec nodemon :

```bash
npm run dev
```

## Utilisation

### 1. S'authentifier

**Requête :**

```bash
POST http://localhost:3000/auth
Content-Type: application/json

{
  "password": "lepiremotdepasse"
}
```

**Réponse :**

```json
{
  "message": "Authentification réussie",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 2. Accéder aux routes protégées

Utilisez le token reçu dans le header Authorization :

**Requête :**

```bash
GET http://localhost:3000/protected
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Réponse :**

```json
{
  "message": "Vous avez accès à cette route protégée !",
  "user": {
    "authenticated": true,
    "timestamp": 1703254800000,
    "iat": 1703254800,
    "exp": 1703341200
  }
}
```

## Routes disponibles

- `GET /` - Route publique
- `POST /auth` - Authentification (mot de passe: "lepiremotdepasse")
- `GET /protected` - Route protégée (nécessite un token JWT)
- `GET /dashboard` - Route protégée (nécessite un token JWT)

## Exemple avec curl

```bash
# 1. S'authentifier
TOKEN=$(curl -X POST http://localhost:3000/auth \
  -H "Content-Type: application/json" \
  -d '{"password":"lepiremotdepasse"}' \
  | jq -r '.token')

# 2. Accéder à une route protégée
curl http://localhost:3000/protected \
  -H "Authorization: Bearer $TOKEN"
```
# lm-exercise-interview-api
