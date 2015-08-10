[JQuery selector]: http://api.jquery.com/category/selectors/
[JQuery Validation Plugin]: http://jqueryvalidation.org/
[Illuminate\Contracts\Support\Arrayable]: http://laravel.com/api/5.0/Illuminate/Contracts/Support/Arrayable.html
A `Proengsoft\JsValidation\JsValidator` instance is returned by the [[Facade]] methods.

The mainly use of this object is to provide the converted rules and messages to the view, for propper rendering of Javascript code.
 
To customize the view refer to [[Javascript Rendering]] and [JQuery Validation Plugin][] documentation.

* [`Arrayable interface`](#arrayable-interface)
* [`public function render()`](#renderview)
* [`public function __toString()`](#__tostring)


-----

#### Arrayable interface

This class implements [Illuminate\Contracts\Support\Arrayable][] interface tho provide validation data to view. This keys are provided:

* `selector` [JQuery selector][] to find the form to validate.
* `rules` [JQuery Validation Plugin] rules to validate the form
* `messages` Messages displayed when validation fails.  

-----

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

#### __toString()

When this class is converted to *string* is called `render` method with default view

```php
    public function __toString()
    {
        try {
            return $this->render();
        } catch (\Exception $e) {
            return '';
        }
    }
```

