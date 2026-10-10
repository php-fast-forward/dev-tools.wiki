
Reads process environment variables without binding callers to Composer APIs.

***

* Full name: `\FastForward\DevTools\Environment\EnvironmentInterface`

## Methods

### get

Reads an environment variable or, when no name is provided, the current environment map.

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
