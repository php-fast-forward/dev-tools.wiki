
Result object for packaged directory synchronization operations.

This value object tracks the outcome of a synchronization run by recording
which links were created, which existing links or directories were
preserved, and which broken links were removed before recreation. It also
carries a failure flag so callers can distinguish successful runs from
aborted or invalid synchronization attempts.

***

* Full name: `\FastForward\DevTools\Sync\SynchronizeResult`
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### addCreatedLink

Records the name of a link that was newly created.

```php
public addCreatedLink(string $link): void
```

**Parameters:**

| Parameter | Type       | Description                             |
|-----------|------------|-----------------------------------------|
| `$link`   | **string** | Entry name identifying the created link |

***

### addPreservedLink

Records the name of an entry that was preserved as-is.

```php
public addPreservedLink(string $link): void
```

**Parameters:**

| Parameter | Type       | Description                                            |
|-----------|------------|--------------------------------------------------------|
| `$link`   | **string** | Entry name identifying the preserved link or directory |

***

### addRemovedBrokenLink

Records the name of a broken link that was removed before recreation.

```php
public addRemovedBrokenLink(string $link): void
```

**Parameters:**

| Parameter | Type       | Description                                     |
|-----------|------------|-------------------------------------------------|
| `$link`   | **string** | Entry name identifying the repaired broken link |

***

### markFailed

Marks the synchronization as failed.

```php
public markFailed(): void
```

Callers SHOULD use this when a precondition or runtime error prevents
the synchronization result from being considered successful.

***

### getCreatedLinks

Returns the names of links created during synchronization.

```php
public getCreatedLinks(): list<string>
```

***

### getPreservedLinks

Returns the names of links or directories preserved during synchronization.

```php
public getPreservedLinks(): list<string>
```

***

### getRemovedBrokenLinks

Returns the names of broken links removed during synchronization repair.

```php
public getRemovedBrokenLinks(): list<string>
```

***

### failed

Indicates whether the synchronization result represents a failed run.

```php
public failed(): bool
```

***
