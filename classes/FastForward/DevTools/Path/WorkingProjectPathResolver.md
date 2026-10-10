
Provides canonical repository-root paths that are not part of the managed workspace.

***

* Full name: `\FastForward\DevTools\Path\WorkingProjectPathResolver`
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Constants

| Constant                       | Visibility | Type  | Value                                                                                                                           |
|--------------------------------|------------|-------|---------------------------------------------------------------------------------------------------------------------------------|
| `TOOLING_EXCLUDED_DIRECTORIES` | public     | array | ['.dev-tools', 'backup', 'cache', 'public', 'resources', 'tmp', 'vendor', '*/vendor', '*/vendor/*', '**/vendor', '**/vendor/*'] |

## Methods

### getProjectPath

Returns the current working project directory or a path under it.

```php
public static getProjectPath(string $path = ''): string
```

* This method is **static**.
**Parameters:**

| Parameter | Type       | Description                                                         |
|-----------|------------|---------------------------------------------------------------------|
| `$path`   | **string** | the optional relative segment to append under the project directory |

***

### getToolingExcludedDirectories

Returns the project directories that static-analysis and coding-style tooling SHOULD skip.

```php
public static getToolingExcludedDirectories(string $baseDir = '', \FastForward\DevTools\Environment\EnvironmentInterface|null $environment = null): list<string>
```

* This method is **static**.
**Parameters:**

| Parameter      | Type                                                             | Description                                                               |
|----------------|------------------------------------------------------------------|---------------------------------------------------------------------------|
| `$baseDir`     | **string**                                                       | the optional repository base directory used to materialize absolute paths |
| `$environment` | **\FastForward\DevTools\Environment\EnvironmentInterface\|null** | explicit environment reader used to resolve FAST_FORWARD_WORKSPACE_DIR    |

***

### getToolingSourcePaths

Returns PHP source files that tooling SHOULD inspect without traversing generated directories.

```php
public static getToolingSourcePaths(string $baseDir = '', \FastForward\DevTools\Environment\EnvironmentInterface|null $environment = null): list<string>
```

* This method is **static**.
**Parameters:**

| Parameter      | Type                                                             | Description                                                               |
|----------------|------------------------------------------------------------------|---------------------------------------------------------------------------|
| `$baseDir`     | **string**                                                       | the optional repository base directory used to materialize absolute paths |
| `$environment` | **\FastForward\DevTools\Environment\EnvironmentInterface\|null** | explicit environment reader used to resolve FAST_FORWARD_WORKSPACE_DIR    |

***
