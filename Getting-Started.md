# Getting Started

## Prerequisites

- PHP 8.2 or newer (`"php": "^8.2"` in `composer.json`) and Composer
- Node.js 18 or newer with npm (from the README)
- MySQL 8 or MariaDB

## Manual setup

```bash
git clone https://github.com/dawidolko/RentalVOD-Project-Laravel.git
cd RentalVOD-Project-Laravel

composer install
npm install
npm run build

cp .env.example .env
php artisan key:generate
```

Create the database (`.env.example` expects a MySQL database named `rentalVOD` on `127.0.0.1:3306`), adjust the `DB_*` values in `.env`, then:

```bash
php artisan storage:link
php artisan migrate --seed
php artisan serve        # http://127.0.0.1:8000
```

`php artisan storage:link` is run by the start scripts and the Docker entrypoint; film covers are served from `public/storage/img`.

## Start scripts (XAMPP)

[`start.sh`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/start.sh) (macOS/Linux) and [`start.bat`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/start.bat) (Windows) do the whole setup in one go. They:

1. create the `rentalVOD` database with the XAMPP MySQL client (`/Applications/xampp` on macOS, `/opt/lampp` on Linux, `%systemDrive%\xampp` on Windows)
2. copy `.env.example` to `.env`
3. run `composer install` and several `composer require` calls
4. run `php artisan key:generate`, `storage:link`, `migrate:fresh --seed` and `ide-helper:generate`
5. start `php artisan serve` and open VS Code (`code .`)

## Docker

A Docker setup lives in [`.tools/docker`](https://github.com/dawidolko/RentalVOD-Project-Laravel/tree/main/.tools/docker):

```bash
cd .tools/docker
docker compose up -d --build
```

See [[Deployment]] for what it starts.

## Frontend

| Command | Script |
| --- | --- |
| `npm run dev` | `vite` (dev server with hot reload) |
| `npm run build` | `vite build` |

## Tests

```bash
php artisan test
```

`phpunit.xml` runs the tests against an in-memory SQLite database. Feature tests cover admin pages, film prices and SEO output (`tests/Feature`).

## Seeded data

`php artisan migrate --seed` fills roles, categories, films, users, loans and opinions. The first user in [`database/seeders/UsersSeeder.php`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/database/seeders/UsersSeeder.php) has the admin role; the demo logins are in that file.
