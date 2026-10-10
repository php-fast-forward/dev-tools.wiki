
Facilitates the execution of the PHPUnit testing framework.

This class MUST NOT be overridden and SHALL configure testing parameters dynamically.

***

* Full name: `\FastForward\DevTools\Console\Command\TestsCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Constants

| Constant                     | Visibility | Type   | Value                       |
|------------------------------|------------|--------|-----------------------------|
| `AGENT_ENVIRONMENT_VARIABLE` | public     | string | 'AI_AGENT'                  |
| `AGENT_ENVIRONMENT_VALUE`    | public     | string | 'fast-forward/dev-tools'    |
| `CONFIG`                     | public     | string | 'phpunit.xml'               |
| `ENV_MINIMUM_COVERAGE`       | public     | string | 'FAST_FORWARD_MIN_COVERAGE' |

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\PhpUnit\Coverage\CoverageSummaryLoaderInterface $coverageSummaryLoader, \FastForward\DevTools\Composer\Json\ComposerJsonInterface $composer, \FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \FastForward\DevTools\PhpUnit\Bootstrap\BootstrapShimGenerator $bootstrapShimGenerator, \Symfony\Component\Config\FileLocatorInterface $fileLocator, \FastForward\DevTools\Process\ProcessBuilderInterface $processBuilder, \FastForward\DevTools\Process\ProcessQueueInterface $processQueue, \FastForward\DevTools\Project\ProjectCapabilitiesResolverInterface $projectCapabilitiesResolver, \FastForward\DevTools\Environment\EnvironmentInterface $environment): mixed
```

**Parameters:**

| Parameter                      | Type                                                                      | Description                                            |
|--------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------|
| `$coverageSummaryLoader`       | **\FastForward\DevTools\PhpUnit\Coverage\CoverageSummaryLoaderInterface** | the loader used for `coverage-php` summaries           |
| `$composer`                    | **\FastForward\DevTools\Composer\Json\ComposerJsonInterface**             | the composer.json reader for autoload information      |
| `$filesystem`                  | **\FastForward\DevTools\Filesystem\FilesystemInterface**                  | the filesystem utility used for path resolution        |
| `$bootstrapShimGenerator`      | **\FastForward\DevTools\PhpUnit\Bootstrap\BootstrapShimGenerator**        | the generator used to build the PHPUnit bootstrap shim |
| `$fileLocator`                 | **\Symfony\Component\Config\FileLocatorInterface**                        | the file locator used to resolve PHPUnit configuration |
| `$processBuilder`              | **\FastForward\DevTools\Process\ProcessBuilderInterface**                 | the builder used to assemble the PHPUnit process       |
| `$processQueue`                | **\FastForward\DevTools\Process\ProcessQueueInterface**                   | the queue used to execute PHPUnit                      |
| `$projectCapabilitiesResolver` | **\FastForward\DevTools\Project\ProjectCapabilitiesResolverInterface**    | the project capability resolver                        |
| `$environment`                 | **\FastForward\DevTools\Environment\EnvironmentInterface**                | the environment resolver for CLI-scoped flags          |

***

### configure

Configures the testing command input constraints.

```php
protected configure(): void
```

The method MUST specify valid arguments for testing paths, caching directories,
bootstrap scripts, and coverage instructions. It SHALL align with robust testing standards.

***

### execute

Triggers the PHPUnit engine based on resolved paths and settings.

```php
protected execute(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

The method MUST assemble the necessary commands to initiate PHPUnit securely.
It SHOULD optionally construct advanced configuration arguments such as caching and coverage.

**Parameters:**

| Parameter | Type                                                  | Description                              |
|-----------|-------------------------------------------------------|------------------------------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   | the runtime instruction set from the CLI |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the console feedback relay               |

**Return Value:**

the status integer describing the termination code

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
