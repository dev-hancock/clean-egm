# Examples of applying the mandatory design standards

Illustrative C#; use existing language equivalents and contracts. No new architecture or framework is implied.

## Model a validated concept (CD-02–CD-06)

Avoid a validated internal record containing raw integer type codes, independently supplied numeric and value-presence flags, and token coordinates. Do not spread the same type-code interpretation across several unrelated switches.

```csharp
internal sealed record NamedValue(
    string Name, int Type, bool IsNumeric, bool HasValue,
    JsonTokenType Kind, int Offset, int Length);
```

Prefer a cohesive internal representation, with the wire flag validated during parsing:

```csharp
internal enum WireType { Int32 = 1, Double = 2, String = 3 }

internal readonly record struct TokenLocation(
    JsonTokenType Kind, int Offset, int Length);

internal sealed class NamedValue
{
    public string Name { get; }
    public WireType Type { get; }
    public TokenLocation? Value { get; }
    public bool IsNumeric => Type is WireType.Int32 or WireType.Double;

    private NamedValue(string name, WireType type, TokenLocation? value)
    {
        Name = name;
        Type = type;
        Value = value;
    }

    public static NamedValue Create(
        string name, WireType type, TokenLocation? value)
    {
        ValidateNameAndType(name, type);
        ValidateLocation(value);
        return new NamedValue(name, type, value);
    }
}
```

The validation helpers are illustrative and must implement the actual constraints, including enum membership, token range and lifetime. Preserve absent versus explicit null, raw input validation and error precedence. A nullable location expresses absence without an independent flag. Keep mapping knowledge with the wire concept; do not make an unrelated profile model parse JSON. A simpler representation is sufficient if the actual contract requires fewer constraints.

## Protect a result invariant (CD-03, CD-04)

Avoid independently setting a missing reason and a numeric result when those fields must agree. Expose `Present(value)` and `Missing(reason)` operations backed by a non-public constructor; reject nonfinite present values and invalid missing reasons if required by the contract. Derive any redundant validity flag. Preserve the consumer's required representation.

## Intentional passive data (CD-02, CD-03)

A read-only `OrderSummary(Id, DisplayName)` returned by a query can remain a simple record if it owns no independent behavioural invariant. Do not create factories, services, interfaces or wrappers to make passive projections appear object-oriented.

## Review

A validated type that stores mutually dependent flags and duplicated type mappings violates CD-03–CD-06 unless an actual fixed representation requires that shape. Source evidence is enough to establish the structural issue; a current invalid caller is not required. Compare the smallest meaningful alternative and disclose compatibility or performance constraints. Do not automatically transform a parser into a hierarchy.
