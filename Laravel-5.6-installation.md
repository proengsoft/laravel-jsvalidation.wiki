[![Latest Stable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/stable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Latest Unstable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/unstable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Total Downloads](https://poser.pugx.org/proengsoft/laravel-jsvalidation/downloads)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![License](https://poser.pugx.org/proengsoft/laravel-jsvalidation/license)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

#### Modify composer.json

To install this package add `proengsoft/laravel-jsvalidation:>2.2.0` in your `composer.json`. You should change *post-update-cmd scripts* section to ensure that the Javascript assets are updated.

```php
{
    "require": {
        "laravel/framework": "5.6.*",
        ...
        "proengsoft/laravel-jsvalidation": ">2.2.0"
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
    'providers' => [
        ...
        Proengsoft\JsValidation\JsValidationServiceProvider::class,
    ],
```

```php
    'alias' => [
        ...
        'JsValidator' => Proengsoft\JsValidation\Facades\JsValidatorFacade::class,
    ],
```

#### Publish assets

Also you need to publish configuration file, Javascript assets and views by running the following Artisan commands.

```sh
$ php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider"
```

#### Change bootstrap version

By default Laravel 5.6 uses bootstrap 4, you may want to change the version of bootstrap in `config/jsvalidation.php`

```php
'view' => 'jsvalidation::bootstrap4',
```
