
Executes semantic Git operations using the local Git binary.

***

* Full name: `\FastForward\DevTools\Git\GitClient`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Git\GitClientInterface`](./GitClientInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Process\ProcessBuilderInterface $processBuilder, \FastForward\DevTools\Process\ProcessQueueInterface $processQueue): mixed
```

**Parameters:**

| Parameter         | Type                                                      | Description |
|-------------------|-----------------------------------------------------------|-------------|
| `$processBuilder` | **\FastForward\DevTools\Process\ProcessBuilderInterface** |             |
| `$processQueue`   | **\FastForward\DevTools\Process\ProcessQueueInterface**   |             |

***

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
