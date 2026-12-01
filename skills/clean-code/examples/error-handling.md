# Worked Example — Separate Recovery from Error Policy

The following pseudocode assumes that cleanup and notification can fail, and that a failure in a `finally` block propagates. A real implementation must preserve its existing error semantics.

## Original

```text
try:
    await writer.flush(cancellation)
catch error:
    currentWriter = none
    try:
        writer.dispose()
    finally:
        closed.trySignal()

    if error is cancellation and cancellation was requested:
        rethrow original error
    raise WriteFailed(error)
```

## Candidate

```text
try:
    await writer.flush(cancellation)
catch error:
    invalidateWriter(writer, closed)
    if error is cancellation and cancellation was requested:
        rethrow original error
    raise WriteFailed(error)

invalidateWriter(writer, closed):
    currentWriter = none
    try:
        writer.dispose()
    finally:
        closed.trySignal()
```

## Decision

Prefer the named local operation when it makes the recovery policy easier to read. Keep it in the same enclosing synchronization boundary. Assume the arguments are stable local references. Do not claim that this establishes thread safety.

Recovery still happens before classifying the original error. A disposal failure still propagates after attempting notification. Do not swallow errors, move cancellation handling ahead of cleanup or expand the protected region. Compare the complete enclosing operation in real code.

See [reliability](../references/reliability.md) and [readability](../references/readability.md).
