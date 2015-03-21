(\Proengsoft\JsValidation\JsValidator):API-JsValidator

The Laravel Javascript Jalidation package comes with a handy Facade to make creating and rendering  your validators easily.


JsValidator Facade
-------


#### JsValidator::make()

```php
JsValidator::make(array $rules, array $messages, array $customAttributes, null|string $selector)
```

Creates JsValidator instance based on rules and message arrays





##### Arguments

* $rules **array**
* $messages **array**
* $customAttributes **array**
* $selector **null|string**

##### Returns

* [Proengsoft\JsValidation\JsValidator][] instance


#### JsValidator::formRequest()

```php
JsValidator::formRequest()($formRequest, null $selector)
```

Creates JsValidator instance based on FormRequest





##### Arguments

* $formRequest **mixed**
* $selector **null**

##### Returns

* Proengsoft\JsValidation\JsValidator instance



#### JsValidator::validator()

```php
JsValidator::validator()(\Illuminate\Contracts\Validation\Validator $validator, null $selector)
```

Creates JsValidator instance based on Validator





##### Arguments

* $validator **Illuminate\Contracts\Validation\Validator**
* $selector **null**

##### Returns

* Proengsoft\JsValidation\JsValidator instance


