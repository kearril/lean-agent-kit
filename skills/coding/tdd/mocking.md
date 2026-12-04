# When to Mock

*Examples below use lightweight JavaScript to illustrate language-agnostic dependency boundaries; apply the same principles in any language.*

Mock or swap with an in-memory fake at **system boundaries** only:

- External third-party APIs (payment, email, etc.) — mock at the injected port
- Your own remote services across a network boundary — inject a port (production transport vs in-memory fake adapter)
- Databases & file systems — prefer a local test stand-in (embedded DB, temp dir, in-memory FS) before mocking
- Time and randomness

Do not mock:

- In-process classes, modules, or pure helpers you own
- Internal collaborators inside the same process

## Designing for Mockability

At system boundaries, design interfaces that are easy to substitute:

**1. Use dependency injection**

Pass external dependencies in rather than constructing them internally:

```javascript
// Easy to substitute
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// Hard to substitute
function processPayment(order) {
  const client = new StripeClient(env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. Prefer domain-specific operations over generic pass-through clients**

Create explicit operations for each external action instead of one generic dispatcher (e.g. raw HTTP/SQL/RPC client) that requires conditional branching inside test doubles:

```javascript
// GOOD: Each operation is independently substitutable
const userStore = {
  getUser: (id) => client.get(`/users/${id}`),
  getOrders: (userId) => client.get(`/users/${userId}/orders`),
  createOrder: (data) => client.post("/orders", data),
};

// BAD: Substitutes require conditional routing inside the mock
const userStore = {
  request: (endpoint, options) => client.send(endpoint, options),
};
```

Domain-specific ports mean:

- Each double returns one concrete shape
- No conditional logic in test setup
- Clear visibility into which external operations a test exercises
- Stronger compile-time checking per operation
