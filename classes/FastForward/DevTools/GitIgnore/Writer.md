
Renders and persists normalized .gitignore content.

This writer SHALL transform a GitIgnoreInterface representation into the
textual format expected by a .gitignore file and MUST persist that content to
the target path exposed by the provided object. Implementations MUST write a
trailing line feed to ensure consistent file formatting.

***

* Full name: `\FastForward\DevTools\GitIgnore\Writer`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\GitIgnore\WriterInterface`](./WriterInterface)
* This class is a **Final class**

## Methods

### __construct

Creates a writer with the filesystem dependency used for persistence.

```php
public __construct(\FastForward\DevTools\Filesystem\FilesystemInterface $filesystem): mixed
```

The provided filesystem implementation MUST support writing file contents
to the target path returned by a GitIgnoreInterface instance.

**Parameters:**

| Parameter     | Type                                                     | Description                                                                     |
|---------------|----------------------------------------------------------|---------------------------------------------------------------------------------|
| `$filesystem` | **\FastForward\DevTools\Filesystem\FilesystemInterface** | The filesystem service responsible for
writing the rendered .gitignore content. |

***

### write

Writes the normalized .gitignore entries to the target file path.

```php
public write(\FastForward\DevTools\GitIgnore\GitIgnoreInterface $gitignore): void
```

The implementation SHALL join all entries using a Unix line feed and MUST
append a final trailing line feed to the generated content. The resulting
content MUST be written to the path returned by $gitignore->path().

**Parameters:**

| Parameter    | Type                                                   | Description                                                            |
|--------------|--------------------------------------------------------|------------------------------------------------------------------------|
| `$gitignore` | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | The .gitignore representation whose
path and entries SHALL be written. |

***

### render

Renders the normalized .gitignore content.

```php
public render(\FastForward\DevTools\GitIgnore\GitIgnoreInterface $gitignore): string
```

**Parameters:**

| Parameter    | Type                                                   | Description                            |
|--------------|--------------------------------------------------------|----------------------------------------|
| `$gitignore` | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | the gitignore representation to render |

**Return Value:**

the rendered file content

***
