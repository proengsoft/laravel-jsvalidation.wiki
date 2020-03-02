[![Latest Stable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/stable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Latest Unstable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/unstable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Total Downloads](https://poser.pugx.org/proengsoft/laravel-jsvalidation/downloads)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![License](https://poser.pugx.org/proengsoft/laravel-jsvalidation/license)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

## Require dependencys
```sh
$ composer require proengsoft/laravel-jsvalidation:^2.5
```

## Publish assets

Also you need to publish configuration file, Javascript assets and views by running the following Artisan commands.

```sh
$ php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider"
```

## Change bootstrap version

By default Laravel 6 uses bootstrap 4, you may want to change the version of bootstrap in `config/jsvalidation.php`

```php
'view' => 'jsvalidation::bootstrap4',
```

Keep in mind to copy your files using mix, so add in `webpack.mix.js` file
```
mix.copy('vendor/proengsoft/laravel-jsvalidation/public/js/jsvalidation.min.js', 'public/vendor/jsvalidation/js/');
```
and add these files to `.gitignore` to prevent them being tracked
```
/public/vendor
```