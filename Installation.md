
[![Latest Version](https://img.shields.io/github/release/proengsoft/laravel-jsvalidation.svg?style=flat-square)](https://github.com/proengsoft/laravel-jsvalidation/releases)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)
[![Build Status](https://img.shields.io/travis/proengsoft/laravel-jsvalidation/master.svg?style=flat-square)](https://travis-ci.org/proengsoft/laravel-jsvalidation)
[![Coverage Status](https://img.shields.io/scrutinizer/coverage/g/proengsoft/laravel-jsvalidation.svg?style=flat-square)](https://scrutinizer-ci.com/g/proengsoft/laravel-jsvalidation/code-structure)
[![Quality Score](https://img.shields.io/scrutinizer/g/proengsoft/laravel-jsvalidation.svg?style=flat-square)](https://scrutinizer-ci.com/g/proengsoft/laravel-jsvalidation)
[![Total Downloads](https://img.shields.io/packagist/dt/proengsoft/laravel-jsvalidation.svg?style=flat-square)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

You can install this package via composer. 
Require `proengsoft/laravel-jsvalidation` in composer.json.

```
{
    "require": {
        "laravel/framework": "5.1.*",
        ...
        "proengsoft/laravel-jsvalidation": "1.1.*"
    }
    ...
}
```

Run `composer update` and Composer will download the package. After the package is downloaded, open `/config/app.php` and add the service provider and alias as below:

```php
    'providers' => array(
        ...
        'Proengsoft\JsValidation\JsValidationServiceProvider',
    ),
```


```php
    'alias' => array(
        ...
        'JsValidator' => 'Proengsoft\JsValidation\Facades\JsValidatorFacade',
    ),
```

Also you need to publish configuration file, assets and view by running the following Artisan commands.

```sh
$ php artisan vendor:publish
```

### Upgrade from previous versions

if you are upgrading the package from previous version you should to republish the Javascript assets after
composer update

````sh
php  artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider" --tag="public" --force
````


