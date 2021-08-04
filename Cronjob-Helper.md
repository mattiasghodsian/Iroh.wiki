## add()
The add function simplifies registering a cronjob (chaining is also possible).
```php
add(array $args)
```
### Parameters

<ul>
    <li>
        <b>$args</b> <i>(array) (Required)</i>
        <ul>
            <li><b>hook</b> <i>(string) (Required)</i> </li>
            <li><b>args</b> <i>(array) (Required)</i> </li>
            <li><b>timestamp</b> <i>(integer) (Required)</i> </li>
            <li><b>recurrence</b> <i>(string) (Required)</i> </li>
            <li><b>wp_error</b> <i>(boolean) (Required)</i> </li>
        </ul>
    </li>
</ul>

### Example
```php
cronjob()->add([
    'hook'       => 'test_cron',
    'args'       => [],
    'timestamp'  => time(),
    'recurrence' => 'iroh_every_thirty_min',
    'wp_error'   => false,
]);
```

## add_recurrence()
The add_recurrence function helps you write a new interval for any cron task (chaining is also possible).
```php
add_recurrence(array $args)
```

### Parameters

<ul>
    <li>
        <b>$arg</b> <i>(array) (Required)</i>
        <ul>
            <li><b>key</b> <i>(string) (Required)</i> </li>
            <li><b>interval</b> <i>(integer) (Required)</i> </li>
            <li><b>display</b> <i>(string) (Required)</i> </li>
        </ul>
    </li>
</ul>

### Example
```php
cronjob()->add_recurrence([
    'key'      => 'iroh_every_thirty_min',
    'interval' => 1800,
    'display'  => __('Every 30 Minutes', APP_DOMAIN),
]);
```
## registry()
The registry function returns an array of registerd tasks and schedules.
```php
registry()
```
### Parameters

<ul>
    <li>
        None
    </li>
</ul>

### Example
```php
dump( cronjob()->registry() );
```
