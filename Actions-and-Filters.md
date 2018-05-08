It is very important to note that WP Bones uses actions and filters on several points.



## Actions

#### `<plugin-slug>_loaded` 

Fired when the plugin is loaded

#### `wpbones_console_deployed`

```php
/**
 * Fires when the console deploy is completed.
 *
 * @param mixed  $bones This bones command instance.
 * @param string $path  The deployed path.
 */
do_action('wpbones_console_deployed', $this, $path);
```