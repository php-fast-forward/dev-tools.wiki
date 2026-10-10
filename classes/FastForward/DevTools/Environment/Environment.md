
Reads environment variables through PHP's native runtime.

***

* Full name: `\FastForward\DevTools\Environment\Environment`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Environment\EnvironmentInterface`](./EnvironmentInterface)
* This class is a **Final class**

## Methods

### get

Reads an environment variable or the current environment map.

```php
public get(string|null $name = null, string|null $default = null): array<string,string>|string|null
```

**Parameters:**

| Parameter  | Type             | Description                                                                |
|------------|------------------|----------------------------------------------------------------------------|
| `$name`    | **string\|null** | the environment variable name, or null to read the current environment map |
| `$default` | **string\|null** | the value returned when the named variable is not defined                  |

**Return Value:**

the environment map, variable value, or default fallback

***
