## Prequisites:
* IIS
* PHP 7.0.30
* Composer
* Yarn
* NodeJS

## IIS and PHP:
* [Enable IIS](https://msdn.microsoft.com/en-us/library/ms181052(v=vs.80).aspx)
In order to launch the project, it is recommended to install
* Open IIS and click **get new web platform components**
* Install PHP 7.0.30 for x64.
* Go to ProgramFiles/PHP/v7.0/php.ini and remove following lines:
```
[PHP_WINCACHE]
extension=php_wincache.dll
```

## Composer:
* When installing, select PHP 7.0.30
* Don't add proxy or anything else

## Final Steps
* Clone repository and run `composer install` in terminal
* Run `php bin/console server:run` in terminal
