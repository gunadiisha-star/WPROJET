# 🎉 BIENVENUE DANS WPROJET

Votre application **WPROJET** est maintenant prête ! Voici comment commencer.

## ✨ Qu'avez-vous reçu?

### ✅ Backend Complet (Django REST Framework)
- **5 Applications Django** : Projets, Stocks, Utilisateurs, Rapports, Thèmes
- **API REST Complète** : 30+ endpoints avec documentation Swagger
- **Authentification** : Token REST + intégration LDAP
- **Génération de Rapports** : PDF, CSV, Excel, PowerPoint
- **Tâches Asynchrones** : Celery + Redis
- **Gestion de Thèmes** : Personnalisation complète des couleurs et apparence

### ✅ Frontend Moderne (React + Vite)
- **6 Pages Principales** : Dashboard, Projets, Stocks, Rapports, Paramètres, Login
- **Interface Responsive** : Fonctionne parfaitement sur mobile, tablet, desktop
- **Graphiques Interactifs** : Charts avec Recharts
- **Material Design** : Interface professionnelle avec Material-UI
- **Gestion des Thèmes** : Mode clair/sombre avec personnalisation

### ✅ Infrastructure Conteneurisée
- **Docker & Docker Compose** : Déploiement en un seul commande
- **PostgreSQL** : Base de données robuste
- **Redis** : Cache et queue
- **Nginx** : Reverse proxy performant
- **SSL/HTTPS** : Support complet

### ✅ Documentation Complète
- **README.md** : Vue d'ensemble générale
- **QUICK_REFERENCE.md** : Guide de référence rapide
- **STRUCTURE.md** : Arborescence détaillée du projet
- **docs/INSTALLATION_DEBIAN.md** : Guide complet pour Debian (20+ pages)
- **docs/CONFIGURATION.md** : Paramètres avancés
- **docs/USAGE.md** : Guide d'utilisation de l'application

## 🚀 Démarrage Rapide (5 minutes)

### Option 1 : Docker (Recommandé)

```bash
# 1. Aller dans le répertoire
cd /chemin/vers/WPROJET

# 2. Lancer l'application
docker-compose up -d

# 3. Initialiser la base de données
docker-compose exec backend python manage.py migrate
docker-compose exec backend python manage.py createsuperuser

# 4. Accéder à l'application
# Application: http://localhost:5173
# Admin: http://localhost:8000/admin
# API: http://localhost:8000/api/docs/
```

### Option 2 : Développement Local (Debian/Ubuntu)

```bash
# 1. Backend
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

# 2. Frontend (nouveau terminal)
cd frontend
npm install
npm run dev
```

### Option 3 : Production sur Debian

Voir le **[Guide d'Installation Debian](docs/INSTALLATION_DEBIAN.md)** (détaillé étape par étape)

## 📖 Documentation Essentielle

| Document | Liaison | Pour |
|---|---|---|
| **README.md** | Premier fichier à lire | Vue d'ensemble générale |
| **QUICK_REFERENCE.md** | Référence rapide | Commandes et URLs usuelles |
| **docs/INSTALLATION_DEBIAN.md** | Guide complet Debian | Installation sur serveur Linux |
| **docs/USAGE.md** | Guide utilisateur | Comment utiliser l'application |
| **docs/CONFIGURATION.md** | Configuration avancée | Paramètres personnalisés |

## 🔑 Fonctionnalités Principales

### 1️⃣ Gestion des Projets
- Créer et suivre les projets du début à la fin
- 6 phases : Initiation → Planification → Exécution → Suivi → Recette → Clôture
- Progressions automatiques
- Gestion d'équipe
- Upload de documents (PDF, CSV)

### 2️⃣ Gestion des Stocks
- Inventaire en temps réel
- Mouvements de stock (entrée, sortie, ajustement)
- Alertes de stock faible
- Historique complet et traçabilité
- Catégorisation et localisation

### 3️⃣ Génération de Rapports
- **PDF** : Mise en forme professionnelle
- **CSV** : Données structurées
- **Excel** : Feuilles de calcul
- **PowerPoint** : Présentations
- Planification automatique
- Distribution par email

### 4️⃣ Gestion Utilisateurs
- 5 rôles prédéfinis (Admin, Manager, Lead, Membre, Lecteur)
- Permissions granulaires
- Intégration LDAP (optionnel)
- Profils utilisateur complets
- Audit trail complet

### 5️⃣ Thèmes et Personnalisation
- Thèmes prédéfinis
- Couleurs complètement personnalisables
- Mode sombre/clair
- Logo d'entreprise
- Branding personnalisé

## 🔐 Sécurité

- ✅ Authentification par token
- ✅ CORS configuré
- ✅ Permissions sur tous les endpoints
- ✅ HTTPS en production
- ✅ Protection CSRF et XSS
- ✅ Audit trail des actions

## 📁 Structure du Projet

```
WPROJET/
├── backend/          ← API Django (port 8000)
├── frontend/         ← App React (port 5173)
├── docker/           ← Configuration Docker
├── docs/             ← Documentation
├── scripts/          ← Scripts utilitaires
└── README.md         ← Démarrer ici!
```

## 🛠️ Environnement Requis

### Pour le Développement
- Docker (recommandé) OU
- Python 3.11+
- Node.js 20+
- PostgreSQL 15+
- Redis 7+

### Pour la Production (Debian)
- Debian 11/12 ou Ubuntu 22.04+
- Accès root/sudo
- 4 GB RAM minimum
- 50 GB disque
- Internet connexion

## ⚡ Commandes Utiles

```bash
# Docker
docker-compose up -d              # Démarrer
docker-compose down               # Arrêter
docker-compose logs -f backend    # Voir logs

# Django
python manage.py migrate          # Appliquer migrations
python manage.py createsuperuser  # Admin
python manage.py shell            # Python interactif

# Frontend
npm run dev                        # Développement
npm run build                      # Build
npm run lint                       # Vérifier code
```

## 📞 Besoin d'Aide?

1. **Consulter** le [README.md](README.md)
2. **Vérifier** le [QUICK_REFERENCE.md](QUICK_REFERENCE.md)
3. **Lire** le guide complet pour votre plateforme
4. **Vérifier** les logs `docker-compose logs`
5. **Créer** une issue sur le repository

## 🎯 Prochaines Étapes

### Immédiat
- [ ] Lire le README.md
- [ ] Choisir Docker ou développement local
- [ ] Lancer l'application
- [ ] Créer un compte admin
- [ ] Tester les fonctionnalités principales

### Court Terme
- [ ] Configurer les connexions LDAP (optionnel)
- [ ] Personaliser les thèmes
- [ ] Créer les premiers projets/stocks
- [ ] Configurer les rapports planifiés

### Moyen Terme (Production)
- [ ] Suivre le guide d'installation Debian
- [ ] Configurer SSL/HTTPS
- [ ] Mettre en place les sauvegardes
- [ ] Configurer le monitoring

## 📊 Statistiques du Projet

- **60+ fichiers** créés
- **5 000+ lignes** de code
- **30+ endpoints** API
- **6 pages** React complètes
- **5 applications** Django intégrées
- **Documentation** au format markdown

## ✨ Points Forts de WPROJET

✅ **Production Ready** - Prêt pour déploiement  
✅ **Scalable** - Architecture moderne et robuste  
✅ **Secure** - Authentification et permissions  
✅ **Documented** - Documentation complète  
✅ **Customizable** - Thèmes et configurations  
✅ **Containerized** - Docker tout inclus  

## 🎓 Resources d'Apprentissage

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [React Documentation](https://react.dev/)
- [Vite Guide](https://vitejs.dev/)
- [Docker Docs](https://docs.docker.com/)

---

## 🚀 Commencez Maintenant!

```bash
# Ouvrir le projet
cd WPROJET

# Lancer avec Docker (+ simple)
docker-compose up -d

# Ou lancer la version dev
./scripts/start-dev.sh
```

**Merci d'utiliser WPROJET! Bon développement!** 🎉

---

**Questions ou problèmes?**  
Consultez la documentation ou créez une issue sur le repository.

