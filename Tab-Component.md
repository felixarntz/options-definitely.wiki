* **Class:** [`WPOD\Components\Tab`](https://github.com/felixarntz/options-definitely/blob/master/inc/WPOD/Components/Tab.php)
* **Slug must be:** unique among all tab instances
* **Possible parents:** `WPOD\Components\Screen`
* **Possible children:** `WPOD\Components\Section`

This component represents a tab within a settings screen in the WordPress backend. The slug of a tab is, at the same time, the name of the options array where its settings are stored in (to be used in `wpod_get_options()`). Note that a tabbed navigation will only be visible if the screen contains multiple tabs.

## Properties

### `title`

* **Type:** _string_
* **Default:** 'Tab title'
* _(required)_

This defines the heading which is shown at the top of the tab or in the tabbed navigation.

### `description`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This description will be shown right below the tab title or the tabbed navigation if the tab is active.

### `capability`

* **Type:** _string_
* **Default:** 'manage_options'
* _(optional)_

This string must be a WordPress capability which determines which user roles can access this tab.

### `mode`

* **Type:** _string_
* **Default:** 'default'
* _(optional)_

A tab in an _Options Definitely_ screen can have different appearance modes. If this value is set to 'default', the content of the tabs will look like a standard WordPress screen. You might also set it to 'draggable': this will render the sections inside the tab as WordPress metaboxes that can be moved around and toggled, just like in the admin dashboard for example.

### `callback`

* **Type:** _callable_
* **Default:** _false_
* _(optional)_

This can be a function which is called if the tab does not contain any sections. It might be useful if you need to have a tab with special content on your settings screen. Note that this callback is not executed if there are sections in the tab. However, if you don't include any sections, this parameter is required.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the tab in the tabbed navigation. Components with lower positions are displayed before components with higher positions.