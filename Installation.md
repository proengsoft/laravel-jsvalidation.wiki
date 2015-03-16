You can install this package via composer. 
Require `proengsoft/laravel-jsvalidation` in composer.json.

```json
    {
        "require": {
            "laravel/framework": "5.0.*",
            ...
            "proengsoft/laravel-jsvalidation": "*"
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

Also you need to publish configuration file and assets by running the following Artisan commands.

```php
$ php artisan vendor:publish proengsoft/laravel-jsvalidation
```