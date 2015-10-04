To update current Ticketit version to the latest version released.

**Update may need to replace some views so Make sure you have backup of resources/views/vendor/kordy/ticketit**

1) Run this code via your terminal from the Laravel project root (where composer.json is located)
```shell
	composer update kordy/ticketit
```

2) Install new database tables by running the migrate artisan command 
```php
	php artisan migrate --path=vendor/kordy/ticketit/src/Migrations
```

3) If needed, add the settings you want to customize from 'vendor/kordy/ticketit/src/Config/ticketit.php' to your application config at 'config/ticketit.php' .. [current available settings](https://github.com/thekordy/ticketit/wiki/Ticketit-initial-configuration#2-configuring-the-ticketit-config-file-located-at-configticketitphp)

4) Publish the views (**It won't replace matched views files at `resources/views/vendor/kordy/ticketit/`** so in order to publish updated views, move away current views directory at `resources/views/vendor/kordy/ticketit/` after backing it up)
```shell
	php artisan vendor:publish --provider="Kordy\Ticketit\TicketitServiceProvider" --tag="views"
```