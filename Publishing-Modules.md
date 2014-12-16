### Introduction

Have you created a laravel modules? Yes, I've. Then, I want to publish my modules. Where do I publish it? That's is the question. What the answer ? The answer is [Packagist](http://packagist.org). In pingpong/modules version >= 1.2.0, when you generate a module, you will see there is a new file generated called `composer.json`.

### Autoloading

By default the `vendor` directory not scanned automatically, you need to update the configuration file to allow that. Set `scan.enabled` value to `true`. For example :

```php
// file [laravel-app]/config/packages/pingpong/modules/paths.php

return [
   //...
   'scan' => [
     'enabled' => true
   ]
   //...
]
```
 
### Publishing The Module

After creating a module and you sure your module module have been already used by other developers. You can push your module to [github](https://github.com) or [bitbucket](https://bitbucket.org) and after that you can submit your module to the packagist website.

You can follow this step to publish your module.

1. Create A Module.
2. Push the module to github.
3. Submit your module to the packagist website.
   Submit to packagist is very easy, just given your github repository, click submit and you done.