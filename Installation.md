[![Latest Stable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/stable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Latest Unstable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/unstable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Total Downloads](https://poser.pugx.org/proengsoft/laravel-jsvalidation/downloads)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![License](https://poser.pugx.org/proengsoft/laravel-jsvalidation/license)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

#### Modify composer.json

##### Laravel 5.3 and older

To install this package add `proengsoft/laravel-jsvalidation:^1.5` in your `composer.json`. You should change *post-update-cmd scripts* section to ensure that the Javascript assets are updated.

```php
{
    "require": {
        "laravel/framework": "5.2.*",
        ...
        "proengsoft/laravel-jsvalidation": "^1.5"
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

##### Laravel 5.4 and newer

To install this package add `proengsoft/laravel-jsvalidation:^2.0` in your `composer.json`. You should change *post-update-cmd scripts* section to ensure that the Javascript assets are updated.

```php
{
    "require": {
        "laravel/framework": "5.4.*",
        ...
        "proengsoft/laravel-jsvalidation": "^2.0"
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
        Proengsoft\JsValidation\JsValidationServiceProvider::class,
    ),
```


```php
    'alias' => array(
        ...
        'JsValidator' => Proengsoft\JsValidation\Facades\JsValidatorFacade::class,
    ),
```

#### Publish assets

Also you need to publish configuration file, Javascript assets and views by running the following Artisan commands.

```sh
$ php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider"
```
