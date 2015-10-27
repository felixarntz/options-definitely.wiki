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
* **Default:** 'Section title'
* _(required)_

This defines the heading which will be displayed at the top of the section.

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This description will be shown right below the section title.

### `callback`

* **Type:** _callable_
* **Default:** _false_
* _(optional)_

This can be a function which is called if the section does not contain any fields. You can use it to create sections with custom content on a settings screen.  Note that this callback is not executed if there are fields in the section. However, if you don't include any fields, this parameter is required.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the section in the tab. Components with lower positions are displayed before components with higher positions.