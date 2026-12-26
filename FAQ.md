# FAQ

### Which Laravel version is it?

`composer.json` requires `laravel/framework ^12.0` and the lockfile resolves to 12.x. The project was started on Laravel 11.

### Is there a real payment step?

No. `stripe/stripe-php` is listed in `composer.json`, but no code in `app/` calls Stripe. Checkout turns the session basket into a loan and awards loyalty points without charging anything.

### Why did my recommendation rule reset?

The rule is stored in the Laravel cache under `recommendation_rule` (and the promotions switch under `promotions_enabled`). With `CACHE_STORE=database` it lives in the `cache` table. `php artisan cache:clear` or `migrate:fresh` removes it, and the app falls back to the default rule `movie["rate"] > 4 and movie["recommendations_count"] > 0`.

### Why can't the admin add films to the basket?

Basket and checkout routes sit behind the `CheckNotAdmin` middleware, so they are for regular users only. Use a non-admin seeded account to test renting.

### The start script changed my composer.json. Is that expected?

Yes. `start.sh` and `start.bat` run `composer require` for stripe/stripe-php, bensampo/laravel-enum, hoa/ruler and barryvdh/laravel-ide-helper after `composer install`, which can rewrite `composer.json` and `composer.lock`. They also run `migrate:fresh --seed`, which drops all tables. Use the manual steps in [[Getting Started|Getting-Started]] if you want neither.

### The start script cannot find mysql.

The scripts call the XAMPP MySQL client by absolute path (`/Applications/xampp/xamppfiles/bin/mysql`, `/opt/lampp/bin/mysql` or `%systemDrive%\xampp\mysql\bin\mysql`) as `root` without a password. Without XAMPP, create the `rentalVOD` database yourself and follow the manual steps.

### Which films are in the sample catalogue?

Forty films that may be shown: 34 classics out of copyright in the United States and six open movies made with Blender. Their pictures and recordings are listed in [CREDITS.md](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/CREDITS.md) and on the page [Sources](https://rentalvod.dawidolko.pl/zrodla). In other countries the terms can differ.

### Why can some films not be rented?

Seven films have pictures only, because the rights of their European authors may still run in the European Union. They stay in the catalogue and say so.

### A film I added has no picture.

It gets a cover drawn in code, with colours and a figure of its genre. An uploaded picture (JPG, PNG or WEBP, 2 MB) replaces it; `php artisan storage:link` must have been run.

### Which ports does the Docker stack use?

App on 8000, phpMyAdmin on 8080, MySQL on 3307 (mapped from 3306) and Redis on 6379. Change them in `.tools/docker/docker-compose.yml` if they clash.

### Do the tests need MySQL?

No. `phpunit.xml` sets `DB_CONNECTION=sqlite` with `DB_DATABASE=:memory:`, array cache and array sessions.
