
Checks PHP runtime extension availability through PHP's native runtime.

***

* Full name: `\FastForward\DevTools\Php\Extension`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Php\ExtensionInterface`](./ExtensionInterface)
* This class is a **Final class**

## Methods

### isLoaded

Determines whether a PHP extension is loaded in the current runtime.

```php
public isLoaded(string $name): bool
```

**Parameters:**

| Parameter | Type       | Description        |
|-----------|------------|--------------------|
| `$name`   | **string** | the extension name |

**Return Value:**

true when the extension is loaded

***
