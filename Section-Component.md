* **Class:** [`WPOD\Components\Section`](https://github.com/felixarntz/options-definitely/blob/master/inc/WPOD/Components/Section.php)
* **Slug must be:** unique among all section instances within the same tab
* **Possible parents:** `WPOD\Components\Tab`
* **Possible children:** `WPOD\Components\Field`

This component represents a settings section within a tab in the WordPress backend. A section's purpose is to group fields which appear on a single tab. By default, it will be rendered just like a default settings section in WordPress, however, if the parent tab's mode is set to 'draggable', it will be rendered as a metabox.

## Properties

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