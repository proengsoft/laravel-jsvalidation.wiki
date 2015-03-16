The package works out of box with default settings if you are using [Bootstrap](http://getbootstrap.com/)

You can personalize some options modifying the `config/jsvalidation.php` file

```php

    /**
     * Default view used to render Javascript validation code
     */
    'view' => 'jsvalidation::bootstrap',


    /**
     * Default JQuery selector find the form to be validated.
     * By default, the validations are applied to all forms.
     */
    'form_selector' => 'form',

```
