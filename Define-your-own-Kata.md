# Procedure

## Using injection

To inject your custom Kata, you need to edit the `phpkata` file at the root of your filesystem. (Until [configuration](https://github.com/phpkata/phpkata/issues/15) is fixed).

```php
$runner->registerKata(new YourCustomKata()); // Needs to implement the Kata interface
```

## Using configuration

Not implemented yet, see https://github.com/phpkata/phpkata/issues/15