##### __toString() must not throw an exception

```html
<script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js')}}"></script>
{!! JsValidator::formRequest('App\Http\Requests\FontUploadRequest') !!}
```

I get the error 
```
Method \Proengsoft\JsValidation\Javascript\JavascriptValidator::__toString() must not throw an exception
```