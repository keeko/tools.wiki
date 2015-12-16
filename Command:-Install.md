What the install command should possibly do:

1. Ask the user for database connection parameters, puts them into `config/database.yml`
2. Ask for the default locale (default is: `en_US`)
3. Ask for root url, passes them to the composer install script `composer run-script install`

