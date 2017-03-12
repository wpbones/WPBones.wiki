In addition to Menus Routing, you may add a page routing without creating a menu. In the `config/routes.php` you'll find an array with the page routing settings:

```php
<?php

/*
|--------------------------------------------------------------------------
| Custom page routes
|--------------------------------------------------------------------------
|
| Here is where you can register all page routes for your custom view.
| Then you will use $plugin->getPageUrl( 'custom_page' ) to get the URL.
|
*/

return [

  'custom_page' => [
    'title'      => 'Title of page',
    'capability' => 'read',
    'route'      => [
      'get' => 'Dashboard\DashboardController@customPage'
    ]
  ]

];
```

As you can see, a page route is very similar to a menu. Also, the `route` key works like the `route` menu. You can get the URL of a page by using `$plugin->getPageUrl` method. For example, to get the URL of the above custom page,  please use:

```php
$url = $plugin->getPageUrl( 'custom_page');
// you'll get something like
// http://domain.com/wp-admin/admin.php?page=custom_page
```