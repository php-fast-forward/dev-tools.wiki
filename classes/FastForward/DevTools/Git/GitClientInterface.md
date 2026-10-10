
Provides semantic Git operations for repository-aware services.

***

* Full name: `\FastForward\DevTools\Git\GitClientInterface`

## Methods

### getConfig

Returns a Git config value for the selected repository.

```php
public getConfig(string $key, ?string $workingDirectory = null): string
```

**Parameters:**

| Parameter           | Type        | Description |
|---------------------|-------------|-------------|
| `$key`              | **string**  |             |
| `$workingDirectory` | **?string** |             |

***

### show

Returns the file contents shown from a specific Git reference.

```php
public show(string $reference, string $path, ?string $workingDirectory = null): string
```

**Parameters:**

| Parameter           | Type        | Description |
|---------------------|-------------|-------------|
| `$reference`        | **string**  |             |
| `$path`             | **string**  |             |
| `$workingDirectory` | **?string** |             |

***
