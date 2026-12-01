# Worked Example — Name a Meaningful Decision

## Original

```text
paidAt = order.paidAt
if paidAt exists
   and paidAt <= clock.now()
   and every item in order.items is available:
    shipment.schedule(order)
```

## Candidate

```text
if canScheduleShipment(order):
    shipment.schedule(order)

canScheduleShipment(order):
    paidAt = order.paidAt
    return paidAt exists
       and paidAt <= clock.now()
       and every item in order.items is available
```

Both versions obtain the payment timestamp once.

## Decision

The name explains eligibility rather than how the condition is calculated. Preserve short-circuit evaluation, the clock access and the meaning of an empty item collection. Do not read the clock earlier or evaluate a condition twice without authority.

If the enclosing operation exists only to calculate eligibility, retain the original expression when it already reads clearly. Do not wrap an obvious condition such as `order.paid` just to introduce another name.

Use [readability](../references/readability.md).
