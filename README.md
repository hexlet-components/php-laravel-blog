<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-laravel-blog">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# php-laravel-blog

[![CI](https://github.com/hexlet-components/php-laravel-blog/actions/workflows/phpci.yaml/badge.svg)](https://github.com/hexlet-components/php-laravel-blog/actions/workflows/phpci.yaml)
[![Check](https://github.com/hexlet-components/php-laravel-blog/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/php-laravel-blog/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-laravel-blog), образовательного проекта.

[![codecov](https://codecov.io/gh/hexlet-components/php-laravel-blog/branch/main/graph/badge.svg?token=F9TUPCSZVM)](https://codecov.io/gh/hexlet-components/php-laravel-blog)

## Requirements

- PHP ^8.4, Composer
- Node.js 24+ & npm
- Extensions: mbstring, curl, dom, xml,zip, sqlite3
- SQLite for local
- [heroku cli](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

## Setup

For Docker setup update `.env.example`

```txt
DB_CONNECTION=pgsql
DB_HOST=db
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=password
```

```bash
make setup
```

## Run

```bash
make start
```

## From Scratch

```bash
composer create-project --prefer-dist laravel/laravel hexlet-laravel-blog
cd hexlet-laravel-blog
make start # Open http://localhost:8000

touch database/database.sqlite
# update .env.example (DB_CONNECTION DB_DATABASE)

php artisan make:model Article --migration
# update migration (add name and body)
php artisan migrate
add .psysh # https://stackoverflow.com/questions/53773098/php-artisan-tinker-crashing-from-any-command
# for reloading https://github.com/furey/tinx
php artisan tinker

php artisan make:controller ArticleController --resource
# add Route::resource('articles', 'ArticleController');
php artisan route:list
```
