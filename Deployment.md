# Deployment

There is no CI workflow or hosting config in the repository. The project runs locally; it is shown in a [video demo on YouTube](https://www.youtube.com/watch?v=uPIp8MLDDec).

## Local Docker stack

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/.tools/docker/docker-compose.yml) builds the app image from [`.tools/docker/Dockerfile`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/.tools/docker/Dockerfile) (PHP 8.2 FPM, Nginx, Supervisor, Node.js 20) and starts:

| Service | Image | Host port |
| --- | --- | --- |
| `app` | built locally (Laravel + Nginx) | 8000 |
| `db` | mysql:8.0 | 3307 |
| `redis` | redis:7-alpine | 6379 |
| `phpmyadmin` | phpmyadmin/phpmyadmin | 8080 |

On start, [`entrypoint.sh`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/.tools/docker/entrypoint.sh) copies `.tools/docker/.env.docker` to `.env` if there is none, runs `composer install`, `npm install` and `npm run build` when needed, generates the app key, waits for MySQL, runs migrations and `storage:link`, seeds the database when there are no users, then starts Supervisor.

[`manage.sh`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/.tools/docker/manage.sh) wraps common commands: `start`, `stop`, `restart`, `build`, `logs`, `shell`, `db`, `seed`, `fresh`, `reset`, `status`. Database credentials for the stack are in `docker-compose.yml` and the [Docker README](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/.tools/docker/README.md).

## Environment variables

From [`.env.example`](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/.env.example) (standard Laravel set):

| Name | Purpose |
| --- | --- |
| `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_TIMEZONE` | Application basics; `APP_KEY` is set by `php artisan key:generate` |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE` | Language (default `pl`) and Faker locale |
| `APP_MAINTENANCE_DRIVER`, `APP_MAINTENANCE_STORE` | Maintenance mode storage |
| `BCRYPT_ROUNDS` | Password hashing cost |
| `LOG_CHANNEL`, `LOG_STACK`, `LOG_DEPRECATIONS_CHANNEL`, `LOG_LEVEL` | Logging |
| `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection |
| `SESSION_DRIVER`, `SESSION_LIFETIME`, `SESSION_ENCRYPT`, `SESSION_PATH`, `SESSION_DOMAIN` | Sessions (default driver: `database`) |
| `CACHE_STORE`, `CACHE_PREFIX` | Cache (default `database`); also holds the recommendation rule and the promotions flag |
| `BROADCAST_CONNECTION`, `FILESYSTEM_DISK`, `QUEUE_CONNECTION` | Laravel drivers |
| `MEMCACHED_HOST`, `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PASSWORD`, `REDIS_PORT` | Optional cache backends |
| `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Mail |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_USE_PATH_STYLE_ENDPOINT` | Optional S3 storage |
| `VITE_APP_NAME` | App name exposed to Vite |
