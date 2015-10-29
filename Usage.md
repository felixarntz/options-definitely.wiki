Although you need to be able to write some PHP code to use _Options Definitely_, setting up settings pages with tabs, sections and fields should be quite straightforward. All you need to know is:

* how to hook into a WordPress action
* how to call a single class function
* how to handle an array

Below you find an introduction on how to use _Options Definitely_. If you are interested in a general, deeper overview of how to use the _Definitely_ plugins, make sure to check out the [_WPDLib_ guide](https://github.com/felixarntz/wpdlib/wiki/Usage).

## Registering components

To register your own UI components using _Options Definitely_, you need to perform the following steps:

* write a new function that accepts a single parameter `$wpod`
```php
function myplugin_register_options( $wpod ) {
    
}
```
* hook the function into the `wpod` action
```php
function myplugin_register_options( $wpod ) {
    
}
add_action( 'wpod', 'myplugin_register_options' );
```
* call the `add_components()` method of the `$wpod` object, providing an array with all the nested components as the first parameter and a scope referring to your plugin/theme as the second parameter
```php
function myplugin_register_options( $wpod ) {
    $wpod->add_components( array(
        // components go in here
    ), 'myplugin' );
}
add_action( 'wpod', 'myplugin_register_options' );
```

**Important:** Never place the code to register components into a function which is executed on a specific hook. The 'wpod' action is run very early (on the 'after_setup_theme' action with a low priority) to ensure the data is available as soon as possible. By hooking it into 'after_setup_theme', it still allows both plugin and theme developers to use the hook.

## Components in _Options Definitely_

Each component consists of a slug (array key) and an array of properties (the array value to the slug). Every type of component has a different set of supported properties. You can find a detailed reference of all the components and their properties in the menu of this Wiki.

Components can be nested (i.e. a component can be a child of another component). There is a predefined component hierarchy though, so not every component can be a child or parent of any other. The component hierarchy of _Options Definitely_ is the following:

* Menu
    * Screen
        * Tab
            * Section
                * Field

This means that, for example, the components you put at the top level of your components array must always be components of type 'Menu'. To nest a component into another one, you have to include an additional array key in the parent's properties array which is a plural string that refers to the type of the component you're adding. For example, if you want to include one or more Section components in a Tab component, you need to add an array with the key 'sections' in the tab's properties and put all the sections inside it. But now, enough for the talking - examples probably show you more than the most eloquently written documentation can.

## Example

The following code will create a new admin menu which contains one screen. That screen only contains a single tab (since it's just one tab, there won't be a tabbed navigation visible), the tab contains one section and this section contains two fields, a dropdown ('select') field and a colorpicker ('color') field.

```php
function myplugin_add_design_options( $wpod ) {
    $wpod->add_components( array(
        // this is your menu
        'myplugin_menu'           => array(
            'label'                   => __( 'My Plugin Menu', 'myplugin' ),
            'icon'                    => plugin_dir_url( __FILE__ ) . '/assets/menu-icon.png',
            'position'                => 26.555,
            // all screens that should belong to that menu go into the following array
            'screens'                 => array(
                // this is a screen, accessible as a submenu item in the menu
                'myplugin_design_screen'  => array(
                    'title'                   => __( 'Design Settings', 'myplugin' ),
                    'label'                   => __( 'Design Settings', 'myplugin' ),
                    'description'             => __( 'This screen will allow you to define the plugin design.', 'myplugin' ),
                    // all tabs that should belong to that screen go into the following array
                    'tabs'                    => array(
                        // this is a tab on the screen (the slug of a tab is, at the same time, the name of the option you can retrieve)
                        'myplugin_design_options' => array(
                            'title'                   => __( 'General', 'myplugin' ),
                            'mode'                    => 'draggable',
                            // all sections that should belong to that tab go into the following array
                            'sections'                => array(
                                // this is a section display in the tab
                                'design_colors'           => array(
                                    'title'                   => __( 'Colors', 'myplugin' ),
                                    'description'             => __( 'Choose some colors for the plugin.', 'myplugin' ),
                                    // all fields that should belong to that section go into the following array
                                    'fields'                  => array(
                                        // this is a field in the section
                                        'color_set'               => array(
                                            'title'                   => __( 'Color Set', 'myplugin' ),
                                            'type'                    => 'select',
                                            'options'                 => array(
                                                'turquoise'               => __( 'Turquoise', 'myplugin' ),
                                                'magenta'                 => __( 'Magenta', 'myplugin' ),
                                                'midnightblue'            => __( 'Midnight Blue', 'myplugin' ),
                                                'orange'                  => __( 'Orange', 'myplugin' ),
                                            ),
                                        ),
                                        // this is another field in the section
                                        'background_color'        => array(
                                            'title'                   => __( 'Background Color', 'myplugin' ),
                                            'type'                    => 'color',
                                            'default'                 => '#eeeeee',
                                        ),
                                    ),
                                ),
                            ),
                        ),
                    ),
                ),
            ),
        ),
    ), 'myplugin' );
}
add_action( 'wpod', 'myplugin_add_design_options' );
```

This should give you an understanding of how you can use _Options Definitely_ to create UI elements for your options.

By the way, you can also add components to already existing components, simply by using the slug of an existing component. If you do so, your new nested components will be added to the original component as well. Moreover, WordPress Core elements are often detected automatically (even though WordPress Core obviously does not use components like _Options Definitely_ does). An example? In the above code, change the slug of the menu to a slug of a WordPress Core menu, for example 'theme'. No longer will your settings screen appear in a custom menu, but as a submenu in the WordPress Core 'Appearance' menu. Note that you may remove the three menu properties 'label', 'icon' and 'position' now (since you only need those when actually setting up a new menu component).

## Retrieving options

All settings in _Options Definitely_ are stored in arrays (tab-wide) of multiple settings. Those arrays are then stored as an option in WordPress. You can simply use the WordPress Core function `get_option()` to retrieve those settings or you could use the two utility functions _Options Definitely_ provides. For example, let's say you used the above code in your plugin. Then you could call `wpod_get_options( 'myplugin_design_options' )` to retrieve an array containing the keys 'color_set' and 'background_color', alongside with their current values. You can also access a specific setting directly, for example you could call `wpod_get_option( 'myplugin_design_options', 'background_color' )` to only retrieve the value of the 'background_color' field. You find more details about these functions in the function reference of this Wiki.