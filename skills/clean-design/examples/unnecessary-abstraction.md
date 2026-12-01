# Worked Example — Do Not Add Structure Without a Purpose

## Original

```text
saveNote(note, cancellation):
    return await repository.save(note, cancellation)
```

Assume the enclosing operation is an established application boundary. A thin implementation is not enough reason to remove that boundary.

## Rejected Candidate

Introduce a save-strategy contract, its sole implementation, a factory and registration solely to forward the same call. The caller now has more dependencies and files to inspect, but there is no new policy or supported variation.

## Decision

Keep the direct operation unless another boundary solves a real problem. For example, retain an existing adapter that protects the application from a storage dependency. Do not confuse that architectural decision with extracting a meaningful local helper: a substantial local transformation can deserve a name without needing an interface.

See [abstraction decisions](../references/abstraction-decisions.md).
