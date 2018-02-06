# Procedure

## Using injection

To inject your custom Kata, you need to edit the `phpkata` file at the root of your filesystem. (Until [configuration](https://github.com/phpkata/phpkata/issues/15) is fixed).

```php
# In ./phpkata script
$runner->registerKata(new \Full\Path\To\YourCustomKata()); // Needs to implement the Kata interface
```

## Using configuration

Using the configuration file, you may add new kata to be registered.

```
# In config .yml file 
default:
    classes: 
        - \Full\Path\To\YourCustomKata
```
