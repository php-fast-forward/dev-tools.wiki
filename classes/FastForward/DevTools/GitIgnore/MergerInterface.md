
Defines the contract for merging .gitignore entries.

This service SHALL combine canonical and project-specific .gitignore
definitions into an ordered result. Canonical defaults MUST precede consumer
rules. The merger MUST preserve pattern whitespace and repeated rules because
Git resolves conflicts using the last matching pattern.

***

* Full name: `\FastForward\DevTools\GitIgnore\MergerInterface`

## Methods

### merge

Merges two GitIgnore instances without changing consumer rule precedence.

```php
public merge(\FastForward\DevTools\GitIgnore\GitIgnoreInterface $canonical, \FastForward\DevTools\GitIgnore\GitIgnoreInterface $project): \FastForward\DevTools\GitIgnore\GitIgnoreInterface
```

An already present canonical prefix MUST NOT be added again.
The path from $project is used in the returned instance.

**Parameters:**

| Parameter    | Type                                                   | Description                             |
|--------------|--------------------------------------------------------|-----------------------------------------|
| `$canonical` | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | the canonical .gitignore from dev-tools |
| `$project`   | **\FastForward\DevTools\GitIgnore\GitIgnoreInterface** | the project-specific .gitignore         |

**Return Value:**

a new GitIgnore instance with merged entries

***
