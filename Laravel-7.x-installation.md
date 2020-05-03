[![Latest Stable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/stable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Latest Unstable Version](https://poser.pugx.org/proengsoft/laravel-jsvalidation/v/unstable)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![Total Downloads](https://poser.pugx.org/proengsoft/laravel-jsvalidation/downloads)](https://packagist.org/packages/proengsoft/laravel-jsvalidation) [![License](https://poser.pugx.org/proengsoft/laravel-jsvalidation/license)](https://packagist.org/packages/proengsoft/laravel-jsvalidation)

## Require dependency
```sh
$ composer require proengsoft/laravel-jsvalidation
```

## Publish assets
Also you need to publish configuration file, Javascript assets and views by running the following Artisan commands.

```sh
$ php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider"
```

## Change bootstrap version

By default we use `bootstrap` to render Javascript validation code. You may want to change the version of `bootstrap` to `bootstrap4` in `config/jsvalidation.php`by editing that line:

```php
'view' => 'jsvalidation::bootstrap4',
```

Keep in mind to copy your files using mix, so add in `webpack.mix.js` file
```
mix.copy('vendor/proengsoft/laravel-jsvalidation/resources/views', 'resources/views/vendor/jsvalidation')
    .copy('vendor/proengsoft/laravel-jsvalidation/public', 'public/vendor/jsvalidation');
```
and add these files to `.gitignore` to prevent them being tracked
```git
/resources/views/vendor/
/public/vendor/
```

After that Laravel project preparation You can use thet package like this:
```
<script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js') }}"></script>
{!! JsValidator::formRequest('App\Http\Requests\StorePostRequest') !!}
```