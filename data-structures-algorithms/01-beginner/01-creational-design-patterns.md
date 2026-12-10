# Creational Design Patterns

Creational design patterns organize how objects are created. They help keep construction logic separate from the code that uses an object, especially when creation involves configuration, dependencies, validation, or multiple implementation choices.

This chapter covers three foundational creational patterns with **Node.js-first JavaScript implementations**:

1. Singleton
2. Builder
3. Factory Method

The examples use Node.js-style modules and backend scenarios. They are intentionally framework-independent so the patterns can be understood before applying them in Express, Fastify, NestJS, or another Node.js framework.

---

## 1. Singleton

### What problem does Singleton solve?

Singleton ensures that a class or module exposes one shared instance within a defined scope. It is useful when multiple parts of an application must coordinate through the same object, such as a configuration provider or a process-wide connection manager.

In Node.js, the module system already provides a common way to share an instance: a module is evaluated once per resolved module identity and its exports are cached. This often makes a dedicated Singleton class unnecessary.

### Node.js example: shared configuration module

```js
// config.js
class Config {
  constructor() {
    this.port = Number(process.env.PORT ?? 3000);
    this.environment = process.env.NODE_ENV ?? "development";
  }
}

module.exports = new Config();
```

```js
// server.js
const config = require("./config");

console.log(config.port);
console.log(config.environment);
```

```js
// health-check.js
const config = require("./config");

console.log(config.environment);
```

Both modules receive the same exported object for the same resolved module path in the same Node.js module context.

### Explicit Singleton class

```js
class Logger {
  static instance;

  constructor() {
    if (Logger.instance) {
      return Logger.instance;
    }

    this.createdAt = new Date();
    Logger.instance = this;
  }

  info(message) {
    console.log(`[INFO] ${message}`);
  }
}

module.exports = Logger;
```

```js
const Logger = require("./logger");

const first = new Logger();
const second = new Logger();

console.log(first === second); // true
```

This demonstrates the pattern explicitly. In production Node.js code, prefer the simpler module-export approach unless controlling construction through a class is important.

### Common interview questions

**Q1. What is the Singleton pattern?**

It is a creational pattern that restricts instantiation so consumers share one instance through a known access point.

**Q2. Does Node.js need a Singleton class to share an object between modules?**

Usually not. CommonJS caches a module after it is loaded, so exporting an object from a module is generally enough to share it among importers that resolve to that module instance.

**Q3. Is a Singleton guaranteed to be one instance across an entire Node.js application?**

No. The guarantee is scoped. Separate worker threads, processes, containers, isolated module contexts, or different resolved module identities can have separate instances. A module-level Singleton is not a distributed Singleton.

**Q4. Is a database connection pool a good Singleton candidate?**

A process-level connection pool is commonly created once and shared by request handlers. However, its lifecycle should be explicit: initialize it during application startup, reuse it, and close it during graceful shutdown. Do not assume a Singleton pattern automatically handles lifecycle or failure recovery.

**Q5. What are the disadvantages of Singleton?**

- It introduces shared mutable state and hidden dependencies.
- It can make unit tests order-dependent unless dependencies can be replaced.
- It can make lifecycle management difficult.
- It can create bottlenecks if all consumers mutate or contend over shared state.
- It does not coordinate state across processes or machines.

**Q6. How would you test code that depends on a Singleton?**

Prefer dependency injection so tests can provide a fake or isolated implementation. If a module-level instance is used, expose a deliberate configuration seam or reset mechanism for tests rather than relying on hidden global state.

### When to use it

Use a shared instance when the resource genuinely has process-level ownership and a clear lifecycle, such as application configuration, a logger, or a database pool.

Avoid using it as a default global state container. In multi-process or distributed systems, use an appropriate shared service or data store when coordination must cross process boundaries.

---

## 2. Builder

### What problem does Builder solve?

Builder separates the construction of a complex object from its final representation. It is useful when an object has many optional settings, when construction needs validation, or when a long positional constructor becomes difficult to understand.

### Node.js example: building an HTTP client configuration

```js
class HttpClientConfigBuilder {
  constructor() {
    this.config = {
      timeoutMs: 5000,
      retries: 0,
      headers: {},
    };
  }

  withBaseUrl(baseUrl) {
    this.config.baseUrl = baseUrl;
    return this;
  }

  withTimeout(timeoutMs) {
    this.config.timeoutMs = timeoutMs;
    return this;
  }

  withRetries(retries) {
    this.config.retries = retries;
    return this;
  }

  withHeader(name, value) {
    this.config.headers[name] = value;
    return this;
  }

  build() {
    if (!this.config.baseUrl) {
      throw new Error("baseUrl is required");
    }

    if (!Number.isInteger(this.config.timeoutMs) || this.config.timeoutMs <= 0) {
      throw new Error("timeoutMs must be a positive integer");
    }

    if (!Number.isInteger(this.config.retries) || this.config.retries < 0) {
      throw new Error("retries must be a non-negative integer");
    }

    return Object.freeze({
      ...this.config,
      headers: Object.freeze({ ...this.config.headers }),
    });
  }
}

const clientConfig = new HttpClientConfigBuilder()
  .withBaseUrl("https://api.example.com")
  .withTimeout(3000)
  .withRetries(2)
  .withHeader("accept", "application/json")
  .build();

console.log(clientConfig);
```

The builder provides readable, chainable construction and validates the configuration at the point where the final object is created.

### Why not use a plain object?

For a small configuration, a plain object is often better:

```js
const clientConfig = {
  baseUrl: "https://api.example.com",
  timeoutMs: 3000,
  retries: 2,
  headers: {
    accept: "application/json",
  },
};
```

A Builder is justified when construction has meaningful steps, conditional rules, validation, or reusable presets. Do not introduce it for every object.

### Common interview questions

**Q1. What is the Builder pattern?**

It is a creational pattern that constructs a complex object step by step while keeping construction details separate from the final object.

**Q2. When would you choose Builder over a constructor?**

Choose Builder when there are many optional parameters, construction rules, staged setup, or a need for readable method chaining. A simple constructor or object literal is preferable for small objects.

**Q3. Why do Builder methods commonly return `this`?**

Returning the current builder enables method chaining, so several configuration steps can be expressed in one readable sequence.

**Q4. What should the `build()` method do?**

It should validate required fields and cross-field constraints, then return the completed object. It should avoid exposing the builder's mutable internal state.

**Q5. How can you prevent callers from mutating the built object?**

Return a defensive copy and use an appropriate immutability strategy. `Object.freeze()` is shallow, so nested objects need separate freezing or a different immutable-data approach when deep immutability is required.

**Q6. Is Builder always better than an options object?**

No. In JavaScript, a named options object is concise and often sufficient. Builder adds value when the construction process itself is complex or needs a fluent API.

### When to use it

Use Builder for complex configuration objects, query construction, request specifications, or objects with multiple validated construction steps.

Avoid it when a plain object literal or options parameter is already clear.

---

## 3. Factory Method

### What problem does Factory Method solve?

Factory Method moves the decision about which concrete object to create behind a creation method. The calling code depends on a common interface or contract rather than directly constructing a specific implementation.

In JavaScript, interfaces are not enforced by the language at runtime. Implementations commonly follow the same method contract through convention, validation, or TypeScript types.

### Node.js example: notification providers

```js
class EmailNotifier {
  send(message) {
    console.log(`Sending email: ${message}`);
  }
}

class SmsNotifier {
  send(message) {
    console.log(`Sending SMS: ${message}`);
  }
}

class NotificationService {
  createNotifier(channel) {
    switch (channel) {
      case "email":
        return new EmailNotifier();
      case "sms":
        return new SmsNotifier();
      default:
        throw new Error(`Unsupported notification channel: ${channel}`);
    }
  }

  notify(channel, message) {
    const notifier = this.createNotifier(channel);
    notifier.send(message);
  }
}

const notifications = new NotificationService();

notifications.notify("email", "Your order has shipped.");
notifications.notify("sms", "Your verification code is 123456.");
```

The service uses the same `send()` contract without needing to know the concrete notifier class.

### Extensible registry-based variation

When implementations are registered dynamically, a registry can avoid a growing switch statement:

```js
class NotificationFactory {
  constructor() {
    this.providers = new Map();
  }

  register(channel, Provider) {
    this.providers.set(channel, Provider);
  }

  create(channel, options = {}) {
    const Provider = this.providers.get(channel);

    if (!Provider) {
      throw new Error(`Unsupported notification channel: ${channel}`);
    }

    return new Provider(options);
  }
}

class EmailNotifier {
  constructor({ from } = {}) {
    this.from = from;
  }

  send(message) {
    console.log(`Email from ${this.from}: ${message}`);
  }
}

const factory = new NotificationFactory();
factory.register("email", EmailNotifier);

const notifier = factory.create("email", { from: "no-reply@example.com" });
notifier.send("Your invoice is ready.");
```

In a real application, provider registration should be controlled by application composition/startup code. Avoid allowing untrusted requests to choose arbitrary module paths or load arbitrary classes.

### Common interview questions

**Q1. What is the Factory Method pattern?**

It defines a method for creating an object while allowing the concrete product type to be selected by the implementation or a specialized creator.

**Q2. What problem does it solve compared with calling `new` directly?**

It reduces coupling between consumers and concrete classes. Consumers use a common contract and delegate object creation to a dedicated method.

**Q3. What is the difference between a simple factory and Factory Method?**

A simple factory is commonly a function or class that selects and constructs an object based on input. The formal Factory Method pattern typically relies on creator implementations or overridable creation methods to let subclasses decide which product to instantiate. In everyday JavaScript discussions, the terms are sometimes used loosely, so clarify which structure is meant.

**Q4. How is Factory Method different from Abstract Factory?**

Factory Method focuses on creating a product through one creation method. Abstract Factory provides an interface for creating families of related products without specifying their concrete classes.

**Q5. How does Factory Method help with testing?**

The creation dependency can be replaced with a fake factory or test implementation. This allows consumers to be tested without constructing real external-service clients.

**Q6. When can a factory become an anti-pattern?**

When it only adds indirection around a trivial constructor, accumulates unrelated creation logic, or becomes a large conditional that must be edited for every new type. Use a small factory or registry only when it meaningfully centralizes variation.

### When to use it

Use Factory Method when object creation varies by configuration, environment, provider, or business rule, and consumers should not depend on concrete implementations.

Examples include notification providers, payment gateways, storage adapters, and parser implementations.

---

## Comparison

| Pattern | Main purpose | Node.js example |
|---|---|---|
| Singleton | Share one instance within a defined scope | Shared configuration or process-level connection pool |
| Builder | Construct a complex object step by step | Validated HTTP client configuration |
| Factory Method | Delegate selection and creation of a concrete implementation | Notification provider creation |

## Interview Takeaways

- Node.js module caching often provides a simpler module-level Singleton than a custom Singleton class.
- A Singleton is not shared automatically across worker threads, processes, containers, or machines.
- Builder is useful when construction has meaningful complexity; a plain options object is often enough.
- Factory Method reduces coupling to concrete classes by centralizing creation decisions.
- Design patterns are tools, not goals. Explain the problem, trade-offs, and why a simpler implementation is insufficient before choosing a pattern.

## Scope Note

This chapter intentionally focuses on Node.js implementation. If a pattern has a meaningful frontend application, that UI perspective will be documented separately in a supplementary UI chapter. It will not be mixed into this Node.js chapter.
