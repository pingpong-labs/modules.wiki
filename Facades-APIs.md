### The Available Facades

Get all modules.
```php
Module::all();
```

Get all cached modules.
```php
Module::getCached()
```

Get ordered modules. The modules will order by `priority` key in `module.json` file.
```php
Module::getOrdered();
```

Get scanned modules.
```php
Module::scan();
```

Find a specific module.
```php
Module::find('module-name`);
```

Find a module, if there return the `Module` instance, otherwise throw `Pingpong\Modules\Exeptions\ModuleNotFoundException`.
```php
Module::findOrFail('module-name');
```

Get scanned paths.
```php
Module::getScanPaths();
```

Get all module as collection instance.
```php
Module::toCollection();
```

Get modules by the status. 1 for active and 0 for not active.
```
Module::getByStatus(1);
```

Check the specified module. If there will return `true`, otherwise `false`.
```php
Module::has('blog');
```

Get all enabled modules.
```php
Module::enabled();
```

Get all disabled modules.
```php
Module::disabled();
```