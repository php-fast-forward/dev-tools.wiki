
Coordinates documentation, coverage, and metrics report generation.

***

* Full name: `\FastForward\DevTools\Console\Command\ReportsCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

Initializes the command with required dependencies.

```php
public __construct(\FastForward\DevTools\Process\ProcessBuilderInterface $processBuilder, \FastForward\DevTools\Process\ProcessQueueInterface $processQueue, \FastForward\DevTools\Project\ProjectCapabilitiesResolverInterface $projectCapabilitiesResolver): mixed
```

**Parameters:**

| Parameter                      | Type                                                                   | Description                                                |
|--------------------------------|------------------------------------------------------------------------|------------------------------------------------------------|
| `$processBuilder`              | **\FastForward\DevTools\Process\ProcessBuilderInterface**              | the builder instance used to construct execution processes |
| `$processQueue`                | **\FastForward\DevTools\Process\ProcessQueueInterface**                | the execution queue mechanism for running sub-processes    |
| `$projectCapabilitiesResolver` | **\FastForward\DevTools\Project\ProjectCapabilitiesResolverInterface** | the resolver for project capability detection              |

***

### configure

Configures the report generation options.

```php
protected configure(): void
```

***

### execute

Executes the generation logic for diverse reports.

```php
protected execute(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

The method MUST run the underlying `docs` command and, when applicable,
the `tests` command for coverage generation.

**Parameters:**

| Parameter | Type                                                  | Description                                      |
|-----------|-------------------------------------------------------|--------------------------------------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   | the structured inputs holding specific arguments |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the designated output interface                  |

**Return Value:**

the integer outcome from the base process execution

***

## Inherited methods

### addJsonOption

Adds the standard JSON output options to the current command.

```php
protected addJsonOption(): static
```

***

### isJsonOutput

Determines whether JSON output was requested.

```php
protected isJsonOutput(\Symfony\Component\Console\Input\InputInterface $input): bool
```

The pretty-json flag SHALL imply JSON output.

**Parameters:**

| Parameter | Type                                                | Description |
|-----------|-----------------------------------------------------|-------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface** |             |

***

### isPrettyJsonOutput

Determines whether pretty JSON output was requested.

```php
protected isPrettyJsonOutput(\Symfony\Component\Console\Input\InputInterface $input): bool
```

**Parameters:**

| Parameter | Type                                                | Description |
|-----------|-----------------------------------------------------|-------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface** |             |

***

### addCacheOption

Adds the standard cache control option to the current command.

```php
protected addCacheOption(string $description): static
```

**Parameters:**

| Parameter      | Type       | Description                  |
|----------------|------------|------------------------------|
| `$description` | **string** | the cache option description |

***

### addCacheDirOption

Adds the standard cache directory option to the current command.

```php
protected addCacheDirOption(string $description, string $default): static
```

**Parameters:**

| Parameter      | Type       | Description                                  |
|----------------|------------|----------------------------------------------|
| `$description` | **string** | the cache directory option description       |
| `$default`     | **string** | the command-specific default cache directory |

***

### isCacheEnabled

Resolves whether cache writes SHOULD be enabled for the current invocation.

```php
protected isCacheEnabled(\Symfony\Component\Console\Input\InputInterface $input, bool $default = true): bool
```

**Parameters:**

| Parameter  | Type                                                | Description                                                            |
|------------|-----------------------------------------------------|------------------------------------------------------------------------|
| `$input`   | **\Symfony\Component\Console\Input\InputInterface** | the current command input                                              |
| `$default` | **bool**                                            | the command-specific default cache behavior when the option is omitted |

***

### resolveCacheArgument

Returns the explicit cache flag that SHOULD be forwarded to nested commands.

```php
protected resolveCacheArgument(\Symfony\Component\Console\Input\InputInterface $input): ?string
```

**Parameters:**

| Parameter | Type                                                | Description               |
|-----------|-----------------------------------------------------|---------------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface** | the current command input |

***

### resolveCacheDirArgument

Resolves a nested cache directory for a child command.

```php
protected resolveCacheDirArgument(\Symfony\Component\Console\Input\InputInterface $input, string $path = ''): ?string
```

**Parameters:**

| Parameter | Type                                                | Description                                                     |
|-----------|-----------------------------------------------------|-----------------------------------------------------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface** | the current command input                                       |
| `$path`   | **string**                                          | the child cache path relative to the current command cache root |

***
