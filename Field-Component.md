* **Class:** [`WPOD\Components\Field`](https://github.com/felixarntz/options-definitely/blob/master/inc/WPOD/Components/Field.php)
* **Slug must be:** unique among all field instances within the same tab
* **Possible parents:** `WPOD\Components\Section`
* **Possible children:** none

This component represents a settings field in the WordPress backend. It takes care of rendering the field as well as validating and storing the setting. The slug of the field will, at the same time, be the name of the option which is stored in the option array (while the parent tab's slug is the name of the array itself). In other words, if you want to retrieve a field's current setting, you should call `wpod_get_option( $tab_slug, $field_slug )`.

## Properties

**Note:** Be aware that, because of the centralized field management, the actual process of rendering, parsing and validating the field happens in a specific field class in _WPDLib_. This field component here instantiates a corresponding field object and calls its methods in the correct places.
For you as a developer, this means that some properties which you can specify here, are dependent on the field type (the `type` property) and not documented here. You find a detailed overview of the different field properties in the [Field Types reference of _WPDLib_](https://github.com/felixarntz/wpdlib/wiki/Field-Types).

### `title`

* **Type:** _string_
* **Default:** 'Field title'
* _(required)_

This defines the name of the field which will be displayed as the field label.

### `type`

* **Type:** _string_
* **Default:** 'text'
* _(required)_

This specifies the type of the field. As described above, depending on that type there are different properties available. The property value must refer to a specific field type. For a list of the available field types and their properties available, please read the [Field Types reference of _WPDLib_](https://github.com/felixarntz/wpdlib/wiki/Field-Types).

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This description will be shown below the field.

### `class`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

One or more CSS classes (as a space-delimited string) that will be applied to the field element.

### `default`

* **Type:** _mixed_
* **Default:** _null_
* _(optional)_

This defines the default value of the field. Depending on the field type, different values are supported. For example, a 'text' input accepts a string while a 'multiselect' accepts an array of valid dropdown values. You don't need to specify a default value though - if you don't do it, the default will be automatically set, depending on the field type.

### `required`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

This property specifies whether the field must be filled with a value. If a required field is left empty by a user, it will display an error message to the user and not save the setting. In case you set a field to being required, you should probably define a non-empty default value as well to ensure that the field always contains something even if it has never been used yet.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the field within its parent section. Components with lower positions are displayed before components with higher positions.