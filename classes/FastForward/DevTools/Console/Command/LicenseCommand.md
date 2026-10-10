
Generates and copies LICENSE files to projects.

This command generates a LICENSE file if one does not exist and a supported
license is declared in composer.json.

***

* Full name: `\FastForward\DevTools\Console\Command\LicenseCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

Creates a new LicenseCommand instance.

```php
public __construct(\FastForward\DevTools\License\GeneratorInterface $generator, \FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \FastForward\DevTools\Resource\FileDiffer $fileDiffer, \Symfony\Component\Console\Style\SymfonyStyle $io): mixed
```

**Parameters:**

| Parameter     | Type                                                     | Description                                               |
|---------------|----------------------------------------------------------|-----------------------------------------------------------|
| `$generator`  | **\FastForward\DevTools\License\GeneratorInterface**     | the generator component                                   |
| `$filesystem` | **\FastForward\DevTools\Filesystem\FilesystemInterface** | the filesystem component                                  |
| `$fileDiffer` | **\FastForward\DevTools\Resource\FileDiffer**            | the file differ used to summarize synchronization changes |
| `$io`         | **\Symfony\Component\Console\Style\SymfonyStyle**        | the input/output service used to interact with the user   |

***

### configure

{@inheritDoc}

```php
protected configure(): void
```

***

### execute

Executes the license generation process.

```php
protected execute(\Symfony\Component\Console\Input\InputInterface $input, \Symfony\Component\Console\Output\OutputInterface $output): int
```

Generates a LICENSE file if one does not exist and a supported license is declared in composer.json.

**Parameters:**

| Parameter | Type                                                  | Description          |
|-----------|-------------------------------------------------------|----------------------|
| `$input`  | **\Symfony\Component\Console\Input\InputInterface**   | the input interface  |
| `$output` | **\Symfony\Component\Console\Output\OutputInterface** | the output interface |

**Return Value:**

the status code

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
