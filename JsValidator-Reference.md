[JQuery selector]: http://api.jquery.com/category/selectors/
[JQuery Validation Plugin]: http://jqueryvalidation.org/
[Illuminate\Contracts\Support\Arrayable]: http://laravel.com/api/5.0/Illuminate/Contracts/Support/Arrayable.html
A `Proengsoft\JsValidation\JsValidator` instance is returned by the [[Facade]] methods.

The mainly use of this object is to provide the converted rules and messages to the view, for propper rendering of Javascript code.
 
To customize the view refer to [[Javascript Rendering]] and [JQuery Validation Plugin][] documentation.

* [`public function selector()`](#selectorselector)
* [`public function view()`](#viewview)
* [`public function render()`](#renderview-selector)
* [`Arrayable interface`](#arrayable-interface)
* [`public function __toString()`](#__tostring)

-----

#### selector($selector)

Specifies the  [jQuery selector](https://api.jquery.com/category/selectors/) to define the form to validate


##### Arguments
 
* `$selector` (string|null)
[JQuery Selector](https://api.jquery.com/category/selectors/) used to select the form to be validated.
 *Optional*, selector defined in [[Configuration]] will be used by default.
 

##### Return

* `JsValidator`. instance to be rendered. 

##### Example

*Controller*
```php
    $validator1 = JsValidator::make(['search' => 'min:3']);
    $validator2 = JsValidator::make(['name' => 'required']);
    // ...
    return view('my-form-view', compact('validator1', 'validator2'));
```
*View*
```html
    <form id="form-search">
        <input name="search" />
    </form>
    <form id="form-post">
        <input name="name" />
    </form>
    {!! $validator1->selector('#form-search') !!}
    {!! $validator2->selector('#form-post') !!}

```


------

#### view($view)

Specifies the view used to render Javascript Validations

##### Arguments
 
* `$view` ([lluminate\Contracts\View\View](http://laravel.com/api/5.0/Illuminate/Contracts/View/View.html)|string|null)
[View](http://laravel.com/docs/5.0/views) used to render the Javascript initialization code.
 *Optional*, view definned in [[Configuration]] will be used by default.
 

##### Return

* `JsValidator`. instance to be rendered. 

##### Example

*Controller*
```php
    $validator = JsValidator::make(['name' => 'required|min:5']);
    // ...
    return view('my-form-view', ['validator'=>$validator]);
```
*View*
```html
    <form>
        <input name="name" />
    </form>
    {!! $validator->view('my-form-view') !!}
```

------

#### render($view, $selector)


Render the specified view with validator data


##### Arguments

* `$view` ([lluminate\Contracts\View\View](http://laravel.com/api/5.0/Illuminate/Contracts/View/View.html)|string|null)
[View](http://laravel.com/docs/5.0/views) used to render the Javascript initialization code.
 *Optional*, view definned in [[Configuration]] will be used by default.
 
* `$selector` (string|null)
[JQuery Selector](https://api.jquery.com/category/selectors/) used to select the form to be validated.
 *Optional*, selector defined in [[Configuration]] will be used by default.
 

##### Return

* `string`. the html and Javascript code to initialize the validators. 

##### Example

*Controller*
```php
    $validator = JsValidator::make(['name' => 'required|min:5']);
    // ...
    return view('my-form-view', ['validator'=>$validator]);
```
*View*
```html
    <form>
        <input name="name" />
    </form>
    {!! $validator->render('my-custom-javascript-view', '#my-morm-id') !!}
```
-----

#### ignore($selector)
By default hidden fields are not validated. You can override this behaviour with this method
specifyings the  [jQuery selector](https://api.jquery.com/category/selectors/) from elements to be to ignored when validating, simply filtering them out. See [jQuery Validation Reference](http://jqueryvalidation.org/validate/#ignore) to get more information.

##### Arguments
 
* `$selector` (string)
[JQuery Selector](https://api.jquery.com/category/selectors/) used to select the elements to ignore.
 

##### Return

* `JsValidator`. instance to be rendered. 

##### Example

*Controller*
```php
    $validator = JsValidator::make(['name' => 'required|min:5']);
    $validator->ignore('.no-validate');
    // ...
    return view('my-form-view', ['validator'=>$validator]);
```
*View*
```html
    <form>
        <!-- This field will be ignored in validation -->
        <input name="name" class="no-validate" />
    </form>
    {!! $validator->selector('#my-morm-id') !!}
```


------
------

#### Arrayable interface

This class implements [Illuminate\Contracts\Support\Arrayable][] interface tho provide validation data to view. This keys are provided:

* `selector` [JQuery selector][] to find the form to validate.
* `rules` [JQuery Validation Plugin] rules to validate the form
* `messages` *(deprecated)* Always empty.  

-----

#### __toString()

When this class is converted to *string* is called `render` method with default view and selector

```php
    public function __toString()
    {
         return $this->render();
    }
```