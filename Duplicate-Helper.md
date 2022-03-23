## register()
Register post types the Duplicate class should initiate on
```php
register(array $postTypes)
```
### Parameters

<ul>
    <li><b>$postTypes</b> <i>(array) (Required)</i> </li>
</ul>

### Example
```php
post_duplicate()->register([
    'post',
    'page'
]);
```

### Preview in wp-admin
![Duplicate Preview](https://i.imgur.com/Ua1ScBL.png)