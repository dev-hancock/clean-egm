# Examples of applying the mandatory standards

Illustrations in C#; the rules apply across languages. Preserve actual contracts, exception order, effects and atomicity. These are independent examples, not mandated framework choices.

## Separate orchestration from detail (CC-01, CC-02, CC-04)

Avoid:

```csharp
public Receipt Checkout(Order order)
{
    if (order.Items.Count == 0)
        throw new InvalidOperationException("Empty order");

    decimal total = 0;
    foreach (var item in order.Items)
        total += item.Price * item.Quantity;

    order.Total = total;
    order.Status = OrderStatus.Completed;
    repository.Save(order);
    return new Receipt(order.Id, total);
}
```

Better, when the order owns those rules:

```csharp
public Receipt Checkout(Order order)
{
    var receipt = order.Complete();
    repository.Save(order);
    return receipt;
}
```

```csharp
public Receipt Complete()
{
    EnsureNotEmpty();
    Total = CalculateTotal();
    Status = OrderStatus.Completed;
    return new Receipt(Id, Total);
}
```

Keep validation, calculation and state transitions with the order. The caller expresses its workflow without exposing arithmetic or mutation details. The calculation and validation helpers must themselves comply; this is illustrative, not a complete implementation. No new interface or service is needed.

## Name temporal policies (CC-01, CC-02, CC-06)

Avoid a long method interleaving older/equal/newer report branches with repeated evidence updates. Express the decisions before implementing their details:

```csharp
public bool RecordReport(Report report)
{
    if (!MatchesOperation(report))
        return false;

    if (LatestReport is null || report.At > LatestReport.At)
        return RecordNewerReport(report);

    return report.At == LatestReport.At
        ? RecordEqualTimeReport(report)
        : RecordOlderReport(report);
}
```

Use cohesive helpers and centralise genuinely identical mutations. Preserve terminal guards, conflict selection and change tracking. A single caller is sufficient justification for a meaningful private operation.

## Do not game limits

Avoid a one-line method containing a large nested ternary, lambda or object initializer with hidden decisions. Avoid a `Context` bag carrying unrelated dependencies solely to reduce argument count. A fixed framework callback with four parameters may be a justified CC-10 exception; keep the boundary intact and its body focused.

## Review finding example

`RecordReport` combines time classification and repeated state mutation. CC-01/CC-02/CC-06 apply; a count above ten establishes CC-10 noncompliance unless an exception applies. Compare the named temporal paths above against the actual method and preserve ordering. Treat this as an implementation-quality finding even when tests pass. Do not claim illustrative code has proven equivalence.
