# Worked Examples — Practical Design Decisions

Use these pseudocode comparisons to reason about existing code. They illustrate design choices, not syntax or framework requirements.

## Give Related Data an Owner

```text
before: overlaps(start, end, otherStart, otherEnd)
after:  dateRange.overlaps(otherDateRange)
```

A date range may own the rule that its end cannot precede its start and the overlap calculation. Use it when the concept occurs in the domain. Preserve inclusive/exclusive endpoints, existing validation failures and external representation. Rejecting previously accepted inputs is a behaviour change unless the existing contract already requires rejection. Do not wrap every primitive.

## Move a Rule to Its Owner

```text
before:
    if order.status != pending or order.lines is empty:
        return false
    order.status = confirmed
    await repository.save(order, cancellation)
    return true

after:
    if not order.tryConfirm():
        return false
    await repository.save(order, cancellation)
    return true
```

The order owns its transition and validation; the use case owns persistence. Check that rejected transitions do not mutate or save, and successful ones do. Do not move the repository into the domain object merely to relocate the rule.

## Keep Closed Choices Direct

```text
formatStatus(status):
    choose status:
        pending: return "Pending"
        confirmed: return "Confirmed"
        otherwise: raise UnknownStatus(status)
```

A direct mapping can be clearer than a class for each label. If independent pricing rules actually vary and their selection is repeated, give each rule a focused policy and select it at an existing boundary. Do not invent a registry or factory unless needed. Preserve all supported and unsupported input behaviour.

## Share Rules, Not Coincidences

The maximum number of login attempts and maximum number of order items might both be five. Keep separate names and owners: those limits can change independently. If two places implement the SAME eligibility rule, consider one owner even when their code looks different.

## Keep Temporary Data Local

```text
before:
    calculate(amounts):
        this.subtotal = sum(amounts)
        return this.subtotal * rate

after:
    calculate(amounts):
        subtotal = sum(amounts)
        return subtotal * rate
```

If no other operation observes the field, local data avoids interference between calls. Preserve the meaning and owner of the rate. Do not invent configurable tax machinery merely to name a number.

## Judge a Wrapper by Its Responsibility

A same-layer forwarding store may be unnecessary if it adds no policy or contract. A thin adapter implementing an application-owned boundary can still be useful when it isolates a dependency or translates an external contract. Do not judge by the number of lines.

## Distinguish Messages from Domain State

An immutable confirmation request containing an order ID can be plain data. An order that must enforce valid transitions needs controlled operations rather than arbitrary mutation. Transport validation and domain invariants belong to different responsibilities. Do not add behaviour merely to avoid a data-only type.

## Preserve Failure Precedence

```text
before:
    if request exists:
        if request.valid:
            return process(request)
        return invalid()
    return missing()

after:
    if request is missing:
        return missing()
    if not request.valid:
        return invalid()
    return process(request)
```

The main path is clearer. Missing, invalid and valid inputs still have the same outcomes and evaluation order. Do not combine conditions when their failures have different meanings.
