The following functions provide the recommended way to access data which is managed by _Options Definitely_. If you don't like to use them, you can of course still continue using the respective WordPress Core methods.

## `wpod_get_options( $tab_slug, $formatted = false )`

* **Parameters:**
    * `$tab_slug` _(required)_: _string_ (slug of the tab to retrieve options for)
    * `$formatted` _(optional)_: _boolean_ (whether to format the values for outputting them, default is _false_)
* **Return Value:** _array_ (array of field slugs and their values)

This method allows you to retrieve a group of settings, to be precise, all the settings of a single tab as an array of `$field_slug => $setting_value`. It works almost similar to the WordPress Core function `get_option()`, it has a few improvements though: The array will always contain values for all fields of the tab, even if the options have not been initialized yet - unitialized fields will have their defaults as values. The second parameter of the function provides another improvement which might be useful in some cases: It automatically formats the values for outputting them depending on each field type, for example, a date will be properly formatted (according to the date/time setting in WordPress) or in case of a dropdown value you will receive the value's label instead of the plain value. In some cases this might be a useful utility, but in most cases you will (and should) probably take care of formatting yourself. Formatting is a functionality of _WPDLib_, and you can find more information about it in the [Field Types reference of _WPDLib_](https://github.com/felixarntz/wpdlib/wiki/Field-Types).

### Example:

Let's say, you registered a tab with the slug 'my_theme_options' and some sections and fields inside it. Then you could retrieve all those options like so:
```php
$options = wpod_get_options( 'my_theme_options' );
```
If you use this code in a theme or some other plugin where you are not sure that the _Options Definitely_ plugin will be installed and active forever, you should secure the function call to prevent fatal errors like so:
```php
$options = function_exists( 'wpod_get_options' ) ? wpod_get_options( 'my_theme_options' ) : get_option( 'my_theme_options', array() );
```

## `wpod_get_option( $tab_slug, $field_slug, $formatted = false )`

* **Parameters:**
    * `$tab_slug` _(required)_: _string_ (slug of the tab where the option belongs to)
    * `$field_slug` _(required)_: _string_ (slug of the field you would like to retrieve the option for)
    * `$formatted` _(optional)_: _boolean_ (whether to format the value for outputting it, default is _false_)
* **Return Value:** _mixed_ (the option value for the field slug)

This method allows you to retrieve a single setting for a field. Since all field settings of a single tab are stored in a single array, you need to specify the tab slug the field belongs to as well. The function basically works like if you called `get_option()` to retrieve the array of settings and then extracted the field's option value out of it. When you're working with a single option, it's a lot quicker to use this function instead of handling the array manually. Like `wpod_get_options()`, it supports a `$formatted` parameter which controls whether the setting value you should be pre-formatted ready to print it out to the user. As written above, use this feature with caution - in most cases you should take care of formatting option values yourself.

### Example:

Let's say, you registered a tab with the slug 'my_theme_options' and it contains a field with the slug 'page_background_color'. Then you could retrieve the option value like so:
```php
$background_color = wpod_get_option( 'my_theme_options', 'page_background_color' );
```
If you use this code in a theme or some other plugin where you are not sure that the _Options Definitely_ plugin will be installed and active forever, you should secure the function call to prevent fatal errors like so:
```php
if ( function_exists( 'wpod_get_option' ) ) {
    $option = wpod_get_option( 'my_theme_options', 'page_background_color' );
} else {
    $options = get_option( 'my_theme_options', array() );
    if ( isset( $options['page_background_color'] ) ) {
        $option = $options['page_background_color'];
    } else {
        $option = '#000000'; // some default value
    }
}
```