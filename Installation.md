Aside from getting all the dependencies(Laravel 5+, Composer, etc) ready. 

All we need is really just to run the following at the root of your application from a command console. 
```
composer require feiron/felaraframe
```
If migration didn't fire for some reason, simple just run the Laravel artisan command:
```
php artisan migrate
```
A total of 4 tables will be created:
- lf_notes: To store contents for the notes widget interface provided by the front-end.
- user_widget_layout: To store user widget layouts when they re-arranged the widgets. 
- lf_mail: To store site notifications.
- lf_site_metainfo: To store some site settings. 

After migration, You can head over to your site's URL and the home page should be loaded with default theme selected. 

**If login package is used, you will be redirected to a login screen**