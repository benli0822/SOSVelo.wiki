**INSTALL PHPUNIT**

curl https://phar.phpunit.de/phpunit.phar -o phpunit.phar
/n
chmod +x phpunit.phar
/n
mv phpunit.phar /usr/local/bin/phpunit


**USE THE COMMEND**
phpunit -c app src/SOSVelo/Bundle/UserBundle/Tests/Utility/UserMessageTest.php 
