
Updates composer.json with the Fast Forward dev-tools integration metadata.

***

* Full name: `\FastForward\DevTools\Console\Command\UpdateComposerJsonCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

Creates a new UpdateComposerJsonCommand instance.

```php
public __construct(\FastForward\DevTools\Composer\Json\ComposerJsonInterface $composer, \FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \Symfony\Component\Config\FileLocatorInterface $fileLocator, \FastForward\DevTools\GrumPhp\ManagedConfigPathSynchronizer $managedConfigPathSynchronizer, \FastForward\DevTools\Resource\FileDiffer $fileDiffer, \Symfony\Component\Console\Style\SymfonyStyle $io): mixed
```

**Parameters:**

| Parameter                        | Type                                                            | Description                                               |
|----------------------------------|-----------------------------------------------------------------|-----------------------------------------------------------|
| `$composer`                      | **\FastForward\DevTools\Composer\Json\ComposerJsonInterface**   | the composer.json metadata accessor                       |
| `$filesystem`                    | **\FastForward\DevTools\Filesystem\FilesystemInterface**        | the filesystem used to read and write composer.json       |
| `$fileLocator`                   | **\Symfony\Component\Config\FileLocatorInterface**              | the locator used to resolve packaged configuration files  |
| `$managedConfigPathSynchronizer` | **\FastForward\DevTools\GrumPhp\ManagedConfigPathSynchronizer** | synchronizes managed GrumPHP metadata                     |
| `$fileDiffer`                    | **\FastForward\DevTools\Resource\FileDiffer**                   | the file differ used to summarize synchronization changes |
| `$io`                            | **\Symfony\Component\Console\Style\SymfonyStyle**               | the input/output service used to interact with the user   |

***

### configure

Configures the composer file option.

```php
protected configure(): void
```

***

### execute

Updates composer.json when the target file exists.

```php
protected execute(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

**Parameters:**

| Parameter | Type                                                  | Description        |
|-----------|-------------------------------------------------------|--------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   | the command input  |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the command output |

**Return Value:**

the command status code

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
