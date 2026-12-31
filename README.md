# E-learning

A Laravel-based e-learning web application project.

## Stack

- PHP (Composer requires PHP ^8.0.2) and Laravel 9
- Blade and Vite
- Laravel Sanctum and Socialite
- DOMPDF integration

## Run locally

Install PHP, Composer, Node.js, npm and a database supported by Laravel. Then run from the project root:

```bash
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed. Configure your database and any external service settings in `.env`, then run:

```bash
php artisan migrate
npm run dev
```

In a separate terminal, run `php artisan serve`. For a production front-end build, use `npm run build`.

## Repository hygiene

The generated `vendor` and `node_modules` directories are excluded from Git. Reinstall them from the committed lockfiles. Do not commit `.env` or real credentials. Rotate credentials previously committed to Git.

## Status

Development project. Installation and tests have not yet been verified after dependency cleanup.
