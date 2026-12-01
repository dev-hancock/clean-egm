# Concurrency: shared state and clear ownership

## Ownership and separation

Identify every piece of shared mutable state, who can access it and which operations must happen as one indivisible action. Separate coordination from ordinary processing. Prefer immutable or isolated data when it reduces coordination. Keep work under locks as small as the contract permits. Check the language's actual synchronisation rules and competing execution paths. A thread-safe collection does not automatically make a sequence of operations atomic.

## Contracts and lifetime safeguards

Preserve the required ordering, cancellation, cleanup and completion. Give asynchronous work an owner that observes failures; do not let it outlive that owner unintentionally. Do not block the execution mechanism needed to finish pending work. An in-process lock does not establish a cross-process guarantee. Follow existing protocol and persistence policy instead of inventing claims, leases, retries or messaging infrastructure.

## Verification

Exercise competing operations and inspect their observable results and state. Use controlled coordination rather than arbitrary sleeps when possible. Test important repeated, failure and shutdown paths. Sequential tests or absence of an exception do not prove correct coordination. Report missing real-dependency or runtime evidence.
