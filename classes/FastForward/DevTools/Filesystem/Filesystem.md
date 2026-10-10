
Concrete implementation of the standard filesystem interface.

This class wraps over the Symfony Filesystem component, automatically
converting provided paths to absolute representations when a base path is supplied or
dynamically inferred from the generic working directory.

***

* Full name: `\FastForward\DevTools\Filesystem\Filesystem`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Filesystem\FilesystemInterface`](./FilesystemInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\Symfony\Component\Filesystem\Filesystem $filesystem = new \Symfony\Component\Filesystem\Filesystem()): mixed
```

**Parameters:**

| Parameter     | Type                                         | Description |
|---------------|----------------------------------------------|-------------|
| `$filesystem` | **\Symfony\Component\Filesystem\Filesystem** |             |

***

### exists

Checks whether a file or directory exists.

```php
public exists(iterable<string>|string $files, string|null $basePath = null): bool
```

**Parameters:**

| Parameter   | Type                         | Description                                  |
|-------------|------------------------------|----------------------------------------------|
| `$files`    | **iterable<string>\|string** | the file(s) or directory(ies) to check       |
| `$basePath` | **string\|null**             | the base path used to resolve relative paths |

**Return Value:**

true if the path exists, false otherwise

***

### readFile

Reads the entire content of a file.

```php
public readFile(string $filename, string|null $path = null): string
```

**Parameters:**

| Parameter   | Type             | Description                                            |
|-------------|------------------|--------------------------------------------------------|
| `$filename` | **string**       | the target filename to read                            |
| `$path`     | **string\|null** | the optional base path to resolve the filename against |

**Return Value:**

the content of the file

***

### dumpFile

Writes content to a file, overriding it if it already exists.

```php
public dumpFile(string $filename, mixed $content, string|null $path = null): void
```

**Parameters:**

| Parameter   | Type             | Description                                            |
|-------------|------------------|--------------------------------------------------------|
| `$filename` | **string**       | the filename to write to                               |
| `$content`  | **mixed**        | the content to write                                   |
| `$path`     | **string\|null** | the optional base path to resolve the filename against |

***

### copy

Copies a file to a target path.

```php
public copy(string $originFile, string $targetFile, bool $overwriteNewerFiles = false): void
```

**Parameters:**

| Parameter              | Type       | Description                                   |
|------------------------|------------|-----------------------------------------------|
| `$originFile`          | **string** | the source file path to copy                  |
| `$targetFile`          | **string** | the target file path to create                |
| `$overwriteNewerFiles` | **bool**   | whether newer target files MAY be overwritten |

***

### chmod

Changes the permission mode for one or more files.

```php
public chmod(iterable<string>|string $files, int $mode, int $umask = 00, bool $recursive = false): void
```

**Parameters:**

| Parameter    | Type                         | Description                                       |
|--------------|------------------------------|---------------------------------------------------|
| `$files`     | **iterable<string>\|string** | the target file paths                             |
| `$mode`      | **int**                      | the permission mode to apply                      |
| `$umask`     | **int**                      | the umask to apply                                |
| `$recursive` | **bool**                     | whether permissions SHOULD be applied recursively |

***

### remove

Removes files, symbolic links, or directories.

```php
public remove(iterable<string>|string $files): void
```

**Parameters:**

| Parameter | Type                         | Description                                       |
|-----------|------------------------------|---------------------------------------------------|
| `$files`  | **iterable<string>\|string** | the file(s), link(s), or directory(ies) to remove |

***

### symlink

Creates a symbolic link.

```php
public symlink(string $originDir, string $targetDir, bool $copyOnWindows = false): void
```

**Parameters:**

| Parameter        | Type       | Description                                                       |
|------------------|------------|-------------------------------------------------------------------|
| `$originDir`     | **string** | the origin path the link MUST point to                            |
| `$targetDir`     | **string** | the link path to create                                           |
| `$copyOnWindows` | **bool**   | whether directories SHOULD be copied on Windows instead of linked |

***

### readlink

Reads a symbolic link target.

```php
public readlink(string $path, bool $canonicalize = false): string|null
```

**Parameters:**

| Parameter       | Type       | Description                                       |
|-----------------|------------|---------------------------------------------------|
| `$path`         | **string** | the symbolic link path                            |
| `$canonicalize` | **bool**   | whether the returned path SHOULD be canonicalized |

**Return Value:**

the link target, or null when the path is not a symbolic link

***

### getAbsolutePath

Resolves a path or iterable of paths into their absolute path representation.

```php
public getAbsolutePath(iterable<string>|string $files, string|null $basePath = null): iterable<string>|string
```

**Parameters:**

| Parameter   | Type                         | Description                                |
|-------------|------------------------------|--------------------------------------------|
| `$files`    | **iterable<string>\|string** | the path(s) to resolve                     |
| `$basePath` | **string\|null**             | the base path for relative path resolution |

**Return Value:**

the resolved absolute path(s)

***

### mkdir

Creates a directory recursively.

```php
public mkdir(iterable<string>|string $dirs, int $mode = 0777): void
```

**Parameters:**

| Parameter | Type                         | Description                             |
|-----------|------------------------------|-----------------------------------------|
| `$dirs`   | **iterable<string>\|string** | the directory path(s) to create         |
| `$mode`   | **int**                      | the permissions mode (defaults to 0777) |

***

### makePathRelative

Computes the relative path from the base path to the target path.

```php
public makePathRelative(string $path, string|null $basePath = null): string
```

**Parameters:**

| Parameter   | Type             | Description                                                 |
|-------------|------------------|-------------------------------------------------------------|
| `$path`     | **string**       | the target absolute or relative path                        |
| `$basePath` | **string\|null** | the origin point; defaults to the current working directory |

**Return Value:**

the computed relative path

***

### getBasename

Returns the trailing name component of a path.

```php
public getBasename(string $path, string $suffix = ''): string
```

**Parameters:**

| Parameter | Type       | Description                                            |
|-----------|------------|--------------------------------------------------------|
| `$path`   | **string** | the path to process                                    |
| `$suffix` | **string** | an optional suffix to strip from the returned basename |

**Return Value:**

the base name of the given path

***

### getDirectory

Returns a parent directory's path.

```php
public getDirectory(string $path, int $levels = 1): string
```

**Parameters:**

| Parameter | Type       | Description                               |
|-----------|------------|-------------------------------------------|
| `$path`   | **string** | the path to evaluate                      |
| `$levels` | **int**    | the number of parent directories to go up |

**Return Value:**

the parent path name

***
