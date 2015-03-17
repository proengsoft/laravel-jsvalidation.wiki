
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