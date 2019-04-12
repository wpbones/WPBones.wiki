The Eloquent ORM included with WP Bones provides a beautiful, simple ActiveRecord implementation for working with your database. Each database table has a corresponding "Model" which is used to interact with that table. Models allow you to query for data in your tables, as well as insert new records into the table.

You'll find a complete demo of database model in the WP Kirk demo branch:

```shell
$ git clone -b demo https://github.com/wpbones/WPKirk.git <your plugin folder>
```

Here you'll find also a migration example. For more details see [Migrations](migrations)

## Defining Models

To get started, let's create an database model. Models typically live in the `plugin` directory, but you are free to place them anywhere that can be auto-loaded according to your `composer.json` file. All database models extend `Illuminate\Database\Eloquent\Model` class.

The easiest way to create a model instance is using the `make:model` bones command. You can create a model for either existent WordPress tables or your own database table:

```shell
php bones make:model Product
```

The above command will create a file `Product.php` within `plugin/Http/Controllers` folder:

```
<?php

namespace WPKirk\Http\Controllers;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    /**
     * The table associated with the model.
     *
     * @var string
     */
    protected $table = 'products';

    /**
      * The primary key for the model.
      *
      * @var string
      */
    protected $primaryKey = 'log_id';

    /**
     * Get the table associated with the model.
     *
     * @return string
     */
    public function getTable()
    {
        global $wpdb;

        return $wpdb->prefix . parent::getTable();
    }
}

```

> 📌 **Note**: as you will see below, in the above example you will have to set the property `primaryKey` because the products table uses `log_id`  instead of `id`

### Table names with WordPress prefix

By convention, the "snake case", plural name of the class will be used as the table name unless another name is explicitly specified. So, in this case, the model will assume the `Product` model stores records in the `product` table. You may specify a custom table by changing the `table` property on your model.

However, as you know, the real name of the table `products` is `{prefix}_products`. Usually, `{prefix}` is `wp_` for default. Anyway, you don't need to use the WordPress prefix, WP Bones will do that for you:

```php
/**
 * Get the table associated with the model.
 *
 * @return string
 */
public function getTable()
{
    global $wpdb;

    return $wpdb->prefix . parent::getTable();
}
```

Since WP Bones use the complete illuminate database package, for further documentation on using the various database facilities this library provides, consult the [Laravel framework documentation](https://laravel.com/docs)](<https://laravel.com/docs/5.8/eloquent>)

