# Application de Gestion des Salaires (Payroll Management System)

## Vue d'ensemble

Cette application est un système complet de gestion des salaires conçu pour les entreprises multi-entreprises. Elle permet de gérer les employés, les cycles de paie, les bulletins de salaire, les paiements et fournit des analyses via un tableau de bord.

L'application est divisée en deux parties principales :
- **Backend** : API RESTful construite avec Node.js, TypeScript et Prisma
- **Frontend** : Application React moderne avec interface utilisateur responsive

## Architecture

### Backend
- **Technologies** : Node.js, Express, TypeScript, Prisma ORM, MySQL
- **Authentification** : JWT avec contrôle d'accès basé sur les rôles (SUPER_ADMIN, ADMIN, CASHIER, EMPLOYEE)
- **Fonctionnalités** :
  - Gestion multi-entreprises
  - Gestion des employés (CRUD)
  - Cycles de paie (PayRuns)
  - Génération de bulletins de salaire (PDF)
  - Traitement des paiements avec reçus PDF
  - Tableau de bord avec KPIs et analyses
  - Documentation API avec Swagger

### Frontend
- **Technologies** : React, Vite, Tailwind CSS, React Query, Zustand
- **Fonctionnalités** :
  - Interface utilisateur moderne et responsive
  - Gestion d'état avec Zustand
  - Requêtes API optimisées avec React Query
  - Routes protégées avec authentification
  - Support PWA (Progressive Web App)
  - Export CSV des données

### Interaction Backend-Frontend
- Le frontend consomme l'API REST du backend via Axios
- Configuration proxy Vite pour rediriger les requêtes `/api` vers `http://localhost:3000`
- Authentification JWT stockée dans localStorage
- Échange de données JSON, génération de PDFs côté backend

## Points forts

### Backend
- Architecture propre avec séparation des préoccupations (contrôleurs, services, repositories)
- TypeScript pour la sécurité des types
- Tests unitaires et d'intégration complets avec Jest
- Support Docker pour le déploiement
- Génération automatique de documentation API
- Gestion des erreurs et validation des données avec Zod

### Frontend
- Stack moderne React avec hooks et composants fonctionnels
- Gestion d'état optimisée avec Zustand
- Interface utilisateur responsive et accessible
- Capacités PWA pour utilisation hors ligne
- Optimisation des performances (chunking, lazy loading)

## Faiblesses

### Backend
- Incohérence dans la configuration de base de données : docker-compose.yml utilise PostgreSQL tandis que .env et le schéma Prisma utilisent MySQL
- Pas de limitation de taux (rate limiting) visible
- Gestion des secrets JWT dans les variables d'environnement (nécessite une sécurisation renforcée en production)

### Frontend
- Absence de tests automatisés (seulement des tests backend)
- Pas de virtualisation pour les grandes listes de données
- Gestion d'erreur limitée pour les échecs d'API

## Fonctionnalités manquantes

- Notifications en temps réel (WebSocket)
- Rapports avancés et options d'export supplémentaires
- Support multi-langues (i18n)
- Journaux d'audit pour les modifications
- Notifications par email pour les bulletins de salaire
- Gestion des congés et avantages sociaux
- Intégration avec des systèmes bancaires externes

## Fonctionnalités récemment ajoutées

### Détails employé
- Page détaillée pour chaque employé (`/employees/:id`)
- Aperçu complet des informations personnelles et professionnelles
- Historique des bulletins de salaire avec statuts et montants
- Historique des paiements avec méthodes et références
- Statistiques : nombre de bulletins, paiements effectués, total payé
- Accès direct depuis la liste des employés

### Paiement de salaire
- Fonctionnalité intégrée dans les détails employé
- Formulaire de paiement avec sélection du bulletin
- Support des méthodes de paiement : Espèces, Virement bancaire, Orange Money, Wave, Autre
- Génération automatique de reçus PDF
- Mise à jour automatique du statut des bulletins (Payé/En attente)
- Validation des montants et références

### Rôle Caissier
- **Connexion dédiée** : `caissier1@demo.com` (mot de passe identique)
- **Accès limité** : Seulement Dashboard, Paiements et Bulletins
- **Fonctionnalités de paiement** : Consultation et enregistrement des paiements
- **Sécurité renforcée** : Pas d'accès à la gestion des employés ou entreprises
- **Navigation simplifiée** : Interface adaptée aux tâches de caisse

## Bugs potentiels détectés

### Configuration
- **Incohérence base de données** : Le fichier `docker-compose.yml` spécifie PostgreSQL comme base de données, mais `.env` et `schema.prisma` utilisent MySQL. Cela peut causer des erreurs de déploiement.

### Backend
- Configuration CORS limitée à `localhost:5173` - nécessite une gestion des origines multiples en production
- Pas de validation des tokens JWT expirés côté client

### Frontend
- Routes avec chemins absolus (`/employees/company/:companyId`) peuvent entrer en conflit avec le routage relatif
- Gestion d'erreur insuffisante pour les réponses API 4xx/5xx
- Stockage des tokens JWT dans localStorage (vulnérable au XSS)

## Installation et Configuration

### Prérequis
- Node.js 18+
- MySQL 8.0+ ou PostgreSQL (résoudre l'incohérence de configuration)
- Docker (optionnel)

### Backend
```bash
cd backend
npm install
cp .env.example .env
# Configurer les variables d'environnement
npx prisma migrate dev
npx prisma db seed
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

### Docker
```bash
# Backend uniquement
cd backend
docker-compose up --build

# Ou déploiement complet (nécessite configuration cohérente)
```

## Utilisation

1. Démarrer le backend (`npm run dev` dans `/backend`)
2. Démarrer le frontend (`npm run dev` dans `/frontend`)
3. Accéder à l'application sur `http://localhost:5173`
4. Documentation API disponible sur `http://localhost:3000/api-docs`

## Tests

### Backend
```bash
cd backend
npm test                    # Tous les tests
npm test -- --coverage      # Avec couverture
npm test -- PaymentService.test.ts  # Test spécifique
```

### Frontend
Les tests frontend ne sont pas encore configurés.

## Déploiement

### Backend
- Utiliser Docker Compose pour la production
- Configurer les variables d'environnement de production
- Résoudre l'incohérence PostgreSQL/MySQL

### Frontend
- Build de production : `npm run build`
- Servir les fichiers statiques avec un serveur web (nginx, Apache)
- Configurer le proxy API pour pointer vers le backend de production

## Structure du Projet

```
/
├── backend/                 # API Backend
│   ├── src/
│   │   ├── controllers/     # Gestionnaires de routes
│   │   ├── services/        # Logique métier
│   │   ├── repositories/    # Accès aux données
│   │   ├── routes/          # Définition des routes
│   │   ├── middleware/      # Middlewares Express
│   │   └── validators/      # Validation des données
│   ├── tests/               # Tests unitaires et d'intégration
│   └── prisma/              # Schéma et migrations DB
└── frontend/                # Application React
    ├── src/
    │   ├── components/      # Composants réutilisables
    │   ├── pages/           # Pages de l'application
    │   ├── api/             # Services API
    │   ├── store/           # Gestion d'état
    │   └── hooks/           # Hooks personnalisés
    └── public/              # Assets statiques
```

## Technologies Utilisées

### Backend
- **Runtime** : Node.js 18+
- **Framework** : Express.js
- **Langage** : TypeScript
- **ORM** : Prisma
- **Base de données** : MySQL (avec incohérence PostgreSQL dans Docker)
- **Authentification** : JWT
- **Validation** : Zod
- **Tests** : Jest, Supertest
- **Documentation** : Swagger/OpenAPI
- **PDF** : PDFKit
- **Conteneurisation** : Docker

### Frontend
- **Framework** : React 19
- **Build Tool** : Vite
- **Styling** : Tailwind CSS
- **State Management** : Zustand
- **Data Fetching** : TanStack Query (React Query)
- **Routing** : React Router v7
- **Forms** : React Hook Form
- **Validation** : Zod
- **UI Components** : Radix UI
- **Charts** : Recharts
- **HTTP Client** : Axios
- **PWA** : Vite PWA Plugin

## Contribution

1. Créer une branche pour la fonctionnalité
2. Écrire des tests pour les nouvelles fonctionnalités
3. Respecter les conventions de code TypeScript/ESLint
4. Soumettre une pull request avec description détaillée

## Licence

ISC