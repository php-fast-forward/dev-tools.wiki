
Merges ordered .gitignore rules with canonical defaults before consumer overrides.

Existing patterns MUST retain their order, whitespace and repeated occurrences.

***

* Full name: `\FastForward\DevTools\GitIgnore\Merger`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\DevTools\GitIgnore\MergerInterface`](./MergerInterface)
* This class is a **Final class**

## Methods

### __construct

Retains the classifier constructor parameter for compatibility with consumers.

```php
public __construct(\FastForward\DevTools\GitIgnore\ClassifierInterface $classifier = new \FastForward\DevTools\GitIgnore\Classifier()): mixed
```

**Parameters:**

| Parameter     | Type                                                    | Description |
|---------------|---------------------------------------------------------|-------------|
| `$classifier` | **\FastForward\DevTools\GitIgnore\ClassifierInterface** |             |

***

### merge

Prepends canonical defaults once, allowing later consumer rules to override them.

```php
public merge(\FastForward\DevTools\GitIgnore\GitIgnoreInterface $canonical, \FastForward\DevTools\GitIgnore\GitIgnoreInterface $project): \FastForward\DevTools\GitIgnore\GitIgnoreInterface
```

**Parameters:**

| Parameter    | Type                                                   | Description                             |
|--------------|--------------------------------------------------------|-----------------------------------------|
| `$canonical` | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | the canonical baseline                  |
| `$project`   | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | the consumer rules and destination path |

**Return Value:**

a new GitIgnore instance with merged entries

***
