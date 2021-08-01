## buildArray()
The buildArray function registers new api endpoints. addTheActions registers defined endpoints with buildArray.
```php
buildArray(string $namespace, string $route, array $args)
```
### Parameters

<ul>
    <li><b>namespace</b> <i>(string) (Required)</i> </li>
    <li><b>route</b> <i>(string) (Required)</i> </li>
    <li><b>args</b> <i>(array) (Required)</i> Array of <a href="https://developer.wordpress.org/reference/functions/register_rest_route/" target="_new">options</a> for the endpoint.</li>
</ul>

### Example
```php
endpoints()->buildArray('iroh', '/iroh-route', [
    'methods'             => 'POST',
    'callback'            => 'iroh_example_function',
    'permission_callback' => '__return_true',
])->buildArray('iroh', '/iroh-route-1', [
    'methods'             => 'GET',
    'callback'            => 'iroh_example_function',
    'permission_callback' => '__return_true',
])->addTheActions();

function iroh_example_function()
{
    return wp_send_json('iroh', 200);
}

```