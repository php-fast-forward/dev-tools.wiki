
Synchronizes funding metadata between composer.json and .github/FUNDING.yml.

***

* Full name: `\FastForward\DevTools\Console\Command\FundingCommand`
* Parent class: [`Command`](../../../../Symfony/Component/Console/Command/Command)
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

## Methods

### __construct

Creates a new FundingCommand instance.

```php
public __construct(\FastForward\DevTools\Filesystem\FilesystemInterface $filesystem, \FastForward\DevTools\Funding\ComposerFundingCodec $composerFundingCodec, \FastForward\DevTools\Funding\FundingYamlCodec $fundingYamlCodec, \FastForward\DevTools\Funding\FundingProfileMerger $fundingProfileMerger, \FastForward\DevTools\Resource\FileDiffer $fileDiffer, \FastForward\DevTools\Process\ProcessBuilderInterface $processBuilder, \FastForward\DevTools\Process\ProcessQueueInterface $processQueue, \Symfony\Component\Console\Style\SymfonyStyle $io): mixed
```

**Parameters:**

| Parameter               | Type                                                      | Description                                                       |
|-------------------------|-----------------------------------------------------------|-------------------------------------------------------------------|
| `$filesystem`           | **\FastForward\DevTools\Filesystem\FilesystemInterface**  | the filesystem used to read and write funding metadata files      |
| `$composerFundingCodec` | **\FastForward\DevTools\Funding\ComposerFundingCodec**    | the codec used to parse and render Composer funding metadata      |
| `$fundingYamlCodec`     | **\FastForward\DevTools\Funding\FundingYamlCodec**        | the codec used to parse and render GitHub funding YAML metadata   |
| `$fundingProfileMerger` | **\FastForward\DevTools\Funding\FundingProfileMerger**    | the merger used to synchronize normalized funding profiles        |
| `$fileDiffer`           | **\FastForward\DevTools\Resource\FileDiffer**             | the differ used to summarize managed-file drift                   |
| `$processBuilder`       | **\FastForward\DevTools\Process\ProcessBuilderInterface** | the process builder used to normalize composer.json after updates |
| `$processQueue`         | **\FastForward\DevTools\Process\ProcessQueueInterface**   | the process queue used to execute composer normalize              |
| `$io`                   | **\Symfony\Component\Console\Style\SymfonyStyle**         | the input/output service used to interact with the user           |

***

### configure

Configures command options.

```php
protected configure(): void
```

***

### execute

Synchronizes funding metadata across Composer and GitHub files.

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
