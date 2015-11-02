##Settings available at Ticketit admin panel

After install, you can alter Ticketit settings by visiting the main_admin url (default http://url/tickets-admin) and to open the configurations admin page.

* **main_route** : Where to load the ticket system (ex. if main_route is 'tickets' then the Ticketit will be loaded at http://url/tickets)
* **admin_route** : Where to load the ticket administration dashboard (ex. if admin_route is 'tickets-admin' then the administration dashboard will be loaded at http://url/tickets-admin)
* **master_template** : The master blade template to be extended (ex. master_template is 'master' if the master template file is resources/views/master.blade.php)
* **default_status_id** : The default status for new created tickets, so let's say you created status 'Pending' and you want it to be the default status for any new ticket, then add its record id here
* **admin_ids** : Array of users ids who you want to grant access to admin dashboard
* **paginate_items** : How many items listed per page
* **status_notification** : send email notification to ticket owner/Agent when ticket status is changed
* **comment_notification** : Send notification when new comment is posted
* **queue_emails** : Use Queue method when sending emails (Mail::queue instead of Mail::send). Note that Mail::queue needs to be configured first http://laravel.com/docs/5.1/queues
* **agent_notify** : To notify assigned agent (either auto or manual assignment) of new assigned or transferred tickets
* **agent_restrict** : Restrict agents access to only their assigned tickets
* **close_ticket_perm** : Whose has a permission to close tickets
* **reopen_ticket_perm** : Whose has a permission to reopen tickets
* **delete_confirmation** : Choose which confirmation message type to use when confirming a deleting