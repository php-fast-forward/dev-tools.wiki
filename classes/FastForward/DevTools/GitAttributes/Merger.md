
Merges .gitattributes content with generated export-ignore rules.

This class preserves existing custom entries while adding missing
export-ignore defaults before consumer rules. Existing rules MUST retain their
order and repetitions so later unset and unspecified attributes keep precedence.

***

* Full name: `\FastForward\DevTools\GitAttributes\Merger`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\GitAttributes\MergerInterface`](./MergerInterface)
* This class is a **Final class**

## Methods

### merge

Merges generated export-ignore entries with existing .gitattributes content.

```php
public merge(string $existingContent, list<string> $exportIgnoreEntries, list<string> $keepInExportPaths = []): string
```

This method:
1. Preserves custom user-defined entries in their original order
2. Prepends missing generated defaults before consumer overrides
3. Omits generated duplicates without deduplicating existing rules
4. Removes simple positive rules for explicitly kept paths

**Parameters:**

| Parameter              | Type             | Description                                      |
|------------------------|------------------|--------------------------------------------------|
| `$existingContent`     | **string**       | The raw .gitattributes content currently stored. |
| `$exportIgnoreEntries` | **list<string>** | the export-ignore entries to manage              |
| `$keepInExportPaths`   | **list<string>** | the paths that MUST remain exported              |

**Return Value:**

The merged .gitattributes content

***
