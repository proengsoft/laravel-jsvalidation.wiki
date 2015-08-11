# Laravel 5 Javascript Validation

[![Latest Version](https://img.shields.io/github/release/proengsoft/laravel-jsvalidation.svg?style=flat-square)](https://github.com/proengsoft/laravel-jsvalidation/releases)
[![Quality Score](https://img.shields.io/scrutinizer/g/proengsoft/laravel-jsvalidation.svg?style=flat-square)](https://scrutinizer-ci.com/g/proengsoft/laravel-jsvalidation)
[![SensioLabsInsight](https://insight.sensiolabs.com/projects/ede7cf50-c591-41a0-a6c8-d2e6de4b7131/mini.png)](https://insight.sensiolabs.com/projects/ede7cf50-c591-41a0-a6c8-d2e6de4b7131)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)

[JQueryValidation]: http://jqueryvalidation.org/
[FormRequest]: http://laravel.com/docs/5.1/validation#form-request-validation
[Validators]: http://laravel.com/docs/5.1/validation#form-request-validation
[Validation Rules]: http://laravel.com/docs/5.1/validation#available-validation-rules
[Custom Validations]: http://laravel.com/docs/5.1/validation#custom-validation-rules
[Messages]: http://laravel.com/docs/5.1/validation#error-messages-and-views
[Laravel Localization]: http://laravel.com/docs/5.1/localization 
[Validation]: http://laravel.com/docs/5.1/validation 
[Validation Rules]: http://laravel.com/docs/5.1/validation#available-validation-rules
[Custom Validation Rules]: http://laravel.com/docs/5.1/validation#custom-validation-rules

This package allows to reuse your Laravel [Validation Rules][], [Messages][], [FormRequest][] and [Validators][] to validate forms transparently in client side without need to write any Javascript code or use HTML Builder Class. 

You can validate forms automatically referencing it to your defined validations. The messages are loaded from your validators and translated according your Localization preferences.
  

#### Feature overview

- Automatic creation of javascript validation based on your [Validation Rules][], [Messages][], [FormRequest][] and [Validators][].
- The package uses [Jquery Validation Plugin](http://jqueryvalidation.org/)  bundled in provided script.
- Unobtrusive integration, you can use independently of Laravel Form Builder. and no Javascript coding required.
- Uses Laravel Localization to translate messages.
- Can be configured in controllers or views.

#### Supported Rules
**All Laravel [Validation Rules][] are supported**. [ActiveURL](http://laravel.com/docs/5.1/validation#rule-active-url), [Unique](http://laravel.com/docs/5.1/validation#rule-unique) and [Exists](http://laravel.com/docs/5.1/validation#rule-exists) rules are validated automatically via AJAX

[Custom Validation Rules][] also are validated with Ajax.

This package is **incompatible** with Custom Validators classes (like [Intervention/validation](https://github.com/Intervention/validation)). In next release this issue will be resolver

