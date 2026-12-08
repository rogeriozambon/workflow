# Good and Bad Tests

Examples below are pseudocode. Translate to the project's language and test framework; the principles don't change.

## Good Tests

**Integration-style**: Test through real interfaces, not test doubles of internal parts.

```
// GOOD: Tests observable behavior
test "user can checkout with valid cart":
    cart = create_cart()
    cart.add(product)
    result = checkout(cart, payment_method)
    assert result.status == "confirmed"
```

Characteristics:

- Tests behavior users/callers care about
- Uses public API only
- Survives internal refactors
- Describes WHAT, not HOW
- One logical assertion per test

## Bad Tests

**Implementation-detail tests**: Coupled to internal structure.

```
// BAD: Tests implementation details
test "checkout calls payment_service.process":
    mock_payment = mock(payment_service)
    checkout(cart, payment)
    assert mock_payment.process was called with (cart.total)
```

Red flags:

- Test doubles for internal collaborators
- Testing private members
- Asserting on call counts/order
- Test breaks when refactoring without behavior change
- Test name describes HOW not WHAT
- Verifying through external means instead of interface

```
// BAD: Bypasses interface to verify
test "create_user saves to database":
    create_user(name = "Alice")
    row = db.query("SELECT * FROM users WHERE name = 'Alice'")
    assert row exists

// GOOD: Verifies through interface
test "create_user makes user retrievable":
    user = create_user(name = "Alice")
    retrieved = get_user(user.id)
    assert retrieved.name == "Alice"
```

**Tautological tests**: Expected value restates the implementation, so the test passes by construction.

```
// BAD: Expected value is recomputed the way the code computes it
test "calculate_total sums line items":
    items = [{price: 10}, {price: 5}]
    expected = sum(item.price for item in items)
    assert calculate_total(items) == expected

// GOOD: Expected value is an independent, known literal
test "calculate_total sums line items":
    assert calculate_total([{price: 10}, {price: 5}]) == 15
```
