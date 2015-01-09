**# INSTALL PHPUNIT**

curl https://phar.phpunit.de/phpunit.phar -o phpunit.phar
chmod +x phpunit.phar
mv phpunit.phar /usr/local/bin/phpunit


**# USE THE COMMEND**
phpunit -c app src/SOSVelo/Bundle/UserBundle/Tests/Utility/UserMessageTest.php 
