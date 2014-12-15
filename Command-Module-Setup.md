### Intro

Before we create some modules, we need to setup some modules folder. Instead of creating the modules folder maunally, we can run `module:setup` command and the command will generate the modules directory for us automatically.

By default the modules directory is in you `base_path` laravel application. You may update the modules directory before you run `module:setup` command. Also when you run this command, it will generate the modules's assets directory automatically. You may also update the modules's assets directory in the config file.

### Command

Run the following command, for first use.

```
php artisan module:setup
```