![php](https://img.shields.io/badge/php-8.2_apache-blue) ![mysql](https://img.shields.io/badge/mysql-8.0-orange)

# Running Laravel & CodeIgniter with Podman

This setup is used to run Laravel and CodeIgniter projects locally using Podman.

```sh
podman-compose up
```

- [Running Laravel \& CodeIgniter with Podman](#running-laravel--codeigniter-with-podman)
  - [Init Machine](#init-machine)
  - [Codeigniter Setup to Get ENV](#codeigniter-setup-to-get-env)
  - [Session Configuration](#session-configuration)
  - [cURL](#curl)
  - [Permissions](#permissions)
    - [Laravel](#laravel)
    - [Codeigniter](#codeigniter)
  - [Access Container (Bash)](#access-container-bash)
  - [Import Database](#import-database)
  - [Restart Services](#restart-services)

## Init Machine

If you don’t have a Podman machine yet, initialize and start it:

```sh
podman machine init
podman machine start
podman-compose up -d --build
```

## Codeigniter Setup to Get ENV

1. Place your `.env` file inside the CodeIgniter project directory
2. Update your `hooks.php` to correctly load .env

```php
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/../..');
```

## Session Configuration

Update `config.php` in CodeIgniter:

```php
$config['sess_save_path'] = '/tmp';
```

## cURL

```php
# don't use http://localhost:8000

$request = curl_init('http://laravel:80' . '/api/login');
```

## Permissions

### Laravel

```sh
chmod -R 777 storage bootstrap/cache
```

### Codeigniter

```sh
chmod -R 777 /tmp
chmod -R 777 application/logs
chmod -R 777 application/cache
```

## Access Container (Bash)

```sh
podman exec -it {CONTAINER_NAME} bash
```

## Import Database

```
podman exec -i {DB_CONTAINER_NAME} \
mysql -u {DB_USER} -proot --force {DB_NAME} \
< app/{PROJECT_FOLDER}/{SQL_FILE}.sql
```

## Restart Services

``` sh
podman-compose down && \
podman-compose up --build
```