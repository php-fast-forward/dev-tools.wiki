
Renders managed changelog domain objects into markdown.

***

* Full name: `\FastForward\DevTools\Changelog\Renderer\MarkdownRendererInterface`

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
