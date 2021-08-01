## data_get()
The data_get function retrieves a value from a nested array or object using "dot" notation.
```php
data_get($target, $key, $default)
```
### Parameters

<ul>
    <li><b>target</b> <i>(array/object) (Required)</i> </li>
    <li><b>key</b> <i>(string) (Required)</i> </li>
    <li><b>default</b> <i>(string) (Optional)</i> </li>
</ul>

### Example
```php
$data = [
    'name' => 'John Doe',
    'age'  => 30,
    'kids' => [
        [
            'name' => [
                'firstname' => 'Iroh',
                'lastname'  => 'Git',
            ],
            'age'  => 12,
        ],
        [
            'name' => [
                'firstname' => 'Git',
                'lastname'  => 'hub',
            ],
            'age'  => 22,
        ],
    ],
];

$first_kid = arr()->data_get(
    $data
    'kids.0.name'
);
```