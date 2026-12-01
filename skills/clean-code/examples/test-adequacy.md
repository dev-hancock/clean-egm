# Worked example — test adequacy is not test execution

<!-- SPDX-License-Identifier: Apache-2.0 -->

Illustrative, language-neutral example; no commands have been executed.

## Contract

A reservation service accepts a request with a unique request key. If the request has already succeeded, retry returns the existing reservation without creating another. If storage fails before a reservation is saved, the attempt reports failure; a later retry may succeed. The service must not report success before persistence succeeds. No ordering guarantee between unrelated keys is specified.

## Weak evidence

```text
Test: retry_existing_request
  service.reserve(key, item)
  service.reserve(key, item)
  assert storage.save_was_called
```

Even if this test runs and passes, it would pass when two reservations were saved. It doesn't establish the idempotency obligation or the returned result. A test that simply mocks storage to always return success also cannot establish failure recovery or real storage uniqueness.

## Better evidence

```text
Test: same_key_after_success_returns_existing_reservation
  first = service.reserve(key, item)
  retry = service.reserve(key, item)
  assert retry.reservation_id == first.reservation_id
  assert storage.reservations_for(key) == [first.reservation_id]

Test: failure_before_save_then_retry_creates_one_reservation
  storage.fail_next_save_before_persisting()
  failed = service.reserve(key, item)
  assert failed.is_failure
  assert storage.reservations_for(key) == []
  retry = service.reserve(key, item)
  assert retry.is_success
  assert storage.reservations_for(key) == [retry.reservation_id]
```

These scenarios use deterministic controlled failures and assert the observable result and persisted outcome. A fake can test service policy for the reported failure. A real controlled persistence test is needed if the obligation includes transactional uniqueness under actual concurrent requests. Do not assume sequential retry tests establish concurrent uniqueness; add coordinated concurrent requests only if that guarantee is in scope. Do not invent a requirement to order unrelated keys.

## Assessment

The original test is a confirmed evidence gap for sequential idempotency, not a confirmed production defect. The replacement scenarios are stronger test designs but still unexecuted. If source independently establishes duplicate writes contrary to the contract, report the concrete contradiction separately. A passing run of the weak test does not resolve the gap. Select the least expensive test level capable of establishing each real obligation.
