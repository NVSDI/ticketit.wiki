To update current Ticketit version to the latest version released.

**Update needs to replace the config file and views so Make sure you have backup of config/ticketit.php and resources/views/vendor/kordy/ticketit**

1) Run this code via your terminal from the Laravel project root (where composer.json is located)
```shell
	composer update kordy/ticketit
```

2) Install new database tables by running the migrate artisan command 
```php
	php artisan migrate --path=vendor/kordy/ticketit/src/Migrations
```

3) Publish the config file (It will replace the current file at `config/ticketit.php`) and edit necessary lines
```shell
	php artisan vendor:publish --provider="Kordy\Ticketit\TicketitServiceProvider" --tag="config"
```

4) Publish the views (It will replace views files at `resources/views/vendor/kordy/ticketit/`)
```shell
	php artisan vendor:publish --provider="Kordy\Ticketit\TicketitServiceProvider" --tag="views"
```