Tâche : Dockeriser complètement le projet présent dans le dossier courant (Backend + Frontend) et rendre l’application exécutable avec Docker Compose.

Objectif :
Créer une architecture Docker propre, optimisée et prête pour le développement et le déploiement.

Instructions :

1. Analyser automatiquement la structure du projet dans le dossier courant :
- Détecter le backend
- Détecter le frontend
- Détecter les technologies utilisées

Exemples possibles :
Backend :
- Spring Boot
- Node.js
- Express
- FastAPI
- Django
- .NET

Frontend :
- Angular
- React
- Vue
- Flutter Web

2. Identifier automatiquement :
- Ports utilisés
- Variables d'environnement
- Base de données utilisée
- Dépendances nécessaires

3. Créer l’arborescence Docker complète :

Projet/
│
├── backend/
│   ├── Dockerfile
│   └── .dockerignore
│
├── frontend/
│   ├── Dockerfile
│   └── .dockerignore
│
├── docker-compose.yml
├── .env
└── README_Docker.md

4. Générer le Dockerfile Backend adapté automatiquement :

Exemples :

Si Spring Boot :
- Utiliser multi-stage build
- Maven/Gradle build
- Java optimisé
- Copier le .jar final
- Exposer le port approprié

Si FastAPI :
- Installer requirements.txt
- Uvicorn
- Optimiser l'image

Si Node :
- npm install
- npm run build
- npm start

5. Générer le Dockerfile Frontend adapté automatiquement :

Pour Angular/React/Vue :

Étape build :
- Node image

Étape production :
- Nginx image

Optimisations :
- Multi-stage build
- Réduction taille image
- Compression

6. Créer automatiquement un fichier .dockerignore pour chaque service :

Exemples :

node_modules
target
build
dist
.git
.idea
.vscode
__pycache__
*.log

7. Créer automatiquement un fichier .env :

Exemple :

BACKEND_PORT=
FRONTEND_PORT=
DB_HOST=
DB_PORT=
DB_NAME=
DB_USER=
DB_PASSWORD=

8. Créer docker-compose.yml :

Inclure automatiquement :

services:

backend:
- build
- ports
- environment
- depends_on
- restart

frontend:
- build
- ports
- depends_on

database:
(si nécessaire)
- MySQL
- PostgreSQL
- MongoDB

volumes:
- persistance des données

network:
- réseau commun

9. Ajouter des health checks :

Exemple :

healthcheck:
 test:
 interval:
 timeout:
 retries:

10. Optimiser les images :

- Multi-stage build
- Images légères (Alpine si possible)
- Réduction des couches inutiles

11. Générer un fichier README_Docker.md contenant :

# Instructions Docker

Construction :

docker-compose build

Lancement :

docker-compose up -d

Arrêt :

docker-compose down

Logs :

docker-compose logs -f

Suppression :

docker system prune -a

12. Vérifier automatiquement :

- Ports en conflit
- Dépendances manquantes
- Variables d'environnement
- Erreurs potentielles

13. Corriger automatiquement les erreurs détectées.

14. Tester que :

docker-compose up --build

démarre correctement tous les services.

15. Générer tous les fichiers directement dans le dossier courant.