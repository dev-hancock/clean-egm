# Clear errors and dependable contracts

## Error handling without obscuring intent

Keep the success path readable and the failure path explicit. Catch an error only where you can recover, clean up, translate it for a caller or add useful context. Preserve its cause. Do not swallow a failure or return a successful-looking default after it. Use intentional optional values instead of scattering null checks around an unclear contract. Follow existing result and exception conventions; do not introduce another library or repeat the same failure policy across callers.

## Operational safeguards, not additional book prescriptions

- Treat cancellation as cancellation, not success or an ordinary failure. Await asynchronous work or make its owner and failure handling explicit.
- Release owned resources without masking the original error. Preserve public error behaviour unless the owner approved a change.
- Record useful diagnostics without exposing sensitive data or logging the same failure at every boundary. Logging an error does not establish recovery.
- Follow existing retry, recovery and transport rules. Follow the applicable repository contracts; do not invent a distributed recovery mechanism for a local error.
