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

## disable_all
Disables emojis, comments, rss, rdf & atom feeds.

### Parameters

<ul>
    <li>None</i>
</ul>

### Example
```php
disable_comments();
```

## disable_emojis
Emojis is an additional request on your site and loads on every single page. This disabled emoji and on less request to on your site.

### Parameters

<ul>
    <li>None</i>
</ul>

### Example
```php
disable_emojis();
```

## disable_feeds
Disables RSS, RDF & Atom feeds and redirects to home page.

### Parameters

<ul>
    <li>None</i>
</ul>

### Example
```php
disable_feeds();
```

## disable_comments
Disables comments on your site and removes comments from wp-admin.

### Parameters

<ul>
    <li>None</i>
</ul>

### Example
```php
disable_comments();
```