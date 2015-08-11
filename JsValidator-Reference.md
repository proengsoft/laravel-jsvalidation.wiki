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
    $validator = JsValidator::make(['name' => 'required|min:5']);
    // ...
    return view('my-form-view', ['validator'=>$validator]);
```
*View*
```html
    <form>
        <input name="name" />
    </form>
    {!! $validator->selector('#my-morm-id') !!}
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

------

#### Arrayable interface

This class implements [Illuminate\Contracts\Support\Arrayable][] interface tho provide validation data to view. This keys are provided:

* `selector` [JQuery selector][] to find the form to validate.
* `rules` [JQuery Validation Plugin] rules to validate the form
* `messages` Messages displayed when validation fails.  

-----

#### __toString()

When this class is converted to *string* is called `render` method with default view and selector

```php
    public function __toString()
    {
         return $this->render();
    }
```
