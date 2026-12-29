# 🚗 Location de Voitures (Django)

Application web de location de voitures développée avec **Django 5**, **Tailwind CSS v4**, **DaisyUI v5**, **PostgreSQL**, **Stripe** et **Docker**.

## ✨ Fonctionnalités

- **Catalogue de véhicules** : liste des voitures disponibles avec pagination, recherche et filtrage par marque et modèle.
- **Détails & galerie d'images** : carousel d'images interactif, caractéristiques techniques, tarifs (TND/jour) et périodes indisponibles.
- **Authentification sécurisée** : inscription client (CIN, téléphone, email, mot de passe), vérification par **code OTP** envoyé par email et connexion/déconnexion.
- **Favoris** : ajout et retrait de véhicules favoris avec compteur en temps réel dans la barre de navigation.
- **Réservations & gestion des locations** : choix des dates via *Flatpickr* (désactivation des dates déjà réservées), suivi des demandes (*En attente*, *Acceptée*, *Refusée*), locations en cours et terminées.
- **Notifications** : centre de notifications dans la navbar pour les utilisateurs connectés.
- **Paiement en ligne** : intégration **Stripe** (paiement partiel ou complet).
- **Interface responsive** : navigation adaptée mobile/tablette/desktop avec menu hamburger, grilles flexibles et composants DaisyUI.
- **Déploiement** : prêt pour **Docker / Docker Compose**, **Gunicorn**, **WhiteNoise** et **Nginx**.

## 🛠️ Stack Technique

| Couche | Technologie |
| --- | --- |
| Backend | Python 3.12, Django >= 5.0 |
| Base de données | PostgreSQL 16 |
| Frontend | Tailwind CSS v4, DaisyUI v5, django-lucide, Flatpickr |
| Paiement | Stripe |
| Médias & Statiques | Pillow, WhiteNoise, Cloudinary (optionnel) |
| Serveur & Conteneurisation | Gunicorn, Nginx, Docker, Docker Compose |

## 📁 Structure du projet

```text
Location_voiture_Deploy/
├── Client/            # Comptes clients, authentification, OTP
├── Favori/            # Gestion des voitures favorites + context processor
├── Location/          # Réservations, suivi et emails de confirmation
├── Location_Voiture/  # Configuration principale Django (settings, urls, wsgi)
├── Notification/      # Notifications utilisateur + context processor
├── payments/          # Intégration des paiements Stripe
├── SecureToken/       # Gestion des jetons sécurisés (OTP)
├── Voiture/           # Marques, modèles, voitures, galerie et vues publiques
├── nginx/             # Configuration Nginx pour la production
├── static/            # Fichiers statiques (CSS, images, vidéo header)
├── docker-compose.yml
├── docker-compose.prod.yml
├── Dockerfile
├── manage.py
└── requirements.txt
```

## ⚙️ Variables d'environnement (`.env`)

Créez un fichier `.env` à la racine du projet :

```env
SECRET_KEY=votre_cle_secrete_django
CSRF_TRUSTED_ORIGINS=http://localhost:8000,http://127.0.0.1:8000

# Base de données PostgreSQL
POSTGRES_DB=mydb
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
POSTGRES_HOST=db

# Email (SMTP Gmail)
EMAIL_HOST_USER=votre_email@gmail.com
EMAIL_HOST_PASSWORD=votre_mot_de_passe_application
DEFAULT_FROM_EMAIL=votre_email@gmail.com

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
```

## 🚀 Installation et lancement

### Option 1 : Avec Docker Compose (Recommandé)

```bash
# Construire et lancer les conteneurs (web + PostgreSQL)
docker compose up --build
```

Appliquer les migrations et créer un superutilisateur dans un autre terminal :

```bash
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

L'application sera accessible sur : `http://localhost:8000`

### Option 2 : En local (sans Docker)

```bash
# 1. Créer et activer l'environnement virtuel
python -m venv myenv
# Windows :
myenv\Scripts\activate
# Linux / macOS :
source myenv/bin/activate

# 2. Installer les dépendances Python
pip install -r requirements.txt

# 3. Configurer le fichier .env (avec POSTGRES_HOST=localhost)

# 4. Lancer les migrations et le serveur
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## 🔗 Routes principales

| Route | Description |
| --- | --- |
| `/` | Page d'accueil et recherche rapide |
| `/voitures/` | Catalogue complet avec filtres marque/modèle |
| `/voitures/<id>/` | Détails d'une voiture et galerie |
| `/clients/...` | Connexion, inscription, vérification OTP, déconnexion |
| `/locations/...` | Louer une voiture et suivre ses locations |
| `/favori/...` | Gestion des voitures favorites |
| `/payments/...` | Paiement Stripe (succès / annulation) |
| `/admin/` | Interface d'administration Django |

## 📝 Licence

Projet académique — Atelier Django.
