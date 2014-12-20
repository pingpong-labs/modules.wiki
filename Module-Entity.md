Get an entity from a specific module.

```php
  $module = Module::get('blog');

  $module->getName();

  $module->getLowerName();

  $module->getStudlyName();

  $module->getPath();

  $module->getExtraPath('Assets');

  $module->enable();

  $module->disable();

  $module->delete();
```