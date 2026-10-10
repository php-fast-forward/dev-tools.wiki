
Provides the default ECS configuration.

Consumers can use this as a starting point and extend it:

$config = \FastForward\DevTools\Config\ECSConfig::configure();
$config->withRules([CustomRule::class]);
$config->withConfiguredRule(PhpdocAlignFixer::class, ['align' => 'vertical']);
return $config;

***

* Full name: `\FastForward\DevTools\Config\ECSConfig`
* This class is marked as **final** and can't be subclassed
* This class is a **Final class**

**See Also:**

* https://github.com/symplify/easy-coding-standard

## Constants

| Constant                    | Visibility | Type  | Value                                                                                                                                                                                                                                                                                                                                                              |
|-----------------------------|------------|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `DEFAULT_PHP_CS_FIXER_SETS` | public     | array | ['symfony' => true, 'symfonyRisky' => true, 'auto' => true, 'autoRisky' => true]                                                                                                                                                                                                                                                                                   |
| `DEFAULT_PREPARED_SETS`     | public     | array | ['psr12' => true, 'common' => true, 'symplify' => true, 'cleanCode' => true]                                                                                                                                                                                                                                                                                       |
| `DEFAULT_SKIPPED_RULES`     | public     | array | [\PhpCsFixer\Fixer\Phpdoc\PhpdocToCommentFixer::class, \PhpCsFixer\Fixer\Phpdoc\NoSuperfluousPhpdocTagsFixer::class, \PhpCsFixer\Fixer\Phpdoc\NoEmptyPhpdocFixer::class, \PhpCsFixer\Fixer\Phpdoc\PhpdocNoEmptyReturnFixer::class, \PhpCsFixer\Fixer\Import\GlobalNamespaceImportFixer::class, \PhpCsFixer\Fixer\Phpdoc\GeneralPhpdocAnnotationRemoveFixer::class] |
| `DEFAULT_CONFIGURED_RULES`  | public     | array | [\PhpCsFixer\Fixer\Phpdoc\PhpdocAlignFixer::class => ['align' => 'left'], \PhpCsFixer\Fixer\PhpUnit\PhpUnitTestCaseStaticMethodCallsFixer::class => ['call_type' => 'self'], \PhpCsFixer\Fixer\Phpdoc\PhpdocAddMissingParamAnnotationFixer::class => ['only_untyped' => false]]                                                                                    |

## Methods

### configure

Creates the default ECS configuration.

```php
public static configure(callable|null $customize = null): \Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder
```

* This method is **static**.
**Parameters:**

| Parameter    | Type               | Description                                              |
|--------------|--------------------|----------------------------------------------------------|
| `$customize` | **callable\|null** | optional callback to customize the configuration builder |

**Return Value:**

the configured ECS configuration builder

***

### applyDefaultPathsAndSkips

Applies the default repository paths and skipped rules to an ECS builder.

```php
public static applyDefaultPathsAndSkips(\Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder $config, string $workingDirectory): \Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder
```

* This method is **static**.
**Parameters:**

| Parameter           | Type                                                            | Description |
|---------------------|-----------------------------------------------------------------|-------------|
| `$config`           | **\Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder** |             |
| `$workingDirectory` | **string**                                                      |             |

***

### applyDefaultRulesAndSets

Applies the default ECS sets, root files, and configured rules to an ECS builder.

```php
public static applyDefaultRulesAndSets(\Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder $config): \Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder
```

* This method is **static**.
**Parameters:**

| Parameter | Type                                                            | Description |
|-----------|-----------------------------------------------------------------|-------------|
| `$config` | **\Symplify\EasyCodingStandard\Configuration\ECSConfigBuilder** |             |

***

### applyPhpCsFixerSets

Registers PHP-CS-Fixer presets and the legacy Symplify set without deprecated ECS APIs.

```php
public static applyPhpCsFixerSets(\Symplify\EasyCodingStandard\Config\ECSConfig $config): void
```

* This method is **static**.
**Parameters:**

| Parameter | Type                                              | Description |
|-----------|---------------------------------------------------|-------------|
| `$config` | **\Symplify\EasyCodingStandard\Config\ECSConfig** |             |

***
