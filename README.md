# Demo GNE

A Laravel-based company profile and product catalog website built for **PT Gerbang NTB Emas (GNE)**, a regional government-owned company (BUMD) in West Nusa Tenggara, Indonesia, engaged in precast concrete manufacturing and construction services. The site presents company information, news/publications, and a sector-based product catalog to public visitors, alongside an authenticated admin dashboard for managing that content.

## Features

**Public site**
- Home page with latest published news/information and a sector-and-product showcase (`Guest\HomeController`)
- About page ("Tentang Kami") describing the company profile
- Product catalog with per-sector listings and a detail view by slug (`Guest\ProductController`)
- News/information listing and detail pages (`Guest\InformationController`)
- Publications/reports listing (`Guest\ReportController`)
- Career listing and career detail pages
- Contact page
- A production monitoring demo page showing live-style stock levels for raw materials (cement, sand, gravel, etc.) with a "critical stock" indicator (`routes/web.php`)

**Admin dashboard** (behind Laravel authentication via Breeze)
- Dashboard overview
- Sector management (CRUD)
- Product management (CRUD), including per-product types, prices, and images
- Price standards management
- Company information/news management (CRUD)
- Publications/reports management (create, edit, delete)
- User profile management (via Laravel Breeze's profile screens)

## Tech Stack

- PHP 8.2+ / Laravel 12
- Laravel Breeze (authentication scaffolding)
- Blade templates
- Tailwind CSS 3, Alpine.js, Vite (asset bundling)
- SQLite as the default local database (`DB_CONNECTION=sqlite` in `.env.example`); Eloquent ORM with database migrations
- Configured for deployment on Vercel via `vercel.json` and `api/lambda.php` (the `vercel-php` runtime)

## Getting Started

### Prerequisites

- PHP 8.2 or later with Composer
- Node.js and npm (for building front-end assets with Vite)

### Installation

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/unproduktif/demo-gne.git
   cd demo-gne
   composer install
   npm install
   ```
2. Copy the environment file and generate an application key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
3. The default configuration uses SQLite. Create the database file (if it doesn't already exist):
   ```bash
   touch database/database.sqlite
   ```
   (To use MySQL/another database instead, update the `DB_*` variables in `.env`.)
4. Run the database migrations:
   ```bash
   php artisan migrate
   ```
5. Build front-end assets:
   ```bash
   npm run build
   ```

## Usage

Start the local development server:

```bash
php artisan serve
```

For active front-end development, you can instead run the combined dev script (serves PHP, queue listener, log tailer, and Vite together):

```bash
composer run dev
```

Then visit `http://localhost:8000` to browse the public site, or register/log in and go to `/dashboard` to access the admin area.

## Project Structure

```
app/Http/Controllers/
├── Guest/                # Public-facing controllers (home, products, info, reports)
├── ProductController.php, SectorController.php, ...   # Admin CRUD controllers
resources/views/
├── user/                 # Public-facing pages and layout
├── admin/                # Admin dashboard views
├── auth/                 # Breeze authentication views
database/migrations/      # Schema for sectors, products, prices, images, reports, etc.
routes/web.php            # All public and admin routes
```
