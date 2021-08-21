## add()
The add function registers an array of acf blocks.
```php
add(array $args)
```
### Parameters

<ul>
    <li> $args (array) (Required) Accepts all ACF Block <a href="https://www.advancedcustomfields.com/resources/acf_register_block_type/" target="_new">parameters</a>.
        <ul>
            <li><b>name</b> <i>(string) (Requierd)</i></li>
            <li><b>title</b> <i>(string) (Requierd)</i></li>
            <li><b>description</b> <i>(string) (Optional)</i></li>
            <li><b>render_callback</b> <i>(string) (Optional)</i> Default: Calls to the private render() function and looks for <code>block-{$name}.php</code> in <code>/templates/parts/acf-blocks/</code>.</li>
        </ul>
    </li>
</ul>

### Example
```php
$arr = [
    [
        'name'        => 'example',
        'title'       => __('Example', 'iroh'),
        'description' => __('Example description', 'iroh'),
        'mode'        => 'edit',
    ],
];
acfblock()->add($arr);
```