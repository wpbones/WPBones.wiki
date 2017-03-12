In the `config/plugin.php` file, you might have noticed the `providers` key. It is used to load your custom providers on Load of a plugin.

```php
...
  /*
  |--------------------------------------------------------------------------
  | Autoloaded Service Providers
  |--------------------------------------------------------------------------
  |
  | The service providers listed here will be automatically loaded on the
  | init of your plugin. Feel free to add your own services to
  | this array to grant expanded functionality to your applications.
  |
  */

  'providers' => [ ],
... 
```

Using the php bones `make:provider` Bones command, we can quickly create a Service Provider.

Let me show you a common service provider.

```php
<?php

namespace YourNmaespace\Providers;

use YourNamespace\WPBones\Support\ServiceProvider;

class YourNamespace extends ServiceProvider
{

  public function register()
  {
    // TODO
  }
}

``` 

The Service Provider are useful because they are loaded at the start (init) of the plugin. For example, you may use them to add the plugin row data in the plugin list view:

```php
public function register()
{
  // plugin list
  add_action( 'plugin_action_links_' . WPKirk()->pluginBasename, [ $this, 'plugin_action_links' ], 10, 4 );
}

public function plugin_action_links( $links )
{
  $main     = '<a href="' . menu_page_url( 'wp_kirk_slug_menu', false ) . '">' . __( 'Main' ) . '</a>';
  $settings = '<a href="' . menu_page_url( 'wp_kirk_slug_menu-settings', false ) . '">' . __( 'Settings' ) . '</a>';

  array_unshift( $links, $main, $settings );

  return $links;
}
```