# 7agty

A full-stack classifieds and marketplace platform with a React web app and a Laravel API. The interface supports English and Arabic.

## Features

- Browse and post ads, with a page for users to manage their own ads
- Location data: countries, governorates and cities
- English and Arabic UI (i18n) with right-to-left support
- Laravel API with token-based auth (Sanctum)
- Docker setup and deployment templates for Vercel (frontend), Render (backend) and Neon (PostgreSQL)

## Stack

- Frontend: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Query, react-i18next
- Backend: Laravel (PHP), PostgreSQL
- Deploy: Docker, Vercel, Render, Neon

## Setup

1. Clone the repo and install dependencies:
   ```
   composer install
   npm install
   ```
2. Copy `.env.example` to `.env` and fill in your own values. Generate an app key with `php artisan key:generate`.
3. Run migrations and seeders: `php artisan migrate --seed`
4. Start the API: `php artisan serve`
5. Start the frontend: `npm run dev`

Deployment steps are in [DEPLOY_VERCEL_RENDER_NEON.md](DEPLOY_VERCEL_RENDER_NEON.md). The `.env.*.example` files only contain placeholders. Never commit real keys or passwords.

## Notes

This repository contains no admin accounts, user data or credentials.

Built by [Salaheldin](https://github.com/salaheldin7).
