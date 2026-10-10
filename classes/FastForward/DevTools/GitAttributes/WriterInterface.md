
Defines the contract for writing .gitattributes files to persistent storage.

Implementations MUST write the provided content to the target path, SHOULD
normalize attribute-column alignment for deterministic output, and SHALL
ensure the resulting file ends with a trailing line feed.

***

* Full name: `\FastForward\DevTools\GitAttributes\WriterInterface`

## Methods

### render

Renders normalized .gitattributes content without persisting it.

```php
public render(string $content): string
```

**Parameters:**

| Parameter  | Type       | Description                                    |
|------------|------------|------------------------------------------------|
| `$content` | **string** | the merged .gitattributes content to normalize |

**Return Value:**

the normalized file content

***

### write

Writes the .gitattributes content to the specified filesystem path.

```php
public write(string $gitattributesPath, string $content): void
```

**Parameters:**

| Parameter            | Type       | Description                                     |
|----------------------|------------|-------------------------------------------------|
| `$gitattributesPath` | **string** | The filesystem path to the .gitattributes file. |
| `$content`           | **string** | The merged .gitattributes content to persist.   |

***
