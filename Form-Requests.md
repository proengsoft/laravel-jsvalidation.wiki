Yo also can use your [FormRequest](http://laravel.com/docs/5.0/validation#form-request-validation) to create the Javascript validations.

```php
$validator = JsValidator::formRequest('App\Http\Request\MyFormRequest');
$validator = JsValidator::formRequest('App\Http\Request\MyFormRequest', '#my-form');
```

**First parameter** is the fully qualified class name or instance of the *FormRequest* that you want to validate.

**Second *(optional)* parameter** is the JQuery form selector to find the form to validate.
