# Worked Example — Make the Main Path Visible

The examples in this skill use pseudocode. Translate the operations into the project's actual conventions; the notation is not an implementation standard.

## Original

```text
archive(document):
    if not document.locked:
        if document.complete:
            archiveStore.save(document)
            return true
    return false
```

## Candidate

```text
archive(document):
    if document.locked or not document.complete:
        return false

    archiveStore.save(document)
    return true
```

## Decision

Prefer the candidate. The main effect is visible without following nested conditions. Keep short-circuit evaluation: do not inspect completeness when the document is locked. The save, return values and error propagation are unchanged. No helper or additional type is needed.

Use [readability](../references/readability.md) to assess the actual caller.
