
Generates and synchronizes CODEOWNERS files from local project metadata.

***

* Full name: `\FastForward\DevTools\Console\Command\CodeOwnersCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

Creates a new command instance.

```php
public __construct(\FastForward\DevTools\CodeOwners\CodeOwnersGenerator $generator, \FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \FastForward\DevTools\Resource\FileDiffer $fileDiffer, \Symfony\Component\Console\Style\SymfonyStyle $io): mixed
```

**Parameters:**

| Parameter     | Type                                                     | Description                                                |
|---------------|----------------------------------------------------------|------------------------------------------------------------|
| `$generator`  | **\FastForward\DevTools\CodeOwners\CodeOwnersGenerator** | the generator used to infer and render CODEOWNERS contents |
| `$filesystem` | **\FastForward\DevTools\Filesystem\FilesystemInterface** | the filesystem used to read and write the target file      |
| `$fileDiffer` | **\FastForward\DevTools\Resource\FileDiffer**            | the differ used to report managed-file drift               |
| `$io`         | **\Symfony\Component\Console\Style\SymfonyStyle**        | the SymfonyStyle instance for interactive prompts          |

***

### configure

{@inheritDoc}

```php
protected configure(): void
```

***

### execute

Generates or updates the CODEOWNERS file.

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
