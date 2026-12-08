# When to Use Test Doubles

"Mock" here means any test double: mock, stub, fake, or spy. Use whatever the project's stack provides. Prefer a hand-written fake or an in-memory implementation over a framework-generated mock when practical.

Use test doubles at **system boundaries** only:

- External services (payment, email, third-party APIs)
- Databases (sometimes - prefer a real test database)
- Time/randomness
- File system, network, processes (sometimes)

Don't use test doubles for:

- Your own classes/modules
- Internal collaborators
- Anything you control

## Designing for Testability

At system boundaries, design interfaces that are easy to substitute. The mechanism varies by language (constructor parameters, function arguments, interfaces/protocols/traits, module-level wiring, a DI container); the goal is the same.

**1. Inject dependencies**

Pass external dependencies in rather than creating them internally. Configuration and credentials are also dependencies: don't read them from global state (environment, config files) deep inside the logic.

```
// Easy to substitute
function process_payment(order, payment_client):
    return payment_client.charge(order.total)

// Hard to substitute
function process_payment(order):
    client = new StripeClient(read_env("STRIPE_KEY"))
    return client.charge(order.total)
```

**2. Prefer one narrow operation per method over a generic request method**

Define a specific operation for each external capability instead of one generic function with conditional logic. Express it however the language does it: an interface/protocol/trait with one method per operation, a class, or a record of functions.

```
// GOOD: Each operation is independently substitutable
interface Api:
    get_user(id)
    get_orders(user_id)
    create_order(data)

// BAD: Substituting requires conditional logic inside the double
interface Api:
    request(method, endpoint, options)
```

The narrow-operation approach means:
- Each double returns one specific shape
- No conditional logic in test setup
- Easier to see which operations a test exercises
- Type safety per operation, where the language has types
