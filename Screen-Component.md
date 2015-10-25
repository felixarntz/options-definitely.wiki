* **Class:** [`WPOD\Components\Screen`](https://github.com/felixarntz/options-definitely/blob/master/inc/WPOD/Components/Screen.php)
* **Slug must be:** unique among all screen instances
* **Possible parents:** `WPDLib\Components\Menu`
* **Possible children:** `WPOD\Components\Tab`

This component represents a settings screen in the WordPress backend.

## Properties

### `title`

* **Type:** _string_
* **Default:** 'Screen title'
* _(required)_

This defines the heading which is shown at the top of the screen.

### `label`

* **Type:** _string_
* **Default:** 'Screen label'
* _(required)_

This will be the label of the screen used for the submenu item.

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This description will be shown right below the screen title.

### `capability`

* **Type:** _string_
* **Default:** 'manage_options'
* _(optional)_

This string must be a WordPress capability which determines which user roles can access this settings screen.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the screen's submenu item in the parent admin menu. Components with lower positions are displayed before components with higher positions.

### `help`

* **Type:** _array_
* **Default:** _empty array_
* _(optional)_

With this array you can create help information to the screen (with tabs and optionally a sidebar, just like in WordPress Core). The array can contain the following keys:
* `tabs`: an array containing the help tabs' data, where, for each item, the key is the help tab's slug and the value are the help tab's properties as an array; each tab supports the following properties:
    * `title`: a string to use as the title for the help tab
    * `content`: a string containing the output for the help tab
    * `callback`: as an alternative to using `content`, this property can be used to specify a callback function to generate the output for the help tab
* `sidebar`: a string containing the output for the help sidebar (basic HTML is allowed)