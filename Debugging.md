Dreamcoil has its own Debug functions.

You can easily log some text to the debug console.
```php
\Dreamcoil\Debug::add('Some text', LOG_INFO_TEXT);
```
Several types of console logging is supported
```php
LOG_INFO_TEXT => 'Is a normal information statement'
----------------------------------------------------
LOG_WARN_TEXT => 'Used for warning, e.g. database query fails' 
----------------------------------------------------
LOG_ERROR_TEXT => 'Used for exception and error debugging'
``` 
If you want to implement the debug console on your page and/or with HTML use 
```php
//Text output
\Dreamcoil\Debug::get()

//HTML output
\Dreamcoil\Debug::get(true)
```