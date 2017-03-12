Let's go ahead, change directory and install the WP Bones Framework Library inside plugin:

```shell
$ php bones install "<your plugin name>"
```

If you leave blank `<your plugin name>`, a command line prompt will be displayed and you will be asked to enter a new Plugin name. Bones command will use this information to perform some changes into the code. Also, **bones** command will use it as namespace as well as slug. For example, if you enter `My WP Plugin`, bones command will create:

```
My WP Plugin          Name of plugin
MyWPPlugin            Namespace, see [PSR-4 autoloading standard](http://www.php-fig.org/psr/psr-4/)
my_wp_plugin_slug     Plugin slug
my-wp-plugin          Internal id
```



## Naming Your Plugin again

After installing **your plugin**, you may wish to change the plugin name again. 

> :pushpin: 
>
> **Note**: Remember that a plugin name is bound to PHP namespace. This because WordPress doesn't support namespace in current plugin architecture.

You can do this, by using the `rename` command in bones command line:

```shell
$ php bones rename "WP My Awesome Plugin"
```

In this case, you will get:

```
WP My Awesome Plugin     Name of plugin
WPMyAwesomePlugin        Namespace (PSR-4)
wp_my_awesome_plugin     Plugin slug
wp-my-awesome_plugin     Internal id
```