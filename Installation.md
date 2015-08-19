
[![Latest Stable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/stable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Total Downloads](https://poser.pugx.org/proengsoft/laravel-jsvalidation/downloads)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Latest Unstable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/unstable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![License](https://poser.pugx.org/proengsoft/laravel-jsvalidation/license)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

#### Update composer.json

To install this package add `proengsoft/laravel-jsvalidation:~1.1` in your composer.json. You should  add as well, this command 

```
php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider" --tag=public --force
```

in the  *post-update-cmd scripts* section to ensure that the Javascript assets are updated.

```php
{
    "require": {
        "laravel/framework": "5.1.*",
        ...
        "proengsoft/laravel-jsvalidation": "~1.1"
    },
    ...
    "scripts": {
        "post-update-cmd": [
            ....
            "php artisan vendor:publish --provider=\"Proengsoft\\JsValidation\\JsValidationServiceProvider\" --tag=public --force"
        ],
    },
}
```
Run `composer update` command to install the package.

```sh
$ composer update
```


#### Configure Laravel

To configure Laravel, simply edit `/config/app.php` file and add the `JsValidationServiceProvider` and `JsValidator`alias as below:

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

#### Publish assets

Also you need to publish configuration file, Javascript assets and views by running the following Artisan commands.

```sh
$ php artisan vendor:publish
```

### Upgrade from previous versions

If you are upgrading the package from previous version you should ensure that the published Javascripts versions match with the vendor files.

Republish the Javascript assets after composer update

````sh
php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider" --force --force
````
This command will **overwrite** settings and package view

and make sure that your `composer.json` file is configured according this guide.


