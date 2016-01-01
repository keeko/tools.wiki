Let's see what keeko tools can do:

# Developer
Mostly used for code generation

- `keeko init` - inits a skeleton package into a keeko package
- `keeko generate:action` - generates actions for a module
- `keeko generate:response` - generates responses for available actions in a module
- `keeko generate:api` - generates swagger api for a module
- `keeko magic` - runs all of the above in one step

# Administrator
To manage keeko installations

- *[`keeko install`](https://github.com/keeko/tools/wiki/Command:-install) - Creates a new keeko project and runs `composer install --no-dev`
- *[`keeko setup`](https://github.com/keeko/tools/wiki/Command:-setup) - Installs database and keeko core system
- *`keeko app:setup vendor/name` - Installs an app with a given url
- *`keeko module:activate vendor/name` - Activates a module
- *`keeko module:deactivate vendor/name` - Deactivates a module 
- *[`keeko update`](https://github.com/keeko/tools/wiki/Command:-update) - Runs `composer update --no-dev` and updates everything
- *`keeko require` - to install a new package (without triggerig dev updates)

Note: * These tasks are still todo
