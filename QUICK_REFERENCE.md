# Quick Reference - WPROJET

## 🚀 Démarrage Rapide

### Docker (Recommandé)
```bash
cd /opt/WPROJET
docker-compose up -d
docker-compose exec backend python manage.py migrate
docker-compose exec backend python manage.py createsuperuser
# Accès: http://localhost:5173
```

### Développement Local
```bash
cd /opt/WPROJET

# Backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

# Frontend (nouveau terminal)
cd frontend
npm install
npm run dev
```

## 📚 Documentation

| Document | Lien | Description |
|---|---|---|
| Guide Debian | [INSTALLATION_DEBIAN.md](docs/INSTALLATION_DEBIAN.md) | Installation complète sur Debian |
| Configuration | [CONFIGURATION.md](docs/CONFIGURATION.md) | Paramètres et configuration avancée |
| Utilisation | [USAGE.md](docs/USAGE.md) | Guide d'utilisation de l'application |
| Structure | [STRUCTURE.md](STRUCTURE.md) | Vue d'ensemble de la structure projet |

## 🔗 URLs Principales

| Service | URL | Notes |
|---|---|---|
| Application | http://localhost:5173 | Frontend React |
| Admin Django | http://localhost:8000/admin | Interface d'administration |
| API Swagger | http://localhost:8000/api/docs | Documentation interactive |
| DatabaseL | localhost:5432 | PostgreSQL |
| Redis | localhost:6379 | Cache et queue |

## 📋 Commandes Utiles

### Django Management
```bash
python manage.py migrate              # Appliquer les migrations
python manage.py createsuperuser      # Créer un admin
python manage.py collectstatic        # Collecter les assets statiques
python manage.py shell                # Shell Django interactif
python manage.py runserver            # Serveur de développement
```

### Docker
```bash
docker-compose up -d                  # Démarrer tous les services
docker-compose down                   # Arrêter tous les services
docker-compose logs -f backend        # Voir les logs
docker-compose exec backend bash      # Accéder au container
docker-compose restart                # Redémarrer les services
```

### Npm/Frontend
```bash
npm install                           # Installer les dépendances
npm run dev                           # Démarrage développement
npm run build                         # Build production
npm run preview                       # Prévisualiser le build
npm run lint                          # Vérifier la qualité du code
```

## 🔐 Comptes Initiaux

### Admin Django
- URL: http://localhost:8000/admin
- Créé avec: `python manage.py createsuperuser`

### Utilisateurs Test
```python
# Via shell Django
from django.contrib.auth import get_user_model
User = get_user_model()

# Créer un utilisateur
User.objects.create_user(username='test', password='test123', email='test@example.com')

# Lui assigner un rôle
from manage_users.models import Role, UserProfile
role = Role.objects.get(name='admin')
profile = UserProfile.objects.get(user__username='test')
profile.role = role
profile.save()
```

## 📁 Fichiers Important

| Fichier | Localisation | Description |
|---|---|---|
| settings.py | backend/config/ | Configuration Django principale |
| requirements.txt | backend/ | Dépendances Python |
| docker-compose.yml | / | Orchestration Docker |
| package.json | frontend/ | Dépendances Node.js |
| .env | / | Variables d'environnement |
| nginx.conf | docker/ | Configuration reverse proxy |

## 🆘 Dépannage

### "Connection refused"
```bash
# Vérifier les services
docker-compose ps
docker-compose logs backend
```

### "Port already in use"
```bash
# Changer les ports dans docker-compose.yml
# ou arrêter la vieille instance
docker-compose down
```

### Erreurs de migration
```bash
# Rollback
python manage.py migrate manage_projets 0001

# Refaire
python manage.py migrate
```

### Redis/Cache issues
```bash
redis-cli FLUSHALL  # Nettoyer le cache
```

## 🔑 Variables d'Environnement Clés

```env
DEBUG=False                    # Mode debug
SECRET_KEY=xxx                # Clé secrète
DB_NAME=wprojet_db           # Nom de la BD
DB_USER=wprojet_user         # Utilisateur BD
DB_HOST=localhost            # Host PostgreSQL
DATABASE_URL=...             # URL complète de la BD
REDIS_URL=redis://localhost  # URL Redis
```

## 📊 Endpoints API

### Projets
- `GET /api/projects/` - Lister
- `POST /api/projects/` - Créer
- `GET /api/projects/{id}/` - Détail
- `PUT /api/projects/{id}/` - Mettre à jour
- `DELETE /api/projects/{id}/` - Supprimer
- `GET /api/projects/{id}/progress/` - Progression

### Stocks
- `GET /api/stocks/` - Lister
- `POST /api/stocks/` - Créer
- `GET /api/stocks/low_stock_alerts/` - Alertes

### Rapports
- `GET /api/reports/` - Lister
- `POST /api/reports/` - Créer
- `GET /api/reports/{id}/download/` - Télécharger

## 🔄 Hot Reload

### Frontend
- Automatique avec `npm run dev`
- Modifications en temps réel

### Backend
- Django auto-reload avec `runserver`
- Modifications Python rechargées automatiquement

## 📱 Responsive Design

- Mobile: < 600px
- Tablet: 600px - 960px
- Desktop: > 960px

Tous les composants Material-UI sont responsive.

## 🔒 Authentification

### Token Bearer
```bash
curl -H "Authorization: Token YOUR_TOKEN" http://localhost:8000/api/projects/
```

### LDAP (si configuré)
- Utiliser les identifiants LDAP
- Les permissions sont synchronisées automatiquement

## 📈 Performance

- Pagination: 20 items par défaut
- Cache: 5 minutes par défaut
- Gzip compression: Activé
- Minification assets: Activé en production

## 🎓 Learning Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

**Questions?** Consultez la documentation complète ou créez une issue.
