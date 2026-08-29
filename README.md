<div align="center">

# LUP4LDN — Backend API

**Land Use Planning for Land Degradation Neutrality**

Winner · GEO-LDN International Technology Innovation Competition (2021)

[![License: GPL v3](https://img.shields.io/github/license/SCiO-systems/landusetool-backend)](./LICENSE)
[![PHP](https://img.shields.io/badge/php-7.4%20%7C%208.0-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-Sail-FF2D20?logo=laravel&logoColor=white)](https://laravel.com/docs/sail)

[Live app](https://app.landusetool.org) · [Project site](https://www.landusetool.org)

</div>

---

## About

This repository contains the **backend API** of LUP4LDN — the service layer that
powers the dashboard. It handles the projects, data, computations and file storage
behind the participatory land use planning workflow for Land Degradation Neutrality
(LDN).

It is a **Laravel** application, run in development through
[Laravel Sail](https://laravel.com/docs/sail), and is consumed by the
[LUP4LDN frontend dashboard](https://app.landusetool.org).

> **Looking for the user-facing guide?** End users should start with the LUP4LDN
> User Guide rather than this repository, which is aimed at developers.

## Tech stack

- **PHP** 7.4 / 8.0
- **Laravel** (via Laravel Sail)
- **Composer** for dependency management
- **Docker** for the development environment
- **Redis** (optional) for queues and caching

---

## Requirements

The project requires:

- **[PHP 7.4 / 8.0](https://www.php.net/manual/en/install.php)**
- **[Composer](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos)**

## Getting started

### 1. Install the dependencies

```bash
cd scio-lup4ldn-backend && composer install
```

### 2. Build the custom Docker image

```bash
export WWWUSER=${WWWUSER:-$UID}
export WWWGROUP=${WWWGROUP:-$(id -g)}
cd docker
docker build -t sail-8.0/app . --build-arg WWWGROUP=$WWWGROUP --platform linux/amd64
```

> **Notes on the custom image**
> - It includes the **scheduler** for running Laravel scheduled tasks.
> - It includes the **workers** for running Laravel jobs using the `listen`
>   command, so they always pick up the latest code changes.
> - It is intended for **development environments only**.

### 3. Configure

```bash
cp .env.example .env
```

### 4. Run the backend

```bash
./vendor/bin/sail up -d
```

To stop it:

```bash
./vendor/bin/sail down
```

### 5. Generate a key and a JWT secret

```bash
./vendor/bin/sail artisan key:generate
./vendor/bin/sail jwt:secret
```

### 6. Run the migrations

To destroy the existing database and start fresh:

```bash
./vendor/bin/sail artisan migrate:fresh
```

### 7. Seed the database

To seed the database with test data:

```bash
./vendor/bin/sail artisan db:seed
```

> **Note.** To seed the data, set your application environment in `.env` to
> `APP_ENV=local` or `APP_ENV=development`.

---

## Configuration reference

### Link the storage for files

```bash
./vendor/bin/sail artisan storage:link
```

> **Note.** The file storage must be linked for the backend to serve files
> publicly.

### Change the queue driver to Redis

Add the following settings:

```dotenv
QUEUE_CONNECTION=redis
REDIS_HOST=redis
```

### Set the cache configuration

```dotenv
CACHE_TTL_SECONDS=3600
```

The default cache TTL for all values is **1 hour**. The maximum recommended TTL is
**12 hours**.

### External service configuration

To configure third-party services (such as SCiO or others):

```dotenv
SCIO_SERVICES_BASE_API_URL=
SCIO_SERVICES_CLIENT_ID=
SCIO_SERVICES_SECRET=
SCIO_CACHE_TOKEN_KEY=scio_token
```

---

## Testing

Run the test suites:

```bash
php artisan test
```

## Autocompletion

If you add a dependency, `_ide_helper.php` is regenerated automatically. If you
change a model definition, run:

```bash
php artisan ide-helper:models
```

and type `no` to update the model autocompletion file (`_ide_helper_models.php`).

---

## Contributing

Contributions are welcome. Please read [`CONTRIBUTING.md`](./CONTRIBUTING.md)
before opening an issue or a pull request.

## Security

To report a vulnerability, please follow the process in
[`SECURITY.md`](./SECURITY.md) rather than opening a public issue.

## Support

For help using the tool, contact SCiO at **lup4ldn@scio.systems**.

---

## License

The source code in this repository is licensed under the **GNU General Public
License v3.0 (GPL-3.0)** — see [`LICENSE`](./LICENSE) for the full text.

This licence covers the **software code only**.

## Name and logo

**"LUP4LDN"™ and the LUP4LDN logo are trademarks of SCiO P.C.** and are **not**
licensed under the GPL. If you fork or redistribute a modified version, you must
give it a **different name** and must **not** use the LUP4LDN name or logo, so that
users can always tell the original, SCiO-maintained LUP4LDN apart from independent
derivatives.

See [`TRADEMARK.md`](./TRADEMARK.md) for the full name and logo policy.

---

<div align="center">

Developed and maintained by **[SCiO P.C.](https://scio.systems)**, Athens, Greece

</div>
