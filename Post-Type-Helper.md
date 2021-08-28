posttype()->add('Iroh', [], []);
posttype()->addTaxonomy('test', [], [], 'Iroh');


## add()
Add new custom post type
```php
add(string $name, array $labels, array $args)
```
### Parameters

<ul>
    <li><b>$name</b> <i>(string) (Required)</i> </li>
    <li><b>$labels</b> <i>(array) (optional)</i> </li>
    <li><b>$args</b> <i>(array) (optional)</i> list of arguments can be found <a href="https://developer.wordpress.org/reference/functions/register_post_type/" target="_new">here</a></li>
</ul>

### Example
```php
posttype()->add(
    'Iroh', 
    [], 
    [],
);
```

posttype()->add('Iroh', [], []);
posttype()->addTaxonomy('test', [], [], 'Iroh');


## addTaxonomy()
Add new taxonomy
```php
addTaxonomy(string $taxonomyName, array $labels, array $args, string $postTypeName)
```
### Parameters

<ul>
    <li><b>$taxonomyName</b> <i>(string) (Required)</i> </li>
    <li><b>$labels</b> <i>(array) (optional)</i> </li>
    <li><b>$args</b> <i>(array) (optional)</i> list of arguments can be found <a href="https://developer.wordpress.org/reference/functions/register_taxonomy/" target="_new">here</a></li>
    <li><b>$postTypeName</b> <i>(array) (Required)</i> </li>
</ul>

### Example
```php
posttype()->addTaxonomy(
    'Pai Sho', 
    [], 
    [], 
    'Iroh'
);
```