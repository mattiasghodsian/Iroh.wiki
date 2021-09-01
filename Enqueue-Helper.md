## add()
The add function simplifies adding scripts to the front-end or wp-admin (chaining is also possible).
```php
add(array $args, boolean $admin)
```
### Parameters

<ul>
    <li>
        <b>$arg</b> <i>(array) (Required)</i>
        <ul>
            <li><b>name</b> <i>(string) (Required)</i> </li>
            <li><b>path</b> <i>(string) (Required)</i> </li>
            <li><b>version</b> <i>(string) (Required)</i> </li>
        </ul>
    </li>
    <li>
        <b>$admin</b> <i>(boolean) (Optional)</i> Set true for admin enqueue 
    </li>
</ul>

### Example
```php
enqueue()->add([
    'name'      => 'iroh', 
    'path'      => IROH_URI . 'assets/app.css',
    'version'   => '1.0.0'
]);
```

## add_rewrite()
The add_rewrite function helps you rewrite the path for an existing enqueue (chaining is also possible).
```php
add_rewrite(array $args)
```

### Parameters

<ul>
    <li>
        <b>$arg</b> <i>(array) (Required)</i>
        <ul>
            <li><b>slug</b> <i>(string) (Required)</i> </li>
            <li><b>pattern</b> <i>(string) (Required)</i> </li>
            <li><b>replacement</b> <i>(string) (Required)</i> </li>
            <li><b>style</b> <i>(boolean) (Required)</i> Set false to tarket .js source</li>
        </ul>
    </li>
</ul>

### Example
```php
enqueue()->add_rewrite([
    'slug'          => 'concatemoji',
    'pattern'       => '/wp(((?!include).)*)include/is',
    'replacement'   => 'app',
    'style'         => false,
]);
```

## disable_emojis()
Disables emoji's on the whole.

### Example
```php
disable_emojis();
```
## localize()
Localize a script.
```php
localize(array $args, boolean $admin)
```
### Parameters

<ul>
    <li>
        <b>$arg</b> <i>(array) (Required)</i>
        <ul>
            <li><b>handle</b> <i>(string) (Required)</i> Attached script to handle the data.</li>
            <li><b>name</b> <i>(string) (Required)</i> </li>
            <li><b>args</b> <i>(array) (Required)</i> </li>
        </ul>
    </li>
    <li>
        <b>$admin</b> <i>(boolean) (Optional)</i> Set true for admin enqueue 
    </li>
</ul>

### Example
```php
enqueue()->localize([
    'handle'    => 'app',
    'name'      => APP_DOMAIN,
    'args'      => [
        'baseURL' => site_url(),
    ],
]);
```