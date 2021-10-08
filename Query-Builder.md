WP Bones's database query builder provides a convenient, fluent interface to creating and running database queries. It can be used to perform most database operations in your application and works perfectly with all of Laravel's supported database systems.

## Retrieving All Rows From A Table

You may use the `table` method provided by the `DB` class to begin a query. The `table` method returns a fluent query builder instance for the given table, allowing you to chain more constraints onto the query and then finally retrieve the results of the query using the `get` method:

```php
<?php

namespace WPKirk\Http\Controllers;

use WPKirk\WPBones\Database\DB;

class UserController extends Controller
{
    /**
     * Show a list of all of the application's users.
     *
     */
    public function index()
    {
        $users = DB::table('users')->get();

        return view('user.index', ['users' => $users]);
    }
}
```

The `get` method returns an `WPKirk\WPBones\Database\Support\Collection` instance containing the results of the query where each result is an instance of the PHP `stdClass` object. You may access each column's value by accessing the column as a property of the object:

```php
use WPKirk\WPBones\Database\DB;

$users = DB::table('users')->get();

foreach ($users as $user) {
    echo $user->name;
}
```

## Retrieving A Single Row / Column From A Table

If you just need to retrieve a single row from a database table, you may use the `DB` class's `first` method. This method will return a single `stdClass` object:

```php
$user = DB::table('users')->where('user_login', 'admin')->first();

return $user->email;
```

To retrieve a single row by its `id` column value, use the `find` method:

```php
$user = DB::table('users')->find(3);
```

## Retrieving A List Of Column Values

If you would like to retrieve an `WPKirk\WPBones\Database\Support\Collection` instance containing the values of a single column, you may use the `pluck` method. In this example, we'll retrieve a collection of user names:

```php
use WPKirk\WPBones\Database\DB;

$names = DB::table('users')->pluck('user_login');

foreach ($names as $name) {
    echo $name;
}
```

## Aggregates

The query builder also provides a variety of methods for retrieving aggregate values like `count` (max, min, avg, and sum in progress yet). You may call any of these methods after constructing your query:

```php
use WPKirk\WPBones\Database\DB;

$users = DB::table('users')->count();
```

# Select Statements

---

## Specifying A Select Clause

You may not always want to select all columns from a database table. Using the `select` method, you can specify a custom "select" clause for the query:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
            ->select('user_login', 'user_email as email')
            ->get();
```
