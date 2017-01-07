- [Create Javascript validations using Laravel Form Request](#create-javascript-validations-using-laravel-form-request)
- [Create Javascript validations using rules](#create-javascript-validations-using-rules)
- [Create Javascript validations using Validator instance](#create-javascript-validations-using-validator-instance)
- [Complex Conditional Validation](#complex-conditional-validations)
- [Validating multiple forms](#validating-multiple-forms)
- [Disable Javascript validation for certain fields](#disable-javascript-validation-for-certain-fields)


Laravel Javascript Validation ships with a simple, convenient facility for configuring rules, messages and attributes via the [JsValidator Facade](https://github.com/proengsoft/laravel-jsvalidation/wiki/Facade).

When `JsValidator` instance is printed in a view, the Javascript code needed to validate your form is rendered to the page. 

#### Create Javascript validations using Laravel Form Request
The easiest way to create Javascript validations is using [Laravel Form Request Validation](http://laravel.com/docs/5.1/validation#form-request-validation).

You can call the [JsValidator::formRequest()](https://github.com/proengsoft/laravel-jsvalidation/wiki/Facade#jsvalidatorformrequest) from your view passing your *FormRequest* to be validated. The javascript code will be generated using the configured template.

```html
 <!-- Scripts -->
 <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
 <script src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.1/js/bootstrap.min.js"></script>

 <!-- Laravel Javascript Validation -->
 <script type="text/javascript" src="{{ url('vendor/jsvalidation/js/jsvalidation.js')}}"></script>
 {!! JsValidator::formRequest('App\Http\Requests\MyFormRequest') !!}
```

You can get more information how to use [FormRequests](http://laravel.com/docs/5.1/validation#form-request-validation) to create Javascript validations

- [Form Request] (Form-Requests)
- [JsValidator::formRequest() reference](https://github.com/proengsoft/laravel-jsvalidation/wiki/Facade#jsvalidatorformrequest)
- [FormRequest Example](FormRequest Validation Example)

#### Create Javascript validations using rules
You can create Javascript validations using [Laravel Validation Rules](http://laravel.com/docs/5.1/validation#available-validation-rules) syntax 

```php
$validator = JsValidator::make(['name_field'=>'required']);
```

and render the object in  your view. 

```html
 <!-- Scripts -->
 <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
 <script src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.1/js/bootstrap.min.js"></script>

 <!-- Laravel Javascript Validation -->
 <script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js', '#my-form')}}"></script>
 {!! $validator !!}
```
You can get bor information of how to use Laravel rules to generate Javascript validations:
- [Using Controller validation](Controller-validation)
- [JsValidator::make() reference](https://github.com/proengsoft/laravel-jsvalidation/wiki/Facade#jsvalidatormake)
- [Controller Validation Example](Controller Validation Example)

#### Create Javascript validations using Validator instance
You can create Javascript validations using existing Laravel [Validator](http://laravel.com/api/5.1/Illuminate/Validation/Validator.html) instance

```php
$validator = Validator::make(['name_field'=>'required']);
$jsValidator = JsValidator::validator($validator)
```

and render the object in  your view.

```html
 <!-- Scripts -->
 <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
 <script src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.1/js/bootstrap.min.js"></script>

 <!-- Laravel Javascript Validation -->
 <script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js', '#my-form')}}"></script>
 {!! $jsValidator !!}
```
You can get bor information of how to use Laravel rules to generate Javascript validations:
- [Using Controller validation](Controller-validation)
- [JsValidator::validator() reference](https://github.com/proengsoft/laravel-jsvalidation/wiki/Facade#jsvalidatorvalidator)
- [Controller Validation Example](Controller Validation Example)

#### Complex Conditional Validation

For [Contitionally addiding rules](https://laravel.com/docs/5.3/validation#conditionally-adding-rules) you must indicate to JsValidation object witch attribute and rules will be validated conditionally. This rules will be validated using AJAX.

```php
$v = Validator::make($data, [
    'email' => 'required|email',
    'games' => 'required|numeric',
])

$v->sometimes('reason', 'required|max:500', function ($input) {
    return $input->games >= 100;
});
```


```php
$js = JsValidator::make($data, [
    'email' => 'required|email',
    'games' => 'required|numeric',
])
$v->sometimes('reason', 'required|max:500'
```

#### Validating multiple forms

You can validate multiple forms specifying the [jQuery seletor](https://api.jquery.com/category/selectors/) where validations will be applied

```php
$validatorUserForm = JsValidator::make(['username'=>'required']);
$validatorSearchForm = JsValidator::make(['search'=>'min:3']);
```

and render the object in  your view. The javascript code will be generated using the configured template.

```html
 <!-- Scripts -->
 <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
 <script src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.1/js/bootstrap.min.js"></script>

 <!-- Laravel Javascript Validation -->
 <script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js', '#my-form')}}"></script>
 {!! $validatorUserForm->selector('#user-form') !!}
 {!! $validatorSearchForm->selector('#search-form') !!}
```
You can get more information in [JsValidator render reference](JsValidator-Reference#selectorselector)


#### Disable Javascript validation for certain fields

Is possible disable javascript validation for certain fields. To do that you have to add `no_js_validation` to fields rules. In this example the field `phone` wont be validated with Javascript

```php
$rules=array(
     'name'  =>'required',
     'phone' => 'numeric|no_js_validation'
);
```
You can also disable Ajax validations. to do that modify `config/jsvalidation.php` file

```php
    /*
     * Enable or disable Ajax validations of Database and custom rules.
     * By default Unique, ActiveURL, Exists and custom validations are validated via AJAX
     */
    'disable_remote_validation' => true,
```
