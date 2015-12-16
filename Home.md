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

- *[`keeko new`](https://github.com/keeko/tools/wiki/Command:-new) - Creates a new keeko project and runs `composer install --no-dev`
- *[`keeko install`](https://github.com/keeko/tools/wiki/Command:-install) - Installs database and keeko core system
- *`keeko install:app vendor/name` - Installs an app with a given url
- *`keeko install:activate vendor/name` - Activates a module
- *`keeko install:deactivate vendor/name` - Deactivates a module 
- *[`keeko update`](https://github.com/keeko/tools/wiki/Command:-update) - Runs `composer update --no-dev` and updates everything

Note: * These tasks are still todo
