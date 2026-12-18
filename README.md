# Smart Parking

A Django web application for booking and managing parking slots.

## Features

- Parking slot listing and booking
- Booking receipts and confirmation emails
- User dashboard with booking history
- Admin dashboard and analytics
- Management commands to seed slots and update booking statuses

## Project structure

- `smart_parking/` - Django project settings and URLs
- `parking/` - main app: models, views, forms, templates, management commands
- `static/` - CSS and JavaScript
- `build_files.sh`, `vercel.json` - Vercel deployment configuration

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env        # then fill in the values
python manage.py migrate
python manage.py seed_slots
python manage.py runserver
```
