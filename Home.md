
This is an automatically generated documentation for **Fast Forward Development Tools for PHP projects**.

## Namespaces

### \FastForward\DevTools\Changelog

#### Classes

| Class                                                                                                                         | Description                                                               |
|-------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [`DependabotChangelogEntryMessageResolver`](./classes/FastForward/DevTools/Changelog/DependabotChangelogEntryMessageResolver) | Normalizes minimal changelog entry messages for Dependabot pull requests. |

### \FastForward\DevTools\Changelog\Checker

#### Classes

| Class                                                                                               | Description                                                                     |
|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [`UnreleasedEntryChecker`](./classes/FastForward/DevTools/Changelog/Checker/UnreleasedEntryChecker) | Compares unreleased changelog entries against the current branch or a base ref. |

#### Interfaces

| Interface                                                                                                             | Description                                                         |
|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| [`UnreleasedEntryCheckerInterface`](./classes/FastForward/DevTools/Changelog/Checker/UnreleasedEntryCheckerInterface) | Verifies that the changelog contains meaningful unreleased changes. |

### \FastForward\DevTools\Changelog\Conflict

#### Classes

| Class                                                                                                                          | Description                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| [`UnreleasedChangelogConflictResolver`](./classes/FastForward/DevTools/Changelog/Conflict/UnreleasedChangelogConflictResolver) | Rebuilds the active Unreleased section from predictable changelog conflicts. |

### \FastForward\DevTools\Changelog\Document

#### Classes

| Class                                                                                      | Description                                                                   |
|--------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`ChangelogDocument`](./classes/FastForward/DevTools/Changelog/Document/ChangelogDocument) | Represents the minimal Keep a Changelog document structure used by dev-tools. |
| [`ChangelogRelease`](./classes/FastForward/DevTools/Changelog/Document/ChangelogRelease)   | Represents one Keep a Changelog release section.                              |

### \FastForward\DevTools\Changelog\Manager

#### Classes

| Class                                                                                   | Description                                               |
|-----------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [`ChangelogManager`](./classes/FastForward/DevTools/Changelog/Manager/ChangelogManager) | Applies changelog mutations and derived release metadata. |

#### Interfaces

| Interface                                                                                                 | Description                                               |
|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [`ChangelogManagerInterface`](./classes/FastForward/DevTools/Changelog/Manager/ChangelogManagerInterface) | Applies changelog mutations and derives release metadata. |

### \FastForward\DevTools\Changelog\Parser

#### Classes

| Class                                                                                | Description                                                           |
|--------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`ChangelogParser`](./classes/FastForward/DevTools/Changelog/Parser/ChangelogParser) | Parses the subset of Keep a Changelog structure managed by dev-tools. |

#### Interfaces

| Interface                                                                                              | Description                                            |
|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| [`ChangelogParserInterface`](./classes/FastForward/DevTools/Changelog/Parser/ChangelogParserInterface) | Parses managed changelog markdown into domain objects. |

### \FastForward\DevTools\Changelog\Renderer

#### Classes

| Class                                                                                    | Description                                                                   |
|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`MarkdownRenderer`](./classes/FastForward/DevTools/Changelog/Renderer/MarkdownRenderer) | Renders Keep a Changelog markdown in a deterministic package-friendly format. |

#### Interfaces

| Interface                                                                                                  | Description                                             |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| [`MarkdownRendererInterface`](./classes/FastForward/DevTools/Changelog/Renderer/MarkdownRendererInterface) | Renders managed changelog domain objects into markdown. |

### \FastForward\DevTools\CodeOwners

#### Classes

| Class                                                                                  | Description                                            |
|----------------------------------------------------------------------------------------|--------------------------------------------------------|
| [`CodeOwnersGenerator`](./classes/FastForward/DevTools/CodeOwners/CodeOwnersGenerator) | Generates CODEOWNERS content from repository metadata. |

### \FastForward\DevTools\Composer

#### Classes

| Class                                                      | Description                                                             |
|------------------------------------------------------------|-------------------------------------------------------------------------|
| [`Plugin`](./classes/FastForward/DevTools/Composer/Plugin) | Implements the lifecycle of the Composer dev-tools extension framework. |

#### Interfaces

| Interface                                                                                    | Description                                            |
|----------------------------------------------------------------------------------------------|--------------------------------------------------------|
| [`DevToolsPluginInterface`](./classes/FastForward/DevTools/Composer/DevToolsPluginInterface) | Defines DevTools-specific Composer plugin conventions. |

### \FastForward\DevTools\Composer\Capability

#### Classes

| Class                                                                                                   | Description                                                                       |
|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [`DevToolsCommandProvider`](./classes/FastForward/DevTools/Composer/Capability/DevToolsCommandProvider) | Provides a registry of custom dev-tools commands mapped for Composer integration. |

### \FastForward\DevTools\Composer\Command

#### Classes

| Class                                                                          | Description                                                          |
|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`ProxyCommand`](./classes/FastForward/DevTools/Composer/Command/ProxyCommand) | Adapts migrated Symfony commands to Composer's BaseCommand contract. |

### \FastForward\DevTools\Composer\Json

#### Classes

| Class                                                                       | Description                                               |
|-----------------------------------------------------------------------------|-----------------------------------------------------------|
| [`ComposerJson`](./classes/FastForward/DevTools/Composer/Json/ComposerJson) | Represents a specialized reader for a Composer JSON file. |

#### Interfaces

| Interface                                                                                     | Description                                                                                             |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [`ComposerJsonInterface`](./classes/FastForward/DevTools/Composer/Json/ComposerJsonInterface) | Defines the contract for reading and exposing normalized metadata from a
Composer `composer.json` file. |

### \FastForward\DevTools\Composer\Json\Schema

#### Classes

| Class                                                                    | Description                                                                                    |
|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [`Author`](./classes/FastForward/DevTools/Composer/Json/Schema/Author)   | Concrete implementation of the ComposerJsonAuthorInterface.                                    |
| [`Funding`](./classes/FastForward/DevTools/Composer/Json/Schema/Funding) | Represents a single funding entry from the optional "funding" section of a
composer.json file. |
| [`Support`](./classes/FastForward/DevTools/Composer/Json/Schema/Support) | Represents the optional "support" section of a composer.json file.                             |

#### Interfaces

| Interface                                                                                  | Description                                                                                            |
|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| [`AuthorInterface`](./classes/FastForward/DevTools/Composer/Json/Schema/AuthorInterface)   | Defines the contract for representing an author entry within a composer.json file.                     |
| [`FundingInterface`](./classes/FastForward/DevTools/Composer/Json/Schema/FundingInterface) | Defines the contract for representing a single entry of the "funding" section
of a composer.json file. |
| [`SupportInterface`](./classes/FastForward/DevTools/Composer/Json/Schema/SupportInterface) | Defines the contract for representing the "support" section of a composer.json file.                   |

### \FastForward\DevTools\Config

#### Classes

| Class                                                                                                        | Description                                                      |
|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| [`ComposerDependencyAnalyserConfig`](./classes/FastForward/DevTools/Config/ComposerDependencyAnalyserConfig) | Provides the default Composer Dependency Analyser configuration. |
| [`ECSConfig`](./classes/FastForward/DevTools/Config/ECSConfig)                                               | Provides the default ECS configuration.                          |
| [`RectorConfig`](./classes/FastForward/DevTools/Config/RectorConfig)                                         | Provides the default Rector configuration.                       |

### \FastForward\DevTools\Console

#### Classes

| Class                                                         | Description                                                                                    |
|---------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [`DevTools`](./classes/FastForward/DevTools/Console/DevTools) | Wraps the fast-forward console tooling suite conceptually as an isolated application instance. |

### \FastForward\DevTools\Console\Command

#### Classes

| Class                                                                                                       | Description                                                                          |
|-------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`AgentsCommand`](./classes/FastForward/DevTools/Console/Command/AgentsCommand)                             | Synchronizes packaged Fast Forward project agents into the consumer repository.      |
| [`ChangelogCheckCommand`](./classes/FastForward/DevTools/Console/Command/ChangelogCheckCommand)             | Verifies that the changelog contains pending unreleased notes.                       |
| [`ChangelogEntryCommand`](./classes/FastForward/DevTools/Console/Command/ChangelogEntryCommand)             | Inserts a changelog entry into the managed changelog file.                           |
| [`ChangelogNextVersionCommand`](./classes/FastForward/DevTools/Console/Command/ChangelogNextVersionCommand) | Infers the next semantic version from changelog content.                             |
| [`ChangelogPromoteCommand`](./classes/FastForward/DevTools/Console/Command/ChangelogPromoteCommand)         | Promotes the Unreleased section into a published changelog version.                  |
| [`ChangelogShowCommand`](./classes/FastForward/DevTools/Console/Command/ChangelogShowCommand)               | Prints the rendered notes body for a released changelog version.                     |
| [`CodeOwnersCommand`](./classes/FastForward/DevTools/Console/Command/CodeOwnersCommand)                     | Generates and synchronizes CODEOWNERS files from local project metadata.             |
| [`CodeStyleCommand`](./classes/FastForward/DevTools/Console/Command/CodeStyleCommand)                       | Represents the command responsible for checking and fixing code style issues.        |
| [`CopyResourceCommand`](./classes/FastForward/DevTools/Console/Command/CopyResourceCommand)                 | Copies packaged or local resources into the consumer repository.                     |
| [`DependenciesCommand`](./classes/FastForward/DevTools/Console/Command/DependenciesCommand)                 | Orchestrates dependency analysis across the supported Composer analyzers.            |
| [`DocsCommand`](./classes/FastForward/DevTools/Console/Command/DocsCommand)                                 | Generates the package API documentation through phpDocumentor.                       |
| [`FundingCommand`](./classes/FastForward/DevTools/Console/Command/FundingCommand)                           | Synchronizes funding metadata between composer.json and .github/FUNDING.yml.         |
| [`GitAttributesCommand`](./classes/FastForward/DevTools/Console/Command/GitAttributesCommand)               | Provides functionality to manage .gitattributes export-ignore rules.                 |
| [`GitHooksCommand`](./classes/FastForward/DevTools/Console/Command/GitHooksCommand)                         | Installs packaged Git hooks for the consumer repository.                             |
| [`GitIgnoreCommand`](./classes/FastForward/DevTools/Console/Command/GitIgnoreCommand)                       | Provides functionality to merge and synchronize .gitignore files.                    |
| [`LicenseCommand`](./classes/FastForward/DevTools/Console/Command/LicenseCommand)                           | Generates and copies LICENSE files to projects.                                      |
| [`MetricsCommand`](./classes/FastForward/DevTools/Console/Command/MetricsCommand)                           |                                                                                      |
| [`PhpDocCommand`](./classes/FastForward/DevTools/Console/Command/PhpDocCommand)                             | Provides operations to inspect, lint, and repair PHPDoc comments across the project. |
| [`RefactorCommand`](./classes/FastForward/DevTools/Console/Command/RefactorCommand)                         | Provides functionality to execute automated code refactoring using Rector.           |
| [`ReportsCommand`](./classes/FastForward/DevTools/Console/Command/ReportsCommand)                           | Coordinates documentation, coverage, and metrics report generation.                  |
| [`SelfUpdateCommand`](./classes/FastForward/DevTools/Console/Command/SelfUpdateCommand)                     | Updates the installed DevTools package through Composer.                             |
| [`SkillsCommand`](./classes/FastForward/DevTools/Console/Command/SkillsCommand)                             | Synchronizes packaged Fast Forward skills into the consumer repository.              |
| [`StandardsCommand`](./classes/FastForward/DevTools/Console/Command/StandardsCommand)                       | Executes the full suite of Fast Forward code standard checks.                        |
| [`SyncCommand`](./classes/FastForward/DevTools/Console/Command/SyncCommand)                                 | Orchestrates dev-tools synchronization commands for the consumer repository.         |
| [`TestsCommand`](./classes/FastForward/DevTools/Console/Command/TestsCommand)                               | Facilitates the execution of the PHPUnit testing framework.                          |
| [`UpdateComposerJsonCommand`](./classes/FastForward/DevTools/Console/Command/UpdateComposerJsonCommand)     | Updates composer.json with the Fast Forward dev-tools integration metadata.          |
| [`WikiCommand`](./classes/FastForward/DevTools/Console/Command/WikiCommand)                                 | Handles the generation of API documentation for the project.                         |

### \FastForward\DevTools\Console\CommandLoader

#### Classes

| Class                                                                                                 | Description                                                                                                                                                                                                                               |
|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`DevToolsCommandLoader`](./classes/FastForward/DevTools/Console/CommandLoader/DevToolsCommandLoader) | Responsible for dynamically discovering and loading Symfony Console commands
within the DevTools context. This class extends the ContainerCommandLoader
and integrates with a PSR-11 compatible container to lazily instantiate commands. |

### \FastForward\DevTools\Console\Command\Traits

#### Traits

| Trait                                                                                            | Description                                                                      |
|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| [`HasCommandLogger`](./classes/FastForward/DevTools/Console/Command/Traits/HasCommandLogger)     | Resolves the logger expected by command result helper traits.                    |
| [`LogsCommandResults`](./classes/FastForward/DevTools/Console/Command/Traits/LogsCommandResults) | Provides reusable helpers for logging command outcomes and returning exit codes. |

### \FastForward\DevTools\Console\Formatter

#### Classes

| Class                                                                                                 | Description                                           |
|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| [`LogLevelOutputFormatter`](./classes/FastForward/DevTools/Console/Formatter/LogLevelOutputFormatter) | Defines additional console styles for log level tags. |

### \FastForward\DevTools\Console\Input

#### Traits

| Trait                                                                           | Description                                                          |
|---------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`HasCacheOption`](./classes/FastForward/DevTools/Console/Input/HasCacheOption) | Provides the standard cache option used by cache-writing commands.   |
| [`HasJsonOption`](./classes/FastForward/DevTools/Console/Input/HasJsonOption)   | Provides the standard JSON output options used by DevTools commands. |

### \FastForward\DevTools\Console\Logger

#### Classes

| Class                                                                                    | Description                                                  |
|------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| [`OutputFormatLogger`](./classes/FastForward/DevTools/Console/Logger/OutputFormatLogger) | Formats PSR-3 log messages for the DevTools console runtime. |

### \FastForward\DevTools\Console\Logger\Processor

#### Classes

| Class                                                                                                            | Description                                                                 |
|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [`CommandInputProcessor`](./classes/FastForward/DevTools/Console/Logger/Processor/CommandInputProcessor)         | Expands command input instances into structured context entries.            |
| [`CommandOutputProcessor`](./classes/FastForward/DevTools/Console/Logger/Processor/CommandOutputProcessor)       | Converts buffered command output objects into serializable context entries. |
| [`CompositeContextProcessor`](./classes/FastForward/DevTools/Console/Logger/Processor/CompositeContextProcessor) | Applies multiple context processors in sequence.                            |

#### Interfaces

| Interface                                                                                                        | Description                                               |
|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [`ContextProcessorInterface`](./classes/FastForward/DevTools/Console/Logger/Processor/ContextProcessorInterface) | Defines a processor that transforms log context payloads. |

### \FastForward\DevTools\Console\Output

#### Classes

| Class                                                                                                | Description                                                               |
|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [`GithubActionOutput`](./classes/FastForward/DevTools/Console/Output/GithubActionOutput)             | Emits GitHub Actions workflow commands through the console output stream. |
| [`OutputCapabilityDetector`](./classes/FastForward/DevTools/Console/Output/OutputCapabilityDetector) | Detects ANSI-friendly output by decoration state or TTY-backed streams.   |

#### Interfaces

| Interface                                                                                                              | Description                                                                 |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [`OutputCapabilityDetectorInterface`](./classes/FastForward/DevTools/Console/Output/OutputCapabilityDetectorInterface) | Detects console output capabilities without requiring PTY-backed processes. |

### \FastForward\DevTools\Container

#### Classes

| Class                                                                           | Description                                                           |
|---------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`ContainerFactory`](./classes/FastForward/DevTools/Container/ContainerFactory) | Builds and caches the shared DevTools dependency injection container. |

### \FastForward\DevTools\Container\ServiceProvider

#### Classes

| Class                                                                                                         | Description                                               |
|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [`DevToolsServiceProvider`](./classes/FastForward/DevTools/Container/ServiceProvider/DevToolsServiceProvider) | Registers the services exposed by the DevTools container. |

### \FastForward\DevTools\Environment

#### Classes

| Class                                                                                 | Description                                                              |
|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [`Environment`](./classes/FastForward/DevTools/Environment/Environment)               | Reads environment variables through PHP's native runtime.                |
| [`RuntimeEnvironment`](./classes/FastForward/DevTools/Environment/RuntimeEnvironment) | Resolves common runtime-environment flags used by DevTools integrations. |

#### Interfaces

| Interface                                                                                               | Description                                                                   |
|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`EnvironmentInterface`](./classes/FastForward/DevTools/Environment/EnvironmentInterface)               | Reads process environment variables without binding callers to Composer APIs. |
| [`RuntimeEnvironmentInterface`](./classes/FastForward/DevTools/Environment/RuntimeEnvironmentInterface) | Answers common runtime-environment questions from process environment flags.  |

### \FastForward\DevTools\Filesystem

#### Classes

| Class                                                                      | Description                                                   |
|----------------------------------------------------------------------------|---------------------------------------------------------------|
| [`Filesystem`](./classes/FastForward/DevTools/Filesystem/Filesystem)       | Concrete implementation of the standard filesystem interface. |
| [`FinderFactory`](./classes/FastForward/DevTools/Filesystem/FinderFactory) | Default factory for Symfony Finder instances.                 |

#### Interfaces

| Interface                                                                                    | Description                                                             |
|----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [`FilesystemInterface`](./classes/FastForward/DevTools/Filesystem/FilesystemInterface)       | Defines a standard file system interface with enhanced path resolution. |
| [`FinderFactoryInterface`](./classes/FastForward/DevTools/Filesystem/FinderFactoryInterface) | Creates fresh Symfony Finder instances for each filesystem scan.        |

### \FastForward\DevTools\Funding

#### Classes

| Class                                                                                 | Description                                                                |
|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| [`ComposerFundingCodec`](./classes/FastForward/DevTools/Funding/ComposerFundingCodec) | Parses and renders Composer funding metadata.                              |
| [`FundingProfile`](./classes/FastForward/DevTools/Funding/FundingProfile)             | Carries normalized funding metadata across Composer and GitHub formats.    |
| [`FundingProfileMerger`](./classes/FastForward/DevTools/Funding/FundingProfileMerger) | Merges normalized funding profiles into a deterministic synchronized view. |
| [`FundingYamlCodec`](./classes/FastForward/DevTools/Funding/FundingYamlCodec)         | Parses and renders GitHub funding YAML metadata.                           |

### \FastForward\DevTools\Git

#### Classes

| Class                                                       | Description                                                  |
|-------------------------------------------------------------|--------------------------------------------------------------|
| [`GitClient`](./classes/FastForward/DevTools/Git/GitClient) | Executes semantic Git operations using the local Git binary. |

#### Interfaces

| Interface                                                                     | Description                                                     |
|-------------------------------------------------------------------------------|-----------------------------------------------------------------|
| [`GitClientInterface`](./classes/FastForward/DevTools/Git/GitClientInterface) | Provides semantic Git operations for repository-aware services. |

### \FastForward\DevTools\GitAttributes

#### Classes

| Class                                                                                   | Description                                                             |
|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [`CandidateProvider`](./classes/FastForward/DevTools/GitAttributes/CandidateProvider)   | Provides the canonical list of candidate paths for export-ignore rules. |
| [`ExistenceChecker`](./classes/FastForward/DevTools/GitAttributes/ExistenceChecker)     | Checks the existence of files and directories in a given base path.     |
| [`ExportIgnoreFilter`](./classes/FastForward/DevTools/GitAttributes/ExportIgnoreFilter) | Filters export-ignore candidates using normalized path comparisons.     |
| [`Merger`](./classes/FastForward/DevTools/GitAttributes/Merger)                         | Merges .gitattributes content with generated export-ignore rules.       |
| [`Reader`](./classes/FastForward/DevTools/GitAttributes/Reader)                         | Reads raw .gitattributes content from the filesystem.                   |
| [`Writer`](./classes/FastForward/DevTools/GitAttributes/Writer)                         | Persists normalized .gitattributes content.                             |

#### Interfaces

| Interface                                                                                                 | Description                                                                    |
|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [`CandidateProviderInterface`](./classes/FastForward/DevTools/GitAttributes/CandidateProviderInterface)   | Provides the canonical list of candidate paths for export-ignore rules.        |
| [`ExistenceCheckerInterface`](./classes/FastForward/DevTools/GitAttributes/ExistenceCheckerInterface)     | Checks the existence of files and directories in a given base path.            |
| [`ExportIgnoreFilterInterface`](./classes/FastForward/DevTools/GitAttributes/ExportIgnoreFilterInterface) | Filters canonical export-ignore candidates against consumer keep rules.        |
| [`MergerInterface`](./classes/FastForward/DevTools/GitAttributes/MergerInterface)                         | Merges export-ignore entries with existing .gitattributes content.             |
| [`ReaderInterface`](./classes/FastForward/DevTools/GitAttributes/ReaderInterface)                         | Defines the contract for reading .gitattributes files from persistent storage. |
| [`WriterInterface`](./classes/FastForward/DevTools/GitAttributes/WriterInterface)                         | Defines the contract for writing .gitattributes files to persistent storage.   |

### \FastForward\DevTools\GitHooks

#### Classes

| Class                                                                                | Description                                                                         |
|--------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| [`HookContentRenderer`](./classes/FastForward/DevTools/GitHooks/HookContentRenderer) | Renders packaged Git hooks with runtime-specific DevTools hook configuration paths. |

### \FastForward\DevTools\GitIgnore

#### Classes

| Class                                                               | Description                                                                    |
|---------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [`Classifier`](./classes/FastForward/DevTools/GitIgnore/Classifier) | Classifies .gitignore entries as directory-oriented or file-oriented patterns. |
| [`GitIgnore`](./classes/FastForward/DevTools/GitIgnore/GitIgnore)   | Represents a .gitignore file with its path and entries.                        |
| [`Merger`](./classes/FastForward/DevTools/GitIgnore/Merger)         | Merges, deduplicates, and sorts .gitignore entries.                            |
| [`Reader`](./classes/FastForward/DevTools/GitIgnore/Reader)         | Reads .gitignore files and returns domain representations for them.            |
| [`Writer`](./classes/FastForward/DevTools/GitIgnore/Writer)         | Renders and persists normalized .gitignore content.                            |

#### Interfaces

| Interface                                                                             | Description                                                                        |
|---------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| [`ClassifierInterface`](./classes/FastForward/DevTools/GitIgnore/ClassifierInterface) | Defines the contract for classifying .gitignore entries.                           |
| [`GitIgnoreInterface`](./classes/FastForward/DevTools/GitIgnore/GitIgnoreInterface)   | Defines the contract for a .gitignore file with its path and entries.              |
| [`MergerInterface`](./classes/FastForward/DevTools/GitIgnore/MergerInterface)         | Defines the contract for merging .gitignore entries.                               |
| [`ReaderInterface`](./classes/FastForward/DevTools/GitIgnore/ReaderInterface)         | Defines the contract for reading .gitignore files from a storage location.         |
| [`WriterInterface`](./classes/FastForward/DevTools/GitIgnore/WriterInterface)         | Defines the contract for writing .gitignore representations to persistent storage. |

### \FastForward\DevTools\GrumPhp

#### Classes

| Class                                                                                                   | Description                                                                                                      |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [`ManagedConfigPathSynchronizer`](./classes/FastForward/DevTools/GrumPhp/ManagedConfigPathSynchronizer) | Synchronizes deprecated DevTools-managed GrumPHP composer metadata without leaking package paths into consumers. |

### \FastForward\DevTools\License

#### Classes

| Class                                                           | Description                                                             |
|-----------------------------------------------------------------|-------------------------------------------------------------------------|
| [`Generator`](./classes/FastForward/DevTools/License/Generator) | Generates LICENSE files from composer.json metadata.                    |
| [`Resolver`](./classes/FastForward/DevTools/License/Resolver)   | Resolves license identifiers to their corresponding template filenames. |

#### Interfaces

| Interface                                                                         | Description                                                             |
|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [`GeneratorInterface`](./classes/FastForward/DevTools/License/GeneratorInterface) | Generates LICENSE files from composer.json metadata.                    |
| [`ResolverInterface`](./classes/FastForward/DevTools/License/ResolverInterface)   | Resolves license identifiers to their corresponding template filenames. |

### \FastForward\DevTools\Path

#### Classes

| Class                                                                                          | Description                                                                          |
|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`DevToolsPathResolver`](./classes/FastForward/DevTools/Path/DevToolsPathResolver)             | Resolves canonical paths for the DevTools package itself.                            |
| [`ManagedWorkspace`](./classes/FastForward/DevTools/Path/ManagedWorkspace)                     | Provides canonical repository-local paths for generated DevTools artifacts.          |
| [`WorkingProjectPathResolver`](./classes/FastForward/DevTools/Path/WorkingProjectPathResolver) | Provides canonical repository-root paths that are not part of the managed workspace. |

### \FastForward\DevTools\Php

#### Classes

| Class                                                       | Description                                                             |
|-------------------------------------------------------------|-------------------------------------------------------------------------|
| [`Extension`](./classes/FastForward/DevTools/Php/Extension) | Checks PHP runtime extension availability through PHP's native runtime. |

#### Interfaces

| Interface                                                                     | Description                                                                             |
|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| [`ExtensionInterface`](./classes/FastForward/DevTools/Php/ExtensionInterface) | Checks PHP runtime extension availability without coupling callers to global functions. |

### \FastForward\DevTools\PhpUnit\Bootstrap

#### Classes

| Class                                                                                               | Description                                                                      |
|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| [`BootstrapShimGenerator`](./classes/FastForward/DevTools/PhpUnit/Bootstrap/BootstrapShimGenerator) | Generates deterministic PHPUnit bootstrap shims for working-directory test runs. |

### \FastForward\DevTools\PhpUnit\Coverage

#### Classes

| Class                                                                                            | Description                                                                          |
|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`CoverageSummary`](./classes/FastForward/DevTools/PhpUnit/Coverage/CoverageSummary)             | Represents the line coverage summary extracted from a PHPUnit `coverage-php` report. |
| [`CoverageSummaryLoader`](./classes/FastForward/DevTools/PhpUnit/Coverage/CoverageSummaryLoader) | Loads line coverage metrics from the serialized PHPUnit `coverage-php` output.       |

#### Interfaces

| Interface                                                                                                          | Description                                                                   |
|--------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`CoverageSummaryLoaderInterface`](./classes/FastForward/DevTools/PhpUnit/Coverage/CoverageSummaryLoaderInterface) | Loads PHPUnit `coverage-php` reports and exposes their line coverage summary. |

### \FastForward\DevTools\PhpUnit\Event

#### Classes

| Class                                                                     | Description                                                    |
|---------------------------------------------------------------------------|----------------------------------------------------------------|
| [`EventTracer`](./classes/FastForward/DevTools/PhpUnit/Event/EventTracer) | Collects PHPUnit events grouped by their concrete event class. |

### \FastForward\DevTools\PhpUnit\Event\TestSuite

#### Classes

| Class                                                                                                                                 | Description                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| [`ByPassfinalsStartedSubscriber`](./classes/FastForward/DevTools/PhpUnit/Event/TestSuite/ByPassfinalsStartedSubscriber)               | Enables BypassFinals when the PHPUnit test suite starts.          |
| [`JoliNotifExecutionFinishedSubscriber`](./classes/FastForward/DevTools/PhpUnit/Event/TestSuite/JoliNotifExecutionFinishedSubscriber) | Sends a desktop notification when the PHPUnit execution finishes. |

### \FastForward\DevTools\PhpUnit\Runner\Extension

#### Classes

| Class                                                                                            | Description                                                                    |
|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [`DevToolsExtension`](./classes/FastForward/DevTools/PhpUnit/Runner/Extension/DevToolsExtension) | Registers the Joli notification tracer within the PHPUnit extension lifecycle. |

### \FastForward\DevTools\Process

#### Classes

| Class                                                                                                                                   | Description                                                                                                |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| [`ColorPreservingProcessEnvironmentConfigurator`](./classes/FastForward/DevTools/Process/ColorPreservingProcessEnvironmentConfigurator) | Keeps nested process output color-friendly without requiring PTY support.                                  |
| [`CompositeProcessEnvironmentConfigurator`](./classes/FastForward/DevTools/Process/CompositeProcessEnvironmentConfigurator)             | Applies multiple process environment configurators in a stable order.                                      |
| [`ProcessBuilder`](./classes/FastForward/DevTools/Process/ProcessBuilder)                                                               | Builds immutable process definitions from a command and a collection of arguments.                         |
| [`ProcessQueue`](./classes/FastForward/DevTools/Process/ProcessQueue)                                                                   | Executes queued processes sequentially while supporting detached entries and
optional failure suppression. |
| [`XdebugDisablingProcessEnvironmentConfigurator`](./classes/FastForward/DevTools/Process/XdebugDisablingProcessEnvironmentConfigurator) | Disables Xdebug for child processes unless coverage still needs it.                                        |

#### Interfaces

| Interface                                                                                                                   | Description                                                                 |
|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [`ProcessBuilderInterface`](./classes/FastForward/DevTools/Process/ProcessBuilderInterface)                                 | Defines a fluent builder responsible for constructing process instances.    |
| [`ProcessEnvironmentConfiguratorInterface`](./classes/FastForward/DevTools/Process/ProcessEnvironmentConfiguratorInterface) | Configures subprocess environment variables before queued execution.        |
| [`ProcessQueueInterface`](./classes/FastForward/DevTools/Process/ProcessQueueInterface)                                     | Defines a queue responsible for collecting and executing process instances. |

### \FastForward\DevTools\Project

#### Classes

| Class                                                                                               | Description                                                                                        |
|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [`ProjectCapabilities`](./classes/FastForward/DevTools/Project/ProjectCapabilities)                 | Captures which documentation, testing, and wiki surfaces are available for the current repository. |
| [`ProjectCapabilitiesResolver`](./classes/FastForward/DevTools/Project/ProjectCapabilitiesResolver) | Resolves which repository surfaces are available to documentation, testing, and wiki tooling.      |

#### Interfaces

| Interface                                                                                                             | Description                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| [`ProjectCapabilitiesResolverInterface`](./classes/FastForward/DevTools/Project/ProjectCapabilitiesResolverInterface) | Resolves the effective documentation, testing, and wiki capabilities of the current repository. |

### \FastForward\DevTools\Psr\Clock

#### Classes

| Class                                                                 | Description                                                  |
|-----------------------------------------------------------------------|--------------------------------------------------------------|
| [`SystemClock`](./classes/FastForward/DevTools/Psr/Clock/SystemClock) | A clock implementation that returns the current system time. |

### \FastForward\DevTools\Rector

#### Classes

| Class                                                                                                | Description                                                                                    |
|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [`AddMissingClassPhpDocRector`](./classes/FastForward/DevTools/Rector/AddMissingClassPhpDocRector)   | Provides automated refactoring to prepend basic PHPDoc comments on classes missing them.       |
| [`AddMissingMethodPhpDocRector`](./classes/FastForward/DevTools/Rector/AddMissingMethodPhpDocRector) | Executes AST inspections parsing missing documentation on methods automatically.               |
| [`RemoveEmptyDocBlockRector`](./classes/FastForward/DevTools/Rector/RemoveEmptyDocBlockRector)       | Implements automation targeting the removal of purposeless empty DocBlock structures natively. |

### \FastForward\DevTools\Reflection

#### Classes

| Class                                                                          | Description                                                             |
|--------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [`ClassReflection`](./classes/FastForward/DevTools/Reflection/ClassReflection) | Centralizes small reflection lookups used by DevTools runtime metadata. |

### \FastForward\DevTools\Resource

#### Classes

| Class                                                                    | Description                                                              |
|--------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [`FileDiff`](./classes/FastForward/DevTools/Resource/FileDiff)           | Carries the result of comparing source and target file contents.         |
| [`FileDiffer`](./classes/FastForward/DevTools/Resource/FileDiffer)       | Renders deterministic summaries and unified diffs for file comparisons.  |
| [`UnifiedDiffer`](./classes/FastForward/DevTools/Resource/UnifiedDiffer) | Generates unified diffs using the default Sebastian diff output builder. |

#### Interfaces

| Interface                                                                    | Description                                        |
|------------------------------------------------------------------------------|----------------------------------------------------|
| [`DifferInterface`](./classes/FastForward/DevTools/Resource/DifferInterface) | Defines the contract for generating unified diffs. |

### \FastForward\DevTools\SelfUpdate

#### Classes

| Class                                                                                                          | Description                                                                                          |
|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [`ComposerSelfUpdateRunner`](./classes/FastForward/DevTools/SelfUpdate/ComposerSelfUpdateRunner)               | Updates DevTools through the active Composer executable.                                             |
| [`ComposerSelfUpdateScopeResolver`](./classes/FastForward/DevTools/SelfUpdate/ComposerSelfUpdateScopeResolver) | Detects Composer global DevTools installations from known Composer home paths.                       |
| [`ComposerVersionChecker`](./classes/FastForward/DevTools/SelfUpdate/ComposerVersionChecker)                   | Resolves DevTools freshness through Composer metadata without coupling callers to Composer commands. |
| [`VersionCheckNotifier`](./classes/FastForward/DevTools/SelfUpdate/VersionCheckNotifier)                       | Emits update warnings while ensuring version checks never block the requested command.               |
| [`VersionCheckResult`](./classes/FastForward/DevTools/SelfUpdate/VersionCheckResult)                           | Describes the installed and latest known DevTools versions.                                          |
| [`WorkingDirectorySwitcher`](./classes/FastForward/DevTools/SelfUpdate/WorkingDirectorySwitcher)               | Applies Composer-like working-directory switching for the standalone binary.                         |

#### Interfaces

| Interface                                                                                                          | Description                                                                              |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| [`SelfUpdateRunnerInterface`](./classes/FastForward/DevTools/SelfUpdate/SelfUpdateRunnerInterface)                 | Runs the Composer command that updates the installed DevTools package.                   |
| [`SelfUpdateScopeResolverInterface`](./classes/FastForward/DevTools/SelfUpdate/SelfUpdateScopeResolverInterface)   | Resolves whether self-update SHOULD target the local project or Composer global project. |
| [`VersionCheckerInterface`](./classes/FastForward/DevTools/SelfUpdate/VersionCheckerInterface)                     | Checks whether the installed DevTools package is behind the latest stable release.       |
| [`VersionCheckNotifierInterface`](./classes/FastForward/DevTools/SelfUpdate/VersionCheckNotifierInterface)         | Emits non-blocking DevTools freshness notices for interactive binary runs.               |
| [`WorkingDirectorySwitcherInterface`](./classes/FastForward/DevTools/SelfUpdate/WorkingDirectorySwitcherInterface) | Switches the process working directory before command execution starts.                  |

### \FastForward\DevTools\Sync

#### Classes

| Class                                                                                                | Description                                                                          |
|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`PackagedDirectorySynchronizer`](./classes/FastForward/DevTools/Sync/PackagedDirectorySynchronizer) | Synchronizes one packaged directory of symlinked entries into a consumer repository. |
| [`SynchronizeResult`](./classes/FastForward/DevTools/Sync/SynchronizeResult)                         | Result object for packaged directory synchronization operations.                     |
