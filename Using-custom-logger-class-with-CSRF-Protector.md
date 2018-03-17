#### New parameter in `init` method
The `csrfProtector::init` method now accepts an additional optional parameter `$logger`

```php
public static function init($length = null, $action = null, $logger = null) {
```

This is supposed to be an object of a class that implements the [LoggerInterface](https://github.com/mebjas/CSRF-Protector-PHP/blob/master/libs/csrf/LoggerInterface.php) interface.

```php
interface LoggerInterface {
    public function log($message, $context = array());
}
```

In case the parameter is not provided - the default file based logger - [csrfpDefaultLogger](https://github.com/mebjas/CSRF-Protector-PHP/blob/master/libs/csrf/csrfpDefaultLogger.php) is used; 

### Using a custom logger which let's say send data to some slack channel
```php
class CustomLogger implements LoggerInterface {
    public function log($message, $context = array()) {
        //// send the message to the slack channel :D
    }
}

//// Initialize the library with this logger
csrfProtector::init(null, null, new CustomLogger());
```
