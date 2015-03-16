[JQueryValidation]: http://jqueryvalidation.org/
[php.js]: http://phpjs.org/

**Laravel Javascript Validation** uses [JQueryValidation][]  and [php.js][] to validate forms. 
This dependencies are bundled in the provided `public/vendor/jsvalidation/js/jsvalidation.js` file.

To use this package you muts include jQuery and *before* the provided `public/vendor/jsvalidation/js/jsvalidation.js` script

```html
<html>
    .....
    <body>
    .....
    
     <!-- Scripts -->
     <script src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
     <script src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.1/js/bootstrap.min.js"></script>
     
     <!-- Laravel Javascript Validation -->
     <script type="text/javascript" src="{{ asset('vendor/jsvalidation/js/jsvalidation.js')}}"></script>
    </body>
</html>
```