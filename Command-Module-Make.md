### Creating a Module

To create a new module you can simply run :

```
php artisan module:make <module-name>
```

- `<module-name>` - Required. The name of module will be created.

### Example

Create a new module
```
php artisan module:make Blog
```

Create multiple modules
```
php artisan module:make Blog User Auth
```

### Naming Convension

Because we are autoloading the modules using `psr-4`, we strongly recommend using `StudlyCase` convension.

### Folder Structure

```
laravel-app/
	app/
	bootstrap/
	vendor/
	Modules/
    ├── Blog/
	    ├── Assets/
	    ├── Config/
	    ├── Console/
	    ├── Database/
	        ├── Migrations/
	        ├── Seeders/
	    ├── Entities/
	    ├── Http/
	        ├── Controllers/
	        ├── Filters/
	        ├── Requests/
	        ├── routes.php
	    ├── Providers/
	        ├── BlogServiceProvider.php
	    ├── Resources/
	        ├── lang/
	        ├── views/
	    ├── Repositories/
	    ├── Tests/
	    ├── composer.json
	    ├── module.json
	    ├── start.php
```
