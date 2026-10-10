
Checks whether the installed DevTools package is behind the latest stable release.

***

* Full name: `\FastForward\DevTools\SelfUpdate\VersionCheckerInterface`

## Methods

### check

Returns version information when it can be resolved without blocking command execution.

```php
public check(): ?\FastForward\DevTools\SelfUpdate\VersionCheckResult
```

***

### getCurrentVersion

Returns the resolved DevTools version for display and internal comparison.

```php
public getCurrentVersion(): string
```

The method MUST return a safe version string even when installed metadata
is unavailable.
It MAY be a fallback value.

***
