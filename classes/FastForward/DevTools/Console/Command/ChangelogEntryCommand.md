
Inserts a changelog entry into the managed changelog file.

***

* Full name: `\FastForward\DevTools\Console\Command\ChangelogEntryCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

```php
public __construct(\FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \FastForward\DevTools\Changelog\Manager\ChangelogManagerInterface $changelogManager): mixed
```

**Parameters:**

| Parameter           | Type                                                                  | Description |
|---------------------|-----------------------------------------------------------------------|-------------|
| `$filesystem`       | **\FastForward\DevTools\Filesystem\FilesystemInterface**              |             |
| `$changelogManager` | **\FastForward\DevTools\Changelog\Manager\ChangelogManagerInterface** |             |

***

### configure

Configures the entry authoring arguments and options.

```php
protected configure(): void
```

***

### execute

Appends a changelog entry to the requested section.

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
