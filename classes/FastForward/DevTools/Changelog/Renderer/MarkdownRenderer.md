
Renders Keep a Changelog markdown in a deterministic package-friendly format.

***

* Full name: `\FastForward\DevTools\Changelog\Renderer\MarkdownRenderer`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Changelog\Renderer\MarkdownRendererInterface`](./MarkdownRendererInterface)
* This class is a **Final class**

## Methods

### render

Renders the full changelog markdown content.

```php
public render(\FastForward\DevTools\Changelog\Document\ChangelogDocument $document, ?string $repositoryUrl = null): string
```

**Parameters:**

| Parameter        | Type                                                           | Description |
|------------------|----------------------------------------------------------------|-------------|
| `$document`      | **\FastForward\DevTools\Changelog\Document\ChangelogDocument** |             |
| `$repositoryUrl` | **?string**                                                    |             |

***

### renderReleaseBody

Renders only the body content of one released version.

```php
public renderReleaseBody(\FastForward\DevTools\Changelog\Document\ChangelogRelease $release): string
```

**Parameters:**

| Parameter  | Type                                                          | Description |
|------------|---------------------------------------------------------------|-------------|
| `$release` | **\FastForward\DevTools\Changelog\Document\ChangelogRelease** |             |

***
