You can also add your *Custom Taxonomy Types* by editing the `/config/plugin.php` file:

```php
 ...
  /*
  |--------------------------------------------------------------------------
  | Custom Taxonomy Types
  |--------------------------------------------------------------------------
  |
  | Here is where you can register the Custom Taxonomy Types.
  |
  */

  'custom_taxonomies' => [ '\WPKirk\plugin\CustomTaxonomyTypes\MyCustomTaxonomy' ],
...
```

The related class will be:

```php
<?php

namespace WPKirk\plugin\CustomTaxonomyTypes;

use WPKirk\WPBones\Foundation\WordPressCustomTaxonomyTypeServiceProvider;

class MyCustomTaxonomy extends WordPressCustomTaxonomyTypeServiceProvider {

  protected $id     = 'wp_kirk_tax';
  protected $name   = 'Ship';
  protected $plural = 'Ships';

  protected $objectType = 'wp_kirk_cpt';

}
```

Using the `php bones make:ctt` Bones command, we can quickly create a Custom Taxonomy Type Service Provider.