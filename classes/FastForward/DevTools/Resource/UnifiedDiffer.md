
Generates unified diffs using the default Sebastian diff output builder.

***

* Full name: `\FastForward\DevTools\Resource\UnifiedDiffer`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Resource\DifferInterface`](./DifferInterface)
* This class is a **Final class**

## Methods

### __construct

Creates a new unified differ.

```php
public __construct(\SebastianBergmann\Diff\Differ $differ): mixed
```

**Parameters:**

| Parameter | Type                               | Description                     |
|-----------|------------------------------------|---------------------------------|
| `$differ` | **\SebastianBergmann\Diff\Differ** | the underlying Sebastian differ |

***

### diff

Generates a unified diff between current and updated content.

```php
public diff(string $currentContent, string $updatedContent): string
```

**Parameters:**

| Parameter         | Type       | Description         |
|-------------------|------------|---------------------|
| `$currentContent` | **string** | the current content |
| `$updatedContent` | **string** | the updated content |

**Return Value:**

the unified diff

***
