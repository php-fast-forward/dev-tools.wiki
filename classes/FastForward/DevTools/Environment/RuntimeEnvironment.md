
Resolves common runtime-environment flags used by DevTools integrations.

***

* Full name: `\FastForward\DevTools\Environment\RuntimeEnvironment`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\Environment\RuntimeEnvironmentInterface`](./RuntimeEnvironmentInterface)
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Environment\EnvironmentInterface $environment, \Ergebnis\AgentDetector\Detector $agentDetector): mixed
```

**Parameters:**

| Parameter        | Type                                                       | Description                                |
|------------------|------------------------------------------------------------|--------------------------------------------|
| `$environment`   | **\FastForward\DevTools\Environment\EnvironmentInterface** | reads raw process environment variables    |
| `$agentDetector` | **\Ergebnis\AgentDetector\Detector**                       | detects known AI-agent environment markers |

***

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
