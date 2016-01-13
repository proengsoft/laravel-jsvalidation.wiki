#### Re-validation take place after every keystroke
After an initial validation, if a field has an error, any further editing of the field will fire a re-validation after every keypress.

This is the default behaviour of  [jQuery Validation Plugin](http://jqueryvalidation.org/). You can disable [**onkeyup**](http://jqueryvalidation.org/validate/#onkeyup) event in jsvalidation view 

**resources/views/vendor/jsvalidation/bootstrap.php**. 

``` html
<script>
    jQuery(document).ready(function(){
        $("<?php echo $validator['selector']; ?>").validate({
            errorElement: 'span',
            errorClass: 'help-block error-help-block',
            onkeyup: false,


```

#### Fatal Error `__toString() must not throw an exception` in view rendering

Some times Fatal Error `Method \Proengsoft\JsValidation\Javascript\JavascriptValidator::__toString()` can occur when view is rendered using [__toString()](https://github.com/proengsoft/laravel-jsvalidation/wiki/JsValidator-Reference#__tostring) magic method.

```html
<script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js')}}"></script>
{!! JsValidator::formRequest('App\Http\Requests\FontUploadRequest') !!}
```

This happen when occurs any Exception, because [You cannot throw an exception from within a __toString() method. Doing so will result in a fatal error.] (http://php.net/manual/en/language.oop5.magic.php#object.tostring).

To debug your code you can use [render()](https://github.com/proengsoft/laravel-jsvalidation/wiki/JsValidator-Reference#renderview-selector) method tho generate Javascript Validations. In this case the exceptions are thrown as usual.

```php
JsValidator::formRequest('App\Http\Requests\FontUploadRequest')->render()
```



#### Some Javascript Validations doesn't work as expected after update

Configure your `composer.json`file according [Insallation guide](https://github.com/proengsoft/laravel-jsvalidation/wiki/Installation).

Publish the javascript assets provided with the package.

```bash
php artisan vendor:publish --provider="Proengsoft\JsValidation\JsValidationServiceProvider" --force
```