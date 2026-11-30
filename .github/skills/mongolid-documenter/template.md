---
sidebar_position: 1
---

# Feature Title

Describe what the feature does, what it is for, and when you should use it. Keep it to 2-4 short sentences, in the second person ("you").

:::info

Use `info` for neutral, useful context that helps the reader understand the feature, such as a related feature, a difference from the Legacy version, or a link to another page. For example, link to [LegacyRecord](legacy/record.md) when documenting `AbstractModel`.

:::

## Section Title

Start each section with what the feature does, then show a minimal example, then describe edge cases.

```php title="Basic usage"
    $user = new User();
    $user->name = 'John';
    $user->save();
```

Explain the result in one or two sentences, including the behavior when optional parameters are omitted and when they are provided.

### Subsection Title

Use `###` for variations or options of the section. Use one example for each behavior.

```php title="Using an option"
    $user = User::first(['name' => 'John']);
    $user->save($force = true);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `$force` | `bool` | `false` | Describe what the parameter changes. |

:::tip

Use `tip` for optional recommendations that make the feature easier or safer to use, such as a best practice or a shortcut. Do not use it for caveats; use `warning` or `danger` instead.

:::

:::warning

Use `warning` for caveats that may cause data loss, unexpected results, or breaking behavior. Say **what** happens and **how** to avoid it.

:::

Use `danger` when the feature can produce broken behavior, such as corrupted data, silent failures, or operations that cannot be undone. Use `warning` only for less severe caveats.

:::danger

Describe the situation that breaks the behavior, what the user observes, and how to avoid it.

:::

## Edge Cases and Errors

Document observable edge cases and the errors users may hit.

```php title="Handling a missing document"
    $user = User::first('nonexistent-id');

    // $user is null when no document matches
```

## References

- [MongoDB documentation](https://docs.mongodb.org/manual/) when the feature is specific to MongoDB.
- Links to other pages of this documentation, such as `[Operations](operations.md)`.
