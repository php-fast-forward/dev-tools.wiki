
Answers common runtime-environment questions from process environment flags.

***

* Full name: `\FastForward\DevTools\Environment\RuntimeEnvironmentInterface`

## Methods

### isEnabled

Returns whether a truthy environment flag is enabled.

```php
public isEnabled(string $name): bool
```

**Parameters:**

| Parameter | Type       | Description                   |
|-----------|------------|-------------------------------|
| `$name`   | **string** | the environment variable name |

**Return Value:**

true when the environment variable is enabled

***

### isGithubActions

Returns whether the current process runs in GitHub Actions.

```php
public isGithubActions(): bool
```

***

### isCi

Returns whether the current process runs in a CI environment.

```php
public isCi(): bool
```

***

### isComposerTestRun

Returns whether the current process runs inside the Composer or PHPUnit test runtime.

```php
public isComposerTestRun(): bool
```

***

### isAgentPresent

Returns whether the current process exposes known AI-agent environment markers.

```php
public isAgentPresent(): bool
```

***
