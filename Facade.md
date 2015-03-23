[JQuery selector]: http://api.jquery.com/category/selectors/ 
[Laravel Validation Rules]: http://laravel.com/docs/5.0/validation#available-validation-rules
[Form Request]: http://laravel.com/docs/5.0/validation#form-request-validation
[Illuminate\Foundation\Http\FormRequest]: http://laravel.com/api/5.0/Illuminate/Foundation/Http/FormRequest.html
[Illuminate\Contracts\Validation\Validator]: http://laravel.com/api/5.0/Illuminate/Contracts/Validation/Validator.html

The Laravel Javascript Jalidation package comes with a handy Facade to make creating and rendering your validators easily.

* [`JsValidator::make()`](#jsvalidatormake) 
* [`JsValidator::formRequest()`](#jsvalidatorformrequest) 
* [`JsValidator::validator()`](#jsvalidatorvalidator) 

------------

#### JsValidator::make()

Creates JsValidator instance based on rules and message arrays.


```php
JsValidator::make($rules, $messages, $customAttributes, $selector)
```


##### Arguments

* `$rules` (array)  Validation rules using the [Laravel Validation Rules][] syntax. used. *Required* 
* `$messages` (array)  Messages showed when validation fails. *Optional*, if empty default localized laravel messages are used.
* `$customAttributes` (array) Custom attribute names. *Optional*
* `$selector ` (string) [JQuery selector][] to select the HTML form to be validated. *Optional*, by default value defined in [[Configuration]]  will be used. 

##### Returns

* [\Proengsoft\JsValidation\JsValidator](JsValidator-Class) instance


##### Example

```php
$validator = JsValidator::make(
    [
        'name' => 'Dayle',
        'password' => 'lamepassword',
        'email' => 'email@example.com'
    ],
    [
        'name' => 'required',
        'password' => 'required|min:8',
        'email' => 'required|email|unique:users'
    ],
    [],
    '#user-form'
)
```

-----

#### JsValidator::formRequest()

Creates JsValidator instance based on FormRequest.


```php
JsValidator::formRequest($formRequest, $selector)
```


##### Arguments

* `$formRequest` ([Illuminate\Foundation\Http\FormRequest][]|string) [Form Request][] name or instance with validations.
* `$selector ` (string) [JQuery selector][] to select the HTML form to be validated. *Optional*, by default `form` will be used. 

##### Returns

* [\Proengsoft\JsValidation\JsValidator](JsValidator-Class) instance


##### Example

```php
$validator = JsValidator::formRequest(
    'App\Http\Requests\StoreBlogPostRequest', 
    '#post-form'
);
```

-----

#### JsValidator::validator()

Creates JsValidator instance based on Validator instance. 


```php
JsValidator::validator()(\Illuminate\Contracts\Validation\Validator $validator, null $selector)
```


##### Arguments

* `$validator` ([Illuminate\Contracts\Validation\Validator][])
* `$selector ` (string) [JQuery selector][] to select the HTML form to be validated. *Optional*, by default `form` will be used. 

##### Returns

* [\Proengsoft\JsValidation\JsValidator](JsValidator-Class) instance


##### Example

```php
$validator = Validator::make(
    ['name' => 'Dayle'],
    ['name' => 'required|min:5']
);
// ....
$jsval = JsValidator::validator($validator);
```