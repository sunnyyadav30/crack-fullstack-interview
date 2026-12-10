# Intermediate Design Patterns: Structural and Behavioral Patterns

This chapter covers six commonly used structural and behavioral design patterns in Node.js applications. Focus on recognizing when a pattern reduces coupling or makes change safer—not on applying patterns everywhere.

All examples use JavaScript on Node.js and are intentionally framework-independent.

## 1. Adapter Pattern

### Problem it solves

An Adapter makes an existing interface compatible with the interface expected by your code. It is useful when integrating third-party SDKs, legacy modules, or services that expose different method names or data formats.

### Example: Normalize payment providers

Your application expects every payment provider to expose `charge({ amount, currency, customerId })`, but a provider SDK uses a different API.

```js
class StripeSdk {
  async createCharge({ amountInCents, currencyCode, customer }) {
    return {
      id: "ch_123",
      status: "succeeded",
      amount: amountInCents,
    };
  }
}

class StripePaymentAdapter {
  constructor(stripeSdk) {
    this.stripeSdk = stripeSdk;
  }

  async charge({ amount, currency, customerId }) {
    const result = await this.stripeSdk.createCharge({
      amountInCents: Math.round(amount * 100),
      currencyCode: currency,
      customer: customerId,
    });

    return {
      transactionId: result.id,
      successful: result.status === "succeeded",
      amount: result.amount / 100,
    };
  }
}

async function processPayment(paymentProvider, payment) {
  return paymentProvider.charge(payment);
}

const adapter = new StripePaymentAdapter(new StripeSdk());

processPayment(adapter, {
  amount: 49.99,
  currency: "USD",
  customerId: "customer-42",
}).then(console.log);
```

### When to use

- Integrating multiple providers behind one application interface.
- Replacing a legacy module without changing all callers.
- Translating external API response formats into internal domain models.

### Trade-offs and pitfalls

- Adds an abstraction and another place to debug.
- Keep provider-specific details inside the adapter; do not leak SDK types into business logic.
- Do not create an adapter that merely renames one method when no compatibility problem exists.
- Be explicit about units, error mapping, retries, and provider-specific status semantics.

**Interview questions**

1. What problem does Adapter solve that Strategy does not?
2. Where would you place an adapter in a layered Node.js service?
3. How would you normalize different provider errors without losing useful diagnostic details?
4. How would you test an adapter without calling the real third-party API?

---

## 2. Facade Pattern

### Problem it solves

A Facade provides a simpler, cohesive entry point over a set of lower-level components. It hides orchestration complexity from callers.

### Example: Checkout facade

```js
class InventoryService {
  async reserve(items) {
    return { reservationId: "reservation-1", items };
  }
}

class PaymentService {
  async charge(payment) {
    return { paymentId: "payment-1", status: "paid" };
  }
}

class OrderService {
  async create({ items, paymentId, reservationId }) {
    return { orderId: "order-1", items, paymentId, reservationId };
  }
}

class CheckoutFacade {
  constructor({ inventory, payments, orders }) {
    this.inventory = inventory;
    this.payments = payments;
    this.orders = orders;
  }

  async checkout({ items, payment }) {
    const reservation = await this.inventory.reserve(items);

    try {
      const charge = await this.payments.charge(payment);

      return await this.orders.create({
        items,
        paymentId: charge.paymentId,
        reservationId: reservation.reservationId,
      });
    } catch (error) {
      // A real implementation should release the reservation.
      throw error;
    }
  }
}

const checkout = new CheckoutFacade({
  inventory: new InventoryService(),
  payments: new PaymentService(),
  orders: new OrderService(),
});

checkout.checkout({
  items: [{ sku: "book-1", quantity: 1 }],
  payment: { token: "payment-token" },
}).then(console.log);
```

### When to use

- Exposing a straightforward application service over several domain services.
- Simplifying a complex SDK or subsystem for common use cases.
- Keeping controllers or route handlers thin by moving orchestration into an application-level service.

### Trade-offs and pitfalls

- A Facade should simplify access, not become a giant service containing all business rules.
- Be careful with partial failure. The example's comment is not a complete rollback strategy; real checkout workflows may need compensating actions, idempotency, and durable workflow state.
- Keep lower-level services available when callers genuinely need advanced operations.

**Interview questions**

1. How is Facade different from Adapter?
2. Should a Facade own business logic or delegate to domain services?
3. How would you handle payment success followed by order creation failure?
4. How can you prevent the Facade from becoming a God Object?

---

## 3. Decorator Pattern

### Problem it solves

A Decorator adds behavior to an object while preserving its interface. It allows optional behavior to be composed without creating many subclasses.

### Example: Add logging and timing to a service

```js
class UserService {
  async getUser(userId) {
    return { id: userId, name: "Asha" };
  }
}

function withLogging(service, logger) {
  return {
    async getUser(userId) {
      logger.info({ userId }, "Fetching user");
      try {
        return await service.getUser(userId);
      } catch (error) {
        logger.error({ userId, error }, "Failed to fetch user");
        throw error;
      }
    },
  };
}

function withTiming(service, metrics) {
  return {
    async getUser(userId) {
      const startedAt = performance.now();
      try {
        return await service.getUser(userId);
      } finally {
        metrics.observe("user_service_duration_ms", performance.now() - startedAt);
      }
    },
  };
}

const logger = {
  info: (...args) => console.log("INFO", ...args),
  error: (...args) => console.error("ERROR", ...args),
};
const metrics = { observe: console.log };

const baseService = new UserService();
const loggedService = withLogging(baseService, logger);
const instrumentedService = withTiming(loggedService, metrics);

instrumentedService.getUser("user-123").then(console.log);
```

### Composition order matters

Decorators wrap one another. The order can affect what is measured, logged, cached, or retried. In the example, timing wraps logging, so its duration includes the logging decorator's work.

### When to use

- Logging, metrics, tracing, caching, authorization checks, or retry behavior around a stable interface.
- Composing optional cross-cutting behavior.
- Extending behavior without modifying a class you do not own.

### Trade-offs and pitfalls

- Too many wrappers can make call flow difficult to trace.
- Preserve the original contract: return values, errors, async behavior, and method binding.
- Avoid silently swallowing errors or changing semantics.
- Consider whether middleware or framework-native interceptors are a clearer fit.

**Interview questions**

1. How is Decorator different from inheritance?
2. Why does decorator order matter?
3. How would you implement caching as a decorator while avoiding stale data?
4. What problems can occur if a decorator changes error or return-value semantics?

---

## 4. Composite Pattern

### Problem it solves

Composite lets clients treat individual objects and groups of objects uniformly through a shared interface. It is useful for hierarchical structures.

### Example: File-system-like size calculation

```js
class File {
  constructor(name, size) {
    this.name = name;
    this.size = size;
  }

  getSize() {
    return this.size;
  }
}

class Directory {
  constructor(name) {
    this.name = name;
    this.children = [];
  }

  add(child) {
    this.children.push(child);
  }

  getSize() {
    return this.children.reduce(
      (total, child) => total + child.getSize(),
      0
    );
  }
}

const root = new Directory("root");
const documents = new Directory("documents");

documents.add(new File("resume.pdf", 120));
documents.add(new File("notes.txt", 30));
root.add(documents);
root.add(new File("photo.jpg", 500));

console.log(root.getSize()); // 650
```

Both `File` and `Directory` expose `getSize()`. A directory can contain either files or other directories.

### When to use

- Organization charts and nested categories.
- Menus, document trees, and file-system-like structures.
- Nested product bundles or permission groups.
- Recursive evaluation of hierarchical structures.

### Trade-offs and pitfalls

- A shared interface may expose operations that do not make sense for every node.
- Validate tree ownership and prevent accidental cycles if the structure must be a tree.
- Deep recursion can exceed the JavaScript call stack for very deep hierarchies; use iterative traversal when depth is unbounded.
- Decide whether mutation is allowed and how parent/child references are maintained.

**Interview questions**

1. How does Composite simplify client code?
2. What is the difference between a tree and a general graph in this context?
3. How would you prevent cycles in a mutable composite structure?
4. When would a simple nested data structure be enough without implementing Composite classes?

---

## 5. Strategy Pattern

### Problem it solves

Strategy encapsulates interchangeable algorithms behind a common contract. The caller chooses a strategy without needing to know its internal implementation.

### Example: Shipping cost calculation

```js
const shippingStrategies = {
  standard({ weightKg }) {
    return weightKg * 5;
  },

  express({ weightKg }) {
    return 15 + weightKg * 8;
  },

  sameDay({ weightKg, distanceKm }) {
    return 30 + weightKg * 10 + distanceKm * 0.5;
  },
};

function calculateShipping(order, strategyName) {
  const strategy = shippingStrategies[strategyName];

  if (!strategy) {
    throw new Error(`Unsupported shipping strategy: ${strategyName}`);
  }

  return strategy(order);
}

console.log(
  calculateShipping({ weightKg: 2, distanceKm: 10 }, "express")
); // 31
```

### When to use

- Multiple pricing, ranking, routing, validation, or serialization algorithms.
- Replacing long conditional branches with independently testable behavior.
- Selecting behavior by configuration or runtime context.

### Trade-offs and pitfalls

- A strategy registry can become a large collection; organize it by domain.
- Validate external strategy names and never let untrusted input directly select arbitrary executable code.
- Do not use Strategy when there is only one stable algorithm and no realistic variation.
- Keep the strategy contract small and consistent.

**Interview questions**

1. How is Strategy different from State?
2. When would you choose Strategy over a switch statement?
3. How would you add a new strategy without modifying existing callers?
4. How would you test every strategy and ensure they satisfy the same contract?

---

## 6. Observer Pattern

### Problem it solves

Observer establishes a one-to-many relationship: when a subject emits an event or changes state, registered observers are notified. Node.js uses event-driven patterns extensively.

### Example: A small event publisher

```js
class EventPublisher {
  constructor() {
    this.listeners = new Map();
  }

  on(eventName, listener) {
    if (!this.listeners.has(eventName)) {
      this.listeners.set(eventName, new Set());
    }

    this.listeners.get(eventName).add(listener);

    // Return an unsubscribe function.
    return () => this.off(eventName, listener);
  }

  off(eventName, listener) {
    const listeners = this.listeners.get(eventName);
    if (!listeners) return;

    listeners.delete(listener);

    if (listeners.size === 0) {
      this.listeners.delete(eventName);
    }
  }

  emit(eventName, payload) {
    const listeners = this.listeners.get(eventName);
    if (!listeners) return;

    // Snapshot protects iteration if listeners subscribe/unsubscribe while emitting.
    for (const listener of [...listeners]) {
      listener(payload);
    }
  }
}

const events = new EventPublisher();

const unsubscribe = events.on("user.created", (user) => {
  console.log("Send welcome email to", user.email);
});

events.on("user.created", (user) => {
  console.log("Create analytics profile for", user.id);
});

events.emit("user.created", {
  id: "u-1",
  email: "user@example.com",
});

unsubscribe();
```

### Node.js EventEmitter

For ordinary in-process events, Node.js provides `node:events`:

```js
const { EventEmitter } = require("node:events");

const userEvents = new EventEmitter();

function onUserCreated(user) {
  console.log("User created:", user.id);
}

userEvents.on("user.created", onUserCreated);
userEvents.emit("user.created", { id: "u-1" });
userEvents.off("user.created", onUserCreated);
```

Important EventEmitter behavior:

- Listeners are invoked synchronously in registration order when `emit()` is called.
- An `async` listener returns a Promise, but `emit()` does not await it.
- An emitted `'error'` event with no error listener can throw.
- Remove listeners when their lifecycle ends to avoid leaks and duplicate handling.
- EventEmitter is process-local; it is not a durable message broker and does not distribute events across Node.js processes.

### When to use

- Decoupling in-process modules that react to the same event.
- Domain events within a process.
- Notifications, metrics hooks, and lifecycle events.

### Trade-offs and pitfalls

- Event-driven flows can make control flow harder to follow.
- Decide how listener failures are handled; one synchronous throw can interrupt ordinary EventEmitter emission.
- Do not assume asynchronous listeners have completed when `emit()` returns.
- For reliable cross-process workflows, use a durable broker or queue and design for retries, idempotency, and duplicate delivery.

**Interview questions**

1. How does Observer relate to Node.js EventEmitter?
2. Does EventEmitter wait for async listeners?
3. What happens when an EventEmitter emits an unhandled `error` event?
4. How do you prevent listener leaks?
5. When should you use a message broker instead of an in-process event emitter?

---

## 7. Pattern Comparison

| Pattern | Category | Main intent | Typical Node.js use |
|---|---|---|---|
| Adapter | Structural | Convert one interface into another | Third-party SDK integration |
| Facade | Structural | Simplify access to a subsystem | Application service orchestration |
| Decorator | Structural | Add behavior around an object | Logging, metrics, caching |
| Composite | Structural | Treat leaf and group uniformly | Nested categories or file trees |
| Strategy | Behavioral | Swap algorithms behind a contract | Pricing or routing rules |
| Observer | Behavioral | Notify subscribers of events | In-process domain events |

### Common interview distinctions

- **Adapter vs Facade:** Adapter makes an incompatible interface usable; Facade gives a simpler interface to a subsystem.
- **Decorator vs Adapter:** Decorator preserves the component contract while adding behavior; Adapter changes the exposed interface to match a target contract.
- **Strategy vs Observer:** Strategy selects an algorithm; Observer broadcasts notifications to subscribers.
- **Strategy vs State:** Strategy represents a replaceable algorithm; State changes behavior based on an object's current state and often owns state transitions.
- **Composite vs Decorator:** Composite represents part-whole hierarchies; Decorator wraps one object to add responsibilities.

## 8. Senior-Level Scenario Questions

1. Your Node.js service supports three payment providers with different SDK contracts. How would you isolate provider-specific request, response, and error formats?
2. A checkout endpoint coordinates inventory, payment, order creation, and notifications. Where would you use a Facade, and how would you handle partial failures?
3. A service needs logging, metrics, caching, and retry behavior. Would you use Decorators, middleware, or a framework interceptor? Explain the trade-offs and composition order.
4. Your product catalog has nested categories and bundles. How would Composite represent it, and how would you prevent cycles or excessive recursion?
5. Shipping rules change frequently by region and customer tier. How would you design a Strategy registry that is testable and safe against invalid configuration?
6. A module emits `order.created` and several listeners perform side effects. What happens if one listener fails? What if the process crashes after emitting?
7. Your application runs in multiple Node.js worker processes. Why is EventEmitter insufficient for cross-process notification?
8. A codebase has a Facade that now contains dozens of unrelated operations. How would you identify and refactor the design without creating unnecessary abstractions?

## 9. Practical Implementation Exercises

- [ ] Create adapters for two shipping-provider APIs that expose different request and response formats.
- [ ] Build a checkout Facade over inventory, payment, and order services; document failure and compensation behavior.
- [ ] Add logging and timing decorators to a service while preserving its return values and errors.
- [ ] Model nested folders and files using Composite; implement both recursive and iterative size calculation.
- [ ] Implement three pricing strategies and test them against a shared contract.
- [ ] Use EventEmitter to publish an in-process domain event; test unsubscribe behavior and listener failures.

## Key Takeaways

- Structural patterns organize relationships between objects; behavioral patterns organize communication and responsibilities.
- Adapter is about compatibility; Facade is about simplification.
- Decorator adds behavior without changing the wrapped contract.
- Composite models part-whole hierarchies.
- Strategy makes algorithms interchangeable.
- Observer decouples event producers from subscribers, but in-process events are not durable distributed messaging.
- In senior interviews, explain why the pattern is justified, what complexity it adds, and what failure modes it does not solve.
