## main_class
The main_class function returns classes for the **main** HTML tag wrapping the page content. By applying a filter you can alter the classes.

### Parameters

<ul>
    <li>
        <b>$class</b> <i>(string) (Requierd)</i> String of class names
    </li>
</ul>

### Example
```php
add_filter('main_class', function($class){
    $class .= "  my-5";
    return $class;
});
```