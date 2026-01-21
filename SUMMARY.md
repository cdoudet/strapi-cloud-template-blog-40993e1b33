# Résumé du Projet - Strapi Blog Template

## Vue d'ensemble

Ce projet est un **template de blog Strapi** prêt pour la production, conçu pour être déployé sur Strapi Cloud ou en auto-hébergement.

## Technologies utilisées

| Technologie | Version | Rôle |
|-------------|---------|------|
| Strapi | 4.21.1 | CMS Headless |
| Node.js | 18.x - 20.x | Runtime |
| React | 18.0.0 | Interface Admin |
| SQLite | (défaut) | Base de données |
| GraphQL | Plugin | API alternative |

## Structure du projet

```
├── src/
│   ├── api/           # APIs (Article, Category, Author, Global, About)
│   ├── components/    # Composants réutilisables Strapi
│   └── bootstrap.js   # Initialisation et données de seed
├── config/            # Configuration (database, server, middlewares)
├── data/              # Données de démonstration
└── public/            # Fichiers statiques
```

## Types de contenu

### Collections
- **Article** - Contenu principal du blog (titre, description, slug, cover, auteur, catégorie, blocs dynamiques)
- **Category** - Organisation du contenu (news, tech, food, nature, story)
- **Author** - Informations sur les auteurs (nom, email, avatar)

### Types uniques
- **Global** - Paramètres du site (nom, description, SEO par défaut)
- **About** - Page À propos

## Composants réutilisables

| Composant | Usage |
|-----------|-------|
| Media | Images/vidéos intégrées |
| Quote | Citations et témoignages |
| Rich-Text | Contenu texte enrichi (Markdown) |
| Slider | Carrousel d'images |
| SEO | Métadonnées et partage social |

## Configuration

### Variables d'environnement requises
```env
HOST=0.0.0.0
PORT=1337
APP_KEYS=toBeModified1,toBeModified2
API_TOKEN_SALT=tobemodified
ADMIN_JWT_SECRET=tobemodified
TRANSFER_TOKEN_SALT=tobemodified
JWT_SECRET=tobemodified
```

### Base de données supportées
- SQLite (défaut)
- MySQL / MySQL2
- PostgreSQL

## API

Les endpoints sont accessibles via REST et GraphQL :

| Endpoint | Description |
|----------|-------------|
| `/api/articles` | Liste des articles |
| `/api/categories` | Liste des catégories |
| `/api/authors` | Liste des auteurs |
| `/api/global` | Paramètres globaux |
| `/api/about` | Page À propos |

**Limites REST :** 25 items par défaut, 100 maximum

## Commandes

```bash
# Développement
npm run develop

# Production
npm run start

# Build
npm run build
```

## Fonctionnalités clés

- Workflow Draft/Publish pour les articles
- Zones dynamiques pour contenu flexible
- Gestion des médias intégrée
- Support multi-bases de données
- API GraphQL incluse
- Données de démonstration préchargées (5 articles, 5 catégories, 2 auteurs)

## Licence

MIT
