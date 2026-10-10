
Checks the existence of files and directories in a given base path.

This class determines which candidate paths from the canonical list
actually exist in the target repository, enabling selective export-ignore rules.

***

* Full name: `\FastForward\DevTools\GitAttributes\ExistenceChecker`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\GitAttributes\ExistenceCheckerInterface`](./ExistenceCheckerInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Filesystem\FilesystemInterface $filesystem = new \FastForward\DevTools\Filesystem\Filesystem()): mixed
```

**Parameters:**

| Parameter     | Type                                                     | Description |
|---------------|----------------------------------------------------------|-------------|
| `$filesystem` | **\FastForward\DevTools\Filesystem\FilesystemInterface** |             |

***

### exists

Checks if a path exists as a file or directory.

```php
public exists(string $basePath, string $path): bool
```

**Parameters:**

| Parameter   | Type       | Description                                               |
|-------------|------------|-----------------------------------------------------------|
| `$basePath` | **string** | the repository base path used to resolve the candidate    |
| `$path`     | **string** | The path to check (e.g., "/.github/" or "/.editorconfig") |

**Return Value:**

True if the path exists as a file or directory

***

### filterExisting

Filters a list of paths to only those that exist.

```php
public filterExisting(string $basePath, list<string> $paths): list<string>
```

**Parameters:**

| Parameter   | Type             | Description                                             |
|-------------|------------------|---------------------------------------------------------|
| `$basePath` | **string**       | the repository base path used to resolve the candidates |
| `$paths`    | **list<string>** | The paths to filter                                     |

**Return Value:**

Only the paths that exist

***

### isDirectory

Checks if a path is a directory.

```php
public isDirectory(string $basePath, string $path): bool
```

**Parameters:**

| Parameter   | Type       | Description                                            |
|-------------|------------|--------------------------------------------------------|
| `$basePath` | **string** | the repository base path used to resolve the candidate |
| `$path`     | **string** | The path to check (e.g., "/.github/")                  |

**Return Value:**

True if the path exists and is a directory

***

### isFile

Checks if a path is a file.

```php
public isFile(string $basePath, string $path): bool
```

**Parameters:**

| Parameter   | Type       | Description                                            |
|-------------|------------|--------------------------------------------------------|
| `$basePath` | **string** | the repository base path used to resolve the candidate |
| `$path`     | **string** | The path to check (e.g., "/.editorconfig")             |

**Return Value:**

True if the path exists and is a file

***
