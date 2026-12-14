# TasSystem

A **Laravel 10** management system for booking and paying for teacher time **slots** across branches and countries. Admins manage teachers, subjects, teaching systems, workdays, and slots; orders are placed through an API and paid via PayTabs, with fines and slot-edit payments tracked in the system.

## Features

- **Localized admin panel** — locale-prefixed `/admin` area protected by authentication and permission checks (`spatie/laravel-permission`).
- **Catalog management** — CRUD for countries, branches, subjects, systems, teachers, workdays, and slots, including soft-delete restore (single and bulk) for countries, branches, and slots.
- **Teacher assignments** — teachers are linked to branches, subjects, systems, and slots through pivot tables.
- **Slot validation & edits** — slot validation rules and paid slot edits (`SlotValidation`, `EditSlotsPay`).
- **Orders & payments** — API endpoint to create orders (`POST /api/v1/new-order`) with PayTabs success callbacks for orders and slot payments; Stripe integration is also included.
- **Fines** — fine types and fines recorded against teachers.
- **Settings & payment methods** — configurable system settings and payment methods.
- **Dashboard charts** — Chart.js integration for admin reporting.

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/new-order` | Create a new order |
| POST | `/api/v1/paytabs/pay-success` | PayTabs callback for order payment |
| POST | `/api/v1/paytabs/slot-pay-success` | PayTabs callback for slot payment |
| GET | `/api/user` | Authenticated user (Sanctum) |

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.1+, Laravel 10 |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| Auth & permissions | Laravel Sanctum, Spatie Permission |
| Localization | `mcamara/laravel-localization`, Spatie Translatable |
| Payments | PayTabs, Stripe |
| Extras | Intervention Image, SweetAlert, JS validation, Telescope |
| Database | MySQL (via Eloquent migrations) |

## Getting started

### Requirements

- PHP 8.1 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/TasSystem.git
cd TasSystem

composer install
cp .env.example .env
php artisan key:generate
```

Set your database and payment gateway credentials in `.env`, then run:

```bash
php artisan migrate --seed
php artisan storage:link
npm install
npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000` for the selection page, and log in to reach the admin panel.

## Testing

```bash
php artisan test
```
