### Install Through Composer 

To install through composer, simply put the following in your composer.json file:

```json
{
    "require": {
        "pingpong/modules": "~1"
    }
}
```

And then run `composer install` to fetch the package.

### Quick Installation

You could also simplify the above code by using the following command:

```
composer require "pingpong/modules:~1"
```

### Setup

Next add the following service provider in `app/config/app.php`.

```php
'providers' => array(

    // ...

    'Pingpong\Modules\ModulesServiceProvider'

),
```

Next publish the package's configuration file by run :

Laravel 4.*
```
php artisan config:publish pingpong/modules
```

Laravel 5.
```
php artisan publish:config pingpong/modules
```

Done. Now, you are ready to create a module.