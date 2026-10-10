
Represents the minimal Keep a Changelog document structure used by dev-tools.

***

* Full name: `\FastForward\DevTools\Changelog\Document\ChangelogDocument`
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Constants

| Constant             | Visibility | Type   | Value        |
|----------------------|------------|--------|--------------|
| `UNRELEASED_VERSION` | public     | string | 'Unreleased' |

## Methods

### __construct

```php
public __construct(list<\FastForward\DevTools\Changelog\Document\ChangelogRelease> $releases): mixed
```

**Parameters:**

| Parameter   | Type                                                                | Description |
|-------------|---------------------------------------------------------------------|-------------|
| `$releases` | **list<\FastForward\DevTools\Changelog\Document\ChangelogRelease>** |             |

***

### create

Creates a new document with an empty Unreleased section.

```php
public static create(): self
```

* This method is **static**.
***

### getReleases

Returns the release sections in document order.

```php
public getReleases(): list<\FastForward\DevTools\Changelog\Document\ChangelogRelease>
```

***

### getUnreleased

Returns the Unreleased section, creating an empty one when needed.

```php
public getUnreleased(): \FastForward\DevTools\Changelog\Document\ChangelogRelease
```

***

### getRelease

Returns the requested release section when present.

```php
public getRelease(string $version): ?\FastForward\DevTools\Changelog\Document\ChangelogRelease
```

**Parameters:**

| Parameter  | Type       | Description |
|------------|------------|-------------|
| `$version` | **string** |             |

***

### getLatestPublishedRelease

Returns the newest published release section when available.

```php
public getLatestPublishedRelease(): ?\FastForward\DevTools\Changelog\Document\ChangelogRelease
```

***

### withRelease

Returns a copy with the provided release inserted or replaced.

```php
public withRelease(\FastForward\DevTools\Changelog\Document\ChangelogRelease $target): self
```

**Parameters:**

| Parameter | Type                                                          | Description |
|-----------|---------------------------------------------------------------|-------------|
| `$target` | **\FastForward\DevTools\Changelog\Document\ChangelogRelease** |             |

***

### promoteUnreleased

Returns a copy with the unreleased entries promoted into a published release.

```php
public promoteUnreleased(string $version, string $date): self
```

**Parameters:**

| Parameter  | Type       | Description |
|------------|------------|-------------|
| `$version` | **string** |             |
| `$date`    | **string** |             |

***
