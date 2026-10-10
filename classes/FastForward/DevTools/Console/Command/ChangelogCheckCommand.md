
Verifies that the changelog contains pending unreleased notes.

***

* Full name: `\FastForward\DevTools\Console\Command\ChangelogCheckCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \FastForward\DevTools\Changelog\Checker\UnreleasedEntryCheckerInterface $unreleasedEntryChecker): mixed
```

**Parameters:**

| Parameter                 | Type                                                                        | Description |
|---------------------------|-----------------------------------------------------------------------------|-------------|
| `$filesystem`             | **\FastForward\DevTools\Filesystem\FilesystemInterface**                    |             |
| `$unreleasedEntryChecker` | **\FastForward\DevTools\Changelog\Checker\UnreleasedEntryCheckerInterface** |             |

***

### configure

Configures changelog verification options.

```php
protected configure(): void
```

***

### execute

Executes the changelog verification.

```php
protected execute(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

**Parameters:**

| Parameter | Type                                                  | Description |
|-----------|-------------------------------------------------------|-------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   |             |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** |             |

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
