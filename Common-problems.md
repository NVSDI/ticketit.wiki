# Common problems

## Can't create tickets or update tickets?
Please make sure you have the latest configuration file merge into app/config/ticketit.php.

This line references the database record ID to your "Default" status. If this is wrong, you will have problems modifying a ticket.
```php
	'default_status_id' => 1,
```