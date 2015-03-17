#### Rules and Messages

Laravel Javascript Validation ships with a simple, convenient facility for configuring rules error messages via the `JsValidator` facade.

The `JsValidator` created by the *Facade* inherits from [Laravel Validation](http://laravel.com/docs/5.0/validation), so you can use all methods and procedures that Laravel provides to 
setup your validations. 

Also class and rule syntax are the same that Laravel Validation class implements. When the instance is printed in a 
view the Javascript code needed to validate your form is rendered to the page. 

```php
 $validator = JsValidator::make(
     [
        'name' => 'required',
        'password' => 'required|min:8',
        'email' => 'required|email|unique:users'
      ],
      [
        'name' => 'validation.my_custom_lang_message'
        'password.required' => ':attribute can't be empty'
        'password.min' => ':attribute should has at least :min chars'
      ],
      [
        'name' => 'Username',
        'password=> 'Password'
        'email' => 'E-Mail'
       ],
       '#myform'
 );
```
**First argument** passed to the `make` method is the validation rules that should be applied to the data. The rule syntax is the same that 
Laravel `Validation` class.

**Second *(optional)* argument** passed to the `make` method is the custom error messages showed when validation fails.
By default `jsValidator` uses the Laravel messages translated according [Laravel Localization][] settings but if you want 
you can customize the message for each rule.

**Third *(optional)* argument`**  passed to the `make` method is the custom attribute name displayed in error messages.

**Fourth *(optional)* argument`** passed to the `make` method is the JQuery selector to find the form to validate. By default this
selector is `form` so, any form will be validated.  You can change the default selector in `config/jsvalidation.php` config file

#### Form Request

Yo also can use your [FormRequest][] to create the Javascript validations.

```php
$validator = JsValidator::formRequest('App\Http\Request\MyFormRequest');
$validator = JsValidator::formRequest('App\Http\Request\MyFormRequest', '#my-form');
```

**First parameter** is the fully qualified class name or instance of the *FormRequest* that you want to validate.

**Second *(optional)* parameter** is the JQuery form selector to find the form to validate.
