In your Plugin you may use the Database Model class instead of the [Query Builder](query-builder).

To use the Model convenction you need to extend the `WPKirk\WPBones\Database\Model` class:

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

> NOTE: we don't support the automatic plurar naming of the table at the moment. Anyway, the default table name will be the "snake case" of the class name. For example, the class `Users` will be associated with the table `users`. The class `UsersLogged` will be associated with the table `users_logged`.

If your model's corresponding database table does not fit this convention, you may manually specify the model's table name by defining a `table` property on the model:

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
    protected $table = 'logged_users';
}
```

## Primary Keys

Model will also assume that each model's corresponding database table has a primary key column named `id`. If necessary, you may define a protected `$primaryKey` property on your model to specify a different column that serves as your model's primary key:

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

    /**
     * The primary key associated with the table.
     *
     * @var string
     */
    protected $primaryKey = 'user_id';
}
```
