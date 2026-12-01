# Gestion des demandes

Application web Full Stack de gestion et de suivi des demandes, développée dans le cadre d'un test technique.

## 1. Présentation du projet

L'application permet de centraliser la gestion des demandes à travers une interface web intuitive.

### Fonctionnalités principales

- Création d'une demande avec le nom du client et son besoin.
- Consultation des demandes dans un tableau.
- Modification des informations d'une demande.
- Suppression d'une demande.
- Mise à jour du statut : En attente, En cours ou Terminée.
- Filtrage des demandes par statut.
- Affichage de statistiques sur le tableau de bord.

## 2. Technologies utilisées

| Domaine           | Technologies            |
|---                |---                      |
| Frontend          | React, TypeScript, Vite |
| Style             | Tailwind CSS            |
| Communication API | Axios                   |
| Backend           | PHP, Symfony            |
| ORM               | Doctrine                |
| Base de données   | MySQL / MariaDB         |
| API               | API REST                |

## 3. Installation et lancement

### Prérequis

- PHP 8.4 ou supérieur
- Composer
- Node.js et npm
- MySQL ou MariaDB
- Git

### 3.1 Cloner le projet

```bash
git clone https://github.com/jaafriwassim/Test_Seomaniak_Wassim_2026.git
cd Test_Seomaniak_Wassim_2026
```

### 3.2 Configuration du backend

```bash
cd backend
composer install
```

Créer le fichier `.env.local` à partir de `.env.example`, puis configurer la connexion à la base de données :

```env
DATABASE_URL="mysql://root:@127.0.0.1:3306/gestion_demandes?serverVersion=10.11.16-MariaDB&charset=utf8mb4"
```

Adapter les identifiants selon votre configuration locale.

Créer la base de données et exécuter les migrations :

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

Lancer le serveur Symfony :

```bash
symfony server:start --port=8000
```

Le backend sera accessible à l'adresse :

`http://127.0.0.1:8000`

### 3.3 Configuration du frontend

Dans un autre terminal :

```bash
cd frontend
npm install
```

Créer un fichier `.env.local` à partir de `.env.example` :

```env
VITE_API_URL=http://127.0.0.1:8000/api
```

Lancer le frontend :

```bash
npm run dev
```

L'application sera accessible à l'adresse :

`http://localhost:5173`

## 4. Routes API

| Méthode | Endpoint                    | Description                   |
|---      |---                          |---                            |
| GET     | `/api/demandes`             | Récupérer toutes les demandes |
| POST    | `/api/demandes`             | Créer une demande             |
| PUT     | `/api/demandes/{id}`        | Modifier une demande          |
| PATCH   | `/api/demandes/{id}/statut` | Modifier le statut            |
| DELETE  | `/api/demandes/{id}`        | Supprimer une demande         |

Les données sont échangées au format JSON.

## 5. Structure du projet

```text
Test_Seomaniak_Wassim_2026/
│
├── backend/
│   ├── config/
│   │   └── packages/
│   │       └── nelmio_cors.yaml
│   ├── migrations/
│   ├── src/
│   │   ├── Controller/
│   │   │   └── Api/
│   │   │       └── DemandeController.php
│   │   ├── Entity/
│   │   └── Repository/
│   ├── tests/
│   │   └── Controller/
│   │       └── Api/
│   │           └── DemandeControllerTest.php
│   ├── .env.example
│   └── composer.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.tsx
│   │   │   ├── StatsCard.tsx
│   │   │   ├── DemandeForm.tsx
│   │   │   └── DemandeTable.tsx
│   │   ├── services/
│   │   │   └── demandeService.ts
│   │   ├── types/
│   │   │   └── demande.ts
│   │   └── App.tsx
│   ├── .env.example
│   └── package.json
│
└── README.md
```

## 6. Tests

Un test fonctionnel vérifie le fonctionnement de la route GET `/api/demandes`, notamment le succès de la réponse HTTP et son type de contenu JSON.

Exécuter les tests depuis le dossier `backend` :

```bash
php bin/phpunit
```

## 7. Choix techniques

- **React avec TypeScript :** séparation de l'interface en composants réutilisables et amélioration de la fiabilité du code grâce au typage.
- **Tailwind CSS :** création d'une interface responsive et cohérente.
- **Symfony :** organisation du backend selon une architecture structurée et développement d'une API REST.
- **Doctrine ORM :** simplification des opérations de persistance et de manipulation des données.
- **MySQL / MariaDB :** stockage relationnel des demandes.
- **Axios :** centralisation et simplification des échanges HTTP entre le frontend et le backend.

L'architecture sépare clairement le frontend et le backend afin de faciliter la maintenance et les évolutions futures.

## 8. Temps passé

**Temps total :** environ 4 heures, de 10h30 à 14h30 le 19/11/2026.

Projet réalisé dans le cadre d'un test technique Full Stack.