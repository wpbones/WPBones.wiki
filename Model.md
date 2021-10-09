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
     * The primary key associated with the table.
     *
     * @var string
     */
    protected $primaryKey = 'user_id';
}
```

## Retrieving Models

Once you have created a model and its associated database table, you are ready to start retrieving data from your database. You can think of each Model as a powerful [query builder](https://github.com/wpbones/WPBones/wiki/query-builder) allowing you to fluently query the database table associated with the model. The model's all method will retrieve all of the records from the model's associated database table:

```php
<?php

use WPKirk\Plugin\Model\Users;

foreach (Users::all() as $user) {
    echo $user->user_login;
}
```

### Building Queries

The Query Builder all method will return all of the results in the model's table. However, since each Model serves as a query builder, you may add additional constraints to queries and then invoke the get method to retrieve the results:

```php
$users = Users::where('id', '>', 1)
               ->orderBy('user_login')
               ->limit(10)
               ->get();
```
