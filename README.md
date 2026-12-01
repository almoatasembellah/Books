English | [العربية](README.ar.md)

# Books

A REST API (backend only) for an educational books library. Admins manage book headers (sections), categories and books with images, PDFs and videos, and generate serial codes; readers browse the library and download a book's PDF.

## Features

- Public endpoints: list headers, categories and books, books by header or category, a single book (`/api/get-book-for-id/{id}`), and download a book's PDF (`POST /api/books/download/{id}`).
- Admin login (`POST /api/admin/login`) with Laravel Sanctum tokens and an `admin` role (spatie/laravel-permission).
- Admin only: CRUD for book headers, categories and books (title, description, level, cover image, extra images, PDFs, videos), and list users.
- Serial codes: generate a batch of unique codes for a book (`POST /api/generate-serial`) and list the generated codes.

## Tech stack

- **Stack:** Laravel 10 · PHP 8.1 · Laravel Sanctum · spatie/laravel-permission · MySQL
- **Pattern:** MVC, API only (controllers return JSON)
- **Main tables:** `users`, `book_headers`, `categories`, `books`, `book_categories`, `book_images`, `book_pdfs`, `book_videos`, `serials`, permission tables

## Run locally

Requirements: PHP, Composer, MySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and put its name and login in the `DB_*` keys of `.env`, then:

```bash
php artisan migrate
php artisan serve
```

Then open http://127.0.0.1:8000.
