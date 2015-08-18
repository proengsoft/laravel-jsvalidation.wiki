
[![Latest Stable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/stable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Total Downloads](https://poser.pugx.org/proengsoft/laravel-jsvalidation/downloads)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Latest Unstable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/unstable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![License](https://poser.pugx.org/proengsoft/laravel-jsvalidation/license)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

You can install this package via composer. 
Require `proengsoft/laravel-jsvalidation` in composer.json.

```php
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
php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider" --tag="public" --force
````


