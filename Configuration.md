### Publishing Configuration

You can publish the configuration file by follow [this instruction](https://github.com/pingpong-labs/modules/wiki/Installation#setup)

### The Available Options

- `modules` - Used for save the generated modules.
- `assets` - Used for save the modules's assets from each modules.
- `migration` - Used for save the modules's migrations if you publish the modules's migrations.
- `generator` - Used for generate modules folders.
- `scan` - Used for allow to scan other folders.
  - `enabled` - If `true`, the package will scan other paths. By default the value is `false`
  - `paths` - The list of path which can scanned automatically by the package.
- `composer`
  - `vendor` - Composer vendor name.
  - `author.name` - Composer author name.
  - `author.email` - Composer author email.
- `cache`
  - `enabled` - If `true`, the scanned modules (all modules) will cached automatically. By default the value is `false`
  - `key` - The name of cache.
  - `lifetime` - Lifetime of cache.