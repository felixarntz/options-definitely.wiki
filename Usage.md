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

## Components in _Options Definitely_

Each component consists of a slug (array key) and an array of properties (the array value to the slug). Every type of component has a different set of supported properties. You can find a detailed reference of all the components and their properties in the menu of this Wiki.

Components can be nested (i.e. a component can be a child of another component). There is a predefined component hierarchy though, so not every component can be a child or parent of any other. The component hierarchy of _Options Definitely_ is the following:

* Menu
    * Screen
        * Tab
            * Section
                * Field

This means that, for example, the components you put at the top level of your components array must always be components of type 'Menu'. To nest a component into another one, you have to include an additional array key in the parent's properties array which is a plural string that refers to the type of the component you're adding. For example, if you want to include one or more Section components in a Tab component, you need to add an array with the key 'sections' in the tab's properties and put all the sections inside it. But now, enough for the talking - examples probably show you more than the most eloquently written documentation can.

## Examples

# Basic Example

