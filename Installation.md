1. Download the project in where ever you want with git.
2. Please first check your php configuration and make sure your timezone' option is fixed on "Europe/Paris".
   You can use the following command to find your propre configuration file: <br/>
   **php -i | grep 'Configuration File'** 
3. Regular installation: <br/> 
   **php composer.phar install**<br/>
   If you have already installed composer in your computer:<br/>
   **composer install** <br/>
   And if you find yourself with some error: <br/>
   **php composer.phar install --prefer-source**
4. Now we will entrer the database part:<br/>
       * First check the app/config/parameters.yml file for your local database setting.
       * Then under the root of project, lance:<br/>
         **php app/console doctrine:database:drop --force**<br/>
         **php app/console doctrine:database:create**<br/>
         **php app/console doctrine:schema:create**<br/>
         **php app/console doctrine:fixtures:load**<br/>
   You have finished the database migration.
5. Finally we will set up all assets: <br/>
   **php app/console assets:install web/**

Attention: if you have problem with the cache, please lance:<br/>
**php app/console cache:clear**<br/>
If you want to be notified by all comments given by php, add the following option into your php.ini: <br/>
**xdebug.max_nesting_level = 200**