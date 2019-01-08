# Dependencies

## Development environment

- PHP 7.1+ with gd2, path_info, mbstring, exif, zip modules installed.
- SQL 5.6+ or MariaDB 10.1+ (recommended).

## Production/Staging environment

- All dependencies above,
- Apache2 (recommended) / Nginx, etc. Apache2 requires mod_rewrite and mod_ssl. An example of configuration file is show below. Note that you must enable ``.htaccess`` overridding by setting ``AllowOverride all``.
```Apache
DocumentRoot "/path_to_repo/public"
ServerName your_site.com

<Directory /path_to_repo/public>
  Options Indexes FollowSymLinks
  AllowOverride all
</Directory>
```

# Installation

> You can use Laravel's 'homestead' environment to skip PHP and SQL setup. Read Laravel's documentation for detailed information.

The following steps shows how to set up a server for JB Online.

1. Clone this repo and run ``cp .env.example .env``, then edit the constants in ``.env``.
2. Run the following instructions to install packages.
```
composer install
npm install
```
3. Run the following instructions to install Laravel.
```
php artisan key:generate               // generate site encryption key
php artisan migrate                    // migrate database tables
php artisan db:seed                    // create default table entries
php artisan passport:install --force   // create OAuth2 clients
php artisan storage:link               // create symlink for public folder
```
4. **[dev]** Run ``php artisan serve`` to start up a PHP local server. To make server accessible in the local network, you may run ``php artisan serve --host=0.0.0.0`` instead. Then Visit ``http://localhost:8000/``.
5. **[prod]** Add an cron job as follows. Then you can set up Apache and visit your site.
```cron
* * * * * php /path_to_repo/artisan schedule:run > /path/to/log_file
```

# Optimization

- Generate stylesheets and scripts using Laravel-Mix.
```
npm run dev
npm run prod      // minify the files
```

- Cache files using the following command. Note that cached files will not be updated automatically.
```
php artisan config:cache
php artisan route:cache
php artisan view:cache
```