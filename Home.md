[JQueryValidation]: http://jqueryvalidation.org/
[FormRequest]: http://laravel.com/docs/5.0/validation#form-request-validation
[Validators]: http://laravel.com/docs/5.0/validation#form-request-validation
[Validation Rules]: http://laravel.com/docs/5.0/validation#available-validation-rules
[Custom Validations]: http://laravel.com/docs/5.0/validation#custom-validation-rules
[Messages]: http://laravel.com/docs/5.0/validation#error-messages-and-views
[Laravel Localization]: http://laravel.com/docs/5.0/localization 
[Validation]: http://laravel.com/docs/5.0/validation 

This package allows to reuse your Laravel [Validation Rules][], [Messages][], [FormRequest][] and [Validators][] to validate forms via Javascript transparently. You can validate forms automatically
 referencing it to your defined validations. The messages are loaded from your validators and translated according your Localization preferences.
  
The Javascript validations are made using [JQueryValidation][], that is compiled into javascript in the package. 


#### Feature overview

- Automatic creation of javascript validation based on your [Validation Rules][], [Messages][], [FormRequest][] and [Validators][].
- Uhe package uses bundled [Jquery Validation Plugin](http://jqueryvalidation.org/)  
- Unobtrusive integration, you can use independently of Laravel Form Builder. and no Javascript coding required.
- Uses Laravel Localization to translate messages.
- Can be configured in controllers or views.

#### Supported Rules
All Laravel validations rules ar supported with this exceptions:

##### Exist
The `Exist` rule always return true due remote validations are not yet implemmented.

##### Active URL
The `Active URL` rule only checks if URL is valid, not check if URL is active. This is because client has network visibility
 different than the server 

