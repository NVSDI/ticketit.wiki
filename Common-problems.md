# Common problems

##1. Can't create tickets or update tickets?
Example Error: 
```php
ErrorException in 52418f3aa5e34f54df0cd1049af96859 line 7:
Trying to get property of non-object (View: C:\file\vendor\kordy\ticketit\src\Views\emails\assigned_notification.blade.php
```
**Reasons :**

1. Wrong **default_status_id** : Please make sure you have the latest configuration file merge into 'config/ticketit.php' .. This line references the database record ID to your "Default" status. If this is wrong, you will have problems modifying a ticket.
```php
	'default_status_id' => 1,
```

***
