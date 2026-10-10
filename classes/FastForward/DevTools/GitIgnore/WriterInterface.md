
Defines the contract for writing .gitignore representations to persistent storage.

Implementations MUST persist the entries exposed by a GitIgnoreInterface
instance to its associated path. Implementations SHALL preserve the semantic
ordering of entries provided by the input object and SHOULD write content in a
format compatible with standard .gitignore files.

***

* Full name: `\FastForward\DevTools\GitIgnore\WriterInterface`

## Methods

### render

Renders the GitIgnore content without persisting it.

```php
public render(\FastForward\DevTools\GitIgnore\GitIgnoreInterface $gitignore): string
```

**Parameters:**

| Parameter    | Type                                                   | Description                             |
|--------------|--------------------------------------------------------|-----------------------------------------|
| `$gitignore` | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | the .gitignore representation to render |

**Return Value:**

the normalized .gitignore file content

***

### write

Writes the GitIgnore content to its associated filesystem path.

```php
public write(\FastForward\DevTools\GitIgnore\GitIgnoreInterface $gitignore): void
```

The provided GitIgnoreInterface instance MUST contain the target path and
the entries to be written. Implementations SHALL persist that content to
the associated location represented by the given object.

**Parameters:**

| Parameter    | Type                                                   | Description                                                   |
|--------------|--------------------------------------------------------|---------------------------------------------------------------|
| `$gitignore` | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | The .gitignore representation to
write to persistent storage. |

***
