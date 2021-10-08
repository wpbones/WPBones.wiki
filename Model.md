In your Plugin you may use the Database Model class instead of the [Query Builder](query-builder).

To use the Model convenction you need to extend the Model class:

```php
<?php

namespace WPKirk\Http\Controllers;

use WPKirk\WPBones\Database\Model;

class Users extends Model
{
    /**
     * The table associated with the model.
     *
     * @var string
     */
    protected $table = 'users';
}
```
