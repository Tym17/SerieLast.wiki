# Install

## Prerequisites
* Apache server with rewrite module activated
* PHP 5.6 with SQLite3 (Should be included in PHP)

## Upload SerieLast to your server
Either by using a FTP client or by cloning this repo directly on your server.

## Preparing the configuration
In [config/appconfig.php](https://github.com/Tym17/SerieLast/blob/master/config/appconfig.php), change **APP_URL** to the URL your SerieLast installation will have (It depends on where you upload it on your server and if you set a Virtual Host for it in Apache config).

## Installing/Purging the database
Navigate to your SerieLast's URL and click on the *Install menu* button, and click on the *Populate Db* button.

## Adding users
Navigate to your SerieLast's URL and click on the *Install menu* button, this will bring you to a menu where you can choose to set up/purge the database and add a new user. You need to set up the database at least once before creating new users. 
Also make sure that once you are done with adding users, you navigate back to [config/appconfig.php](https://github.com/Tym17/SerieLast/blob/master/config/appconfig.php) and change **APP_INSTALLED** to *true*. This will lock the install menu and prevent anybody to access it.