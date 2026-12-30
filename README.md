# Car Rental Web App 

A responsive full-stack car rental web application built with **Django**, **Tailwind CSS v4**, **DaisyUI v5**, **PostgreSQL**, **Stripe**, **Cloudinary**, and **Docker**.

🌐 **Live Demo (deployed on Render):** [Home - Car Rental](https://location-voitures-kebs.onrender.com/)

## Features

- **Vehicle Catalog**: Browse available cars with pagination, search, and filtering by brand and model.
- **Details & Image Gallery**: Interactive image carousel, vehicle specs, daily pricing (TND/day), and unavailable date ranges.
- **Secure Authentication**: Customer registration (CIN, phone, email, password), email **OTP verification**, and login/logout.
- **Favorites**: Add or remove favorite cars with a live counter in the navigation bar.
- **Bookings & Rental Tracking**: Date selection with *Flatpickr* (automatically disabling already booked dates), request status tracking (*Pending*, *Accepted*, *Rejected*), active and completed rentals.
- **Notifications**: Notification dropdown in the navbar for authenticated users.
- **Online Payments**: **Stripe Checkout** integration supporting partial and full payments.
- **Responsive UI**: Mobile, tablet, and desktop navigation with right-aligned avatar/hamburger menu and Lucide icons.
- **Deployment Ready**: Configured for **Docker / Docker Compose**, **Gunicorn**, **WhiteNoise**, **Cloudinary**, and **Render**.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.12, Django |
| Database | PostgreSQL 16 |
| Frontend | Tailwind CSS v4, DaisyUI v5, django-lucide, Flatpickr |
| Payments | Stripe Checkout |
| Media & Static Files | Pillow, Cloudinary, WhiteNoise |
| Server & Deployment | Gunicorn, Nginx, Docker, Docker Compose, Render |

## Project Structure

```text
Location_voiture_Deploy/
├── Client/            # Customer accounts, authentication, OTP verification
├── Favori/            # Favorite cars management + context processor
├── Location/          # Bookings, tracking, and confirmation emails
├── Location_Voiture/  # Main Django configuration (settings, urls, wsgi)
├── Notification/      # User notifications + context processor
├── payments/          # Stripe Checkout integration
├── SecureToken/       # Secure tokens for OTP verification
├── Voiture/           # Brands, models, cars, gallery, and public views
├── nginx/             # Nginx config for production
├── static/            # Static assets (CSS, images, header video)
├── docker-compose.yml
├── docker-compose.prod.yml
├── Dockerfile
├── manage.py
└── requirements.txt
```

## Environment Variables (`.env`)

Create a `.env` file in the root directory:

```env
SECRET_KEY=your_django_secret_key
CSRF_TRUSTED_ORIGINS=http://localhost:8000,http://127.0.0.1:8000

# PostgreSQL Database
POSTGRES_DB=mydb
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
POSTGRES_HOST=db

# Email (Gmail SMTP)
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_google_app_password
DEFAULT_FROM_EMAIL=your_email@gmail.com

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...

# Cloudinary (media storage)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

## Installation & Running Locally (Docker)

Make sure **Docker Desktop** is running, then execute:

```bash
# Build and start containers (web + PostgreSQL)
docker compose up --build
```

In a separate terminal, apply migrations and create a superuser:

```bash
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

The application will be available at: `http://localhost:8000`

## Main Routes

| Route | Description |
| --- | --- |
| `/` | Landing page and quick search |
| `/voitures/` | Full catalog with brand/model filters |
| `/<id>/` | Car details and image gallery |
| `/clients/...` | Login, signup, OTP verification, logout |
| `/locations/...` | Book a car and manage rentals |
| `/favori/...` | Favorite cars management |
| `/payments/...` | Stripe Checkout (success / cancel) |
| `/admin/` | Django administration panel |

## License

Academic project — Django Workshop.

## Author

**Mohamed Frikha**  
GitHub: [@Mohamadfrikha](https://github.com/Mohamadfrikha)
