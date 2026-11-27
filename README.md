# IT0049 TFA5 Cayabyab

Laravel 12 four-page Point-of-Sale foundation application for IT0049 Technical Formative Assessment 5.

## Features

- Landing page: `/`
- About page: `/about`
- Customer Accounts page: `/customers`
- User Accounts page: `/users`
- Named routes in `routes/web.php`
- `PageController`, `CustomerController`, and `UserController`
- Blade layout and page templates
- Static PHP arrays with five customer records and five user records
- Blade `@foreach` loops for both listing pages

## Requirements

- PHP 8.2 or newer
- Composer

## Setup

1. Clone or download this repository.
2. Run `composer install`.
3. Copy `.env.example` to `.env` if needed.
4. Start the application with `php artisan serve`.
5. Open `http://127.0.0.1:8000/`.

This assessment intentionally uses static arrays and does not require a database.
