# Worked Example — A Helper Must Make the Caller Clearer

A local extraction need not introduce another type, interface or dependency. The decision is about what the reader can understand from the caller.

## Prefer a Named Local Operation

Original:

```text
complete(order):
    receipt = Receipt(order.id, order.total)
    activeOrders.remove(order.id)
    try:
        allocations.release(order.id)
    finally:
        completion.notify(order.id)
    return receipt
```

Candidate:

```text
complete(order):
    receipt = Receipt(order.id, order.total)
    releaseCompletedOrder(order)
    return receipt

releaseCompletedOrder(order):
    activeOrders.remove(order.id)
    try:
        allocations.release(order.id)
    finally:
        completion.notify(order.id)
```

Prefer the candidate when the caller should express completion rather than cleanup mechanics. The name conveys the effect. Receipt construction still occurs first; removal stays outside the inner try; notification is attempted even if release fails. Preserve error propagation and synchronization. No additional type is needed, even with one caller.

## Retain Straightforward Code

Original:

```text
activate(lease):
    with exclusive gate:
        activeLease = lease
        activeVersion = lease.version
```

Rejected candidate:

```text
activate(lease):
    with exclusive gate:
        setActiveLease(lease)

setActiveLease(lease):
    activeLease = lease
    activeVersion = lease.version
```

Retain the original. The two assignments are the whole state transition; the extra name does not reveal a new concept. A reader would have to open the helper to know which state changes.

## Preserve Resource Ownership

Do not move an acquire-and-release scope into a helper that returns an already released resource. A helper returning a live resource must make its owner and failure cleanup clear. Leave lifetime management visible when it is essential to understanding the caller.

## Decision

Extract a cohesive subordinate operation when its name removes the need to decode mechanics. Reject a forwarding wrapper that conceals a simple effect or important policy. Compare the complete caller and preserve behaviour. A preference is not automatically a material defect.

See [abstraction decisions](../references/abstraction-decisions.md).
