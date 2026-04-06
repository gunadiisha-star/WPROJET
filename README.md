# WPROJET - Application de Gestion de Projets et de Stocks

Une application web complète pour la gestion intégrée des projets (de l'initiation à la recette), de l'inventaire, la génération de rapports multi-formats, et plus encore.

## 🎯 Fonctionnalités

- **Gestion des Projets** : Suivi complet du cycle de vie des projets (Initiation → Recette → Clôture)
- **Gestion des Stocks** : Inventaire en temps réel avec alertes de stock faible
- **Génération de Rapports** : PDF, CSV, Excel et PowerPoint avec graphiques et sparklines
- **Thématisation Personnalisable** : Modification des couleurs et du thème de l'application
- **Upload de Fichiers** : Support PDF et CSV pour les documents de projet
- **Gestion Utilisateurs** : Création d'utilisateurs avec système de rôles et permissions
- **Intégration LDAP** : Connexion via l'annuaire d'entreprise
- **Logo Entreprise** : Affichage du logo de l'entreprise dans l'interface
- **Architecture Conteneurisée** : Docker et Docker Compose pour déploiement facile
- **API REST Complète** : Documentation Swagger intégrée

## 🏗️ Architecture

```
WPROJET/
├── backend/              # Django REST Framework
│   ├── manage_projects/  # Gestion des projets
│   ├── manage_stocks/    # Gestion des stocks
│   ├── manage_users/     # Gestion des utilisateurs & LDAP
│   ├── manage_reports/   # Génération des rapports
│   ├── manage_themes/    # Gestion des thèmes
│   └── config/           # Configuration globale Django
├── frontend/             # React + Vite
│   ├── src/
│   │   ├── pages/       # Pages de l'application
│   │   ├── components/  # Composants réutilisables
│   │   └── services/    # Services API
│   └── package.json
├── docker/              # Fichiers Docker
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── nginx.conf
└── docs/                # Documentation
```

## 📋 Prérequis

### Pour le Développement
- Python 3.11+
- Node.js 20+
- PostgreSQL 15+
- Redis 7+
- Docker & Docker Compose (optionnel)

### Pour la Production (Debian)
- Debian 11 ou 12
- Ubuntu 22.04 LTS ou 24.04 LTS

## 🚀 Démarrage Rapide (Docker)

### 1. Cloner le répertoire
```bash
git clone https://github.com/votre-repo/WPROJET.git
cd WPROJET
```

### 2. Configuration
```bash
cp .env.example .env
# Éditer .env avec vos paramètres
nano .env
```

### 3. Lancer l'application
```bash
docker-compose up -d
```

### 4. Initialiser la base de données
```bash
docker-compose exec backend python manage.py migrate
docker-compose exec backend python manage.py createsuperuser
docker-compose exec backend python manage.py loaddata initial_data
```

### 5. Accès
- **Application** : http://localhost:5173
- **Admin Django** : http://localhost:8000/admin
- **API Swagger** : http://localhost:8000/api/docs/

## 📝 Configuration de Développement

### Backend (Django)

```bash
# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

# Installer les dépendances
cd backend
pip install -r requirements.txt

# Configuration
cp .env.example .env

# Migrations
python manage.py migrate

# Créer un superutilisateur
python manage.py createsuperuser

# Lancer le serveur
python manage.py runserver
```

### Frontend (React)

```bash
# Installer les dépendances
cd frontend
npm install

# Démarrage du serveur de développement
npm run dev

# Build pour la production
npm run build
```

## 🔧 Configuration LDAP

Éditer le fichier `backend/config/settings.py` :

```python
AUTH_LDAP_SERVER_URI = "ldap://votre-serveur-ldap.com:389"
AUTH_LDAP_BIND_DN = "cn=admin,dc=example,dc=com"
AUTH_LDAP_BIND_PASSWORD = "mot_de_passe"
AUTH_LDAP_USER_SEARCH_BASE = "ou=users,dc=example,dc=com"
```

## 📊 API REST Endpoints

### Projets
- `GET /api/projects/` - Lister les projets
- `POST /api/projects/` - Créer un projet
- `GET /api/projects/{id}/` - Détail d'un projet
- `PUT /api/projects/{id}/` - Mettre à jour un projet
- `DELETE /api/projects/{id}/` - Supprimer un projet
- `GET /api/projects/{id}/progress/` - Progression d'un projet

### Stocks
- `GET /api/stocks/` - Lister les stocks
- `POST /api/stocks/` - Créer un stock
- `GET /api/stocks/low_stock_alerts/` - Alertes de stock faible
- `POST /api/stocks/{id}/add_movement/` - Enregistrer un mouvement

### Rapports
- `GET /api/reports/` - Lister les rapports
- `POST /api/reports/` - Créer un rapport
- `GET /api/reports/{id}/download/` - Télécharger un rapport
- `POST /api/reports/{id}/regenerate/` - Régénérer un rapport

### Thèmes
- `GET /api/themes/` - Lister les thèmes
- `POST /api/themes/` - Créer un thème
- `GET /api/themes/active/` - Obtenir le thème actif
- `POST /api/themes/{id}/set_active/` - Activer un thème

### Utilisateurs
- `GET /api/users/me/` - Profil de l'utilisateur courant
- `GET /api/users/` - Lister les utilisateurs
- `POST /api/users/{id}/assign_role/` - Assigner un rôle

## 📱 Rôles et Permissions

### Rôles disponibles
- **Administrateur** : Accès complet à toutes les fonctionnalités
- **Responsable de Projet** : Création et gestion des projets
- **Responsable d'Équipe** : Suivi et mise à jour des projets
- **Membre d'Équipe** : Vue et mise à jour limitée
- **Lecteur** : Accès en lecture seule

## 🔐 Sécurité

- Authentification par token REST
- LDAP pour l'intégration d'entreprise
- CORS configuré
- Validation des droits sur toutes les endpoints
- HTTPS en production (SSL/TLS)

## 📈 Performance

- Pagination des résultats (20 par défaut)
- Mise en cache avec Redis
- Tasks asynchrones avec Celery
- Compression Gzip activée
- Minification des assets frontend

## 🐛 Dépannage

### Problème : Base de données ne se connecte pas
```bash
docker-compose logs postgres
# Vérifier les identifiants dans .env
```

### Problème : Port déjà utilisé
```bash
# Changer les ports dans docker-compose.yml
# ou arrêter le service existant
docker-compose down
```

### Problème : Frontend ne se charge pas
```bash
docker-compose logs frontend
# Vérifier VITE_API_URL dans les variables d'environnement
```

## 📚 Documentation Complète

Voir le dossier `docs/` pour :
- [Guide d'Installation Debian](docs/INSTALLATION_DEBIAN.md)
- [Guide de Configuration](docs/CONFIGURATION.md)
- [Guide API](docs/API.md)
- [Guide d'Administration](docs/ADMIN.md)

## 🤝 Contribution

Les contributions sont bienvenues ! Veuillez créer une branche pour vos modifications.

## 📄 Licence

MIT License - Voir LICENSE pour les détails

## 👥 Auteurs

- NGUESSSAN Akaffou G (Développement)

## 📞 Support

Pour les problèmes ou questions, créez une issue dans le repository.

---

**Version** : 1.0.0  
**Dernière mise à jour** : 2024
