# Chapter 09: TypeScript Architecture and Real-World Application Patterns

## Learning Objectives
- Organize TypeScript applications around domain and dependency boundaries.
- Model API contracts, errors, and configuration safely.
- Distinguish compile-time types from runtime validation.
- Apply testing, dependency injection, and monorepo patterns.

## 1. Beginner: Organizing an Application

A maintainable project separates responsibilities rather than grouping every file by technical extension alone.

Example:
```text
src/
  domain/
    user.ts
  application/
    user-service.ts
  infrastructure/
    user-repository.ts
  presentation/
    user-controller.ts
```

- **Domain:** core entities, invariants, and business rules.
- **Application:** use cases and orchestration.
- **Infrastructure:** databases, queues, HTTP clients, and external systems.
- **Presentation:** HTTP routes, UI components, and input/output mapping.

The exact folder structure is less important than dependency direction and clear ownership.

## 2. Intermediate: Contracts and Runtime Validation

### Compile-time contract
```ts
type CreateUserInput = {
  email: string;
  displayName: string;
};
```
This type helps code that has already been checked. It does not prove incoming JSON is valid.

### Runtime validation
A schema library such as Zod can validate unknown data and infer a TypeScript type from the schema.

```ts
import { z } from "zod";

const CreateUserSchema = z.object({
  email: z.string().email(),
  displayName: z.string().min(1)
});

type CreateUserInput = z.infer<typeof CreateUserSchema>;

function parseCreateUser(input: unknown): CreateUserInput {
  return CreateUserSchema.parse(input);
}
```
Validation belongs at trust boundaries: HTTP bodies, query parameters, environment variables, database JSON, message queues, and uploaded files.

### Error modeling
```ts
type AppError =
  | { kind: "not-found"; resource: string }
  | { kind: "validation"; fields: Record<string, string> }
  | { kind: "conflict"; message: string };

type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E };
```
Discriminated unions make expected failure states explicit. Exceptions remain useful for unexpected failures and integration boundaries; choose a consistent policy.

## 3. Advanced: Dependency Injection and Testing

### Dependency inversion
```ts
interface UserRepository {
  findByEmail(email: string): Promise<User | undefined>;
  save(user: User): Promise<void>;
}

class RegisterUser {
  constructor(private readonly users: UserRepository) {}

  async execute(input: CreateUserInput): Promise<Result<User, AppError>> {
    const existing = await this.users.findByEmail(input.email);
    if (existing) return { ok: false, error: { kind: "conflict", message: "Email already used" } };

    const user = { id: crypto.randomUUID(), ...input };
    await this.users.save(user);
    return { ok: true, value: user };
  }
}
```
The use case depends on an interface rather than a concrete database implementation. A test can inject an in-memory fake.

### Testing layers
- Unit tests: domain logic and pure functions.
- Integration tests: database, HTTP client, filesystem, queue adapters.
- Contract tests: compatibility between service boundaries.
- End-to-end tests: important user workflows.

Type checking complements tests; it does not replace behavioral tests.

## 4. Expert: Production Architecture

### Type-safe configuration
Read environment variables as strings/possibly missing values, validate them once at startup, and pass a typed configuration object into the application. Do not scatter unchecked `process.env` access throughout business logic.

### Monorepos and shared contracts
A monorepo can share packages such as `domain`, `contracts`, and `ui`. Use explicit package exports and project references where they provide meaningful dependency/build boundaries. Avoid sharing internal implementation types across services when that couples independent deployments.

### Build and deployment
- Run type checking and tests in CI.
- Build artifacts using a reproducible toolchain.
- Validate configuration before accepting traffic.
- Keep source maps and declaration publishing decisions aligned with security and distribution needs.
- Ensure runtime validation and authorization occur server-side.

## 5. Real-World Applications
- A frontend form and backend endpoint sharing input contracts.
- A service that validates queue messages before processing.
- A domain service tested without a real database.
- A monorepo with reusable contracts and independent packages.
- Typed error responses that map consistently to HTTP status codes.

## 6. Trade-offs
- Shared types reduce duplication but can couple independently deployed services.
- Schema-first validation improves runtime safety but adds parsing and maintenance costs.
- Dependency injection improves testability but can become over-engineered.
- Layered architecture clarifies ownership but adds indirection for small applications.

## 7. Best Practices
- Validate untrusted data at boundaries.
- Keep domain logic independent of frameworks and databases.
- Use interfaces where they create useful substitution seams, not for every class by default.
- Model expected errors explicitly.
- Keep secrets and authorization decisions on trusted servers.
- Test behavior at multiple levels.

## 8. Common Mistakes
- Treating an interface as runtime validation.
- Sharing database entities directly as public API DTOs.
- Trusting client-side validation for security.
- Creating a generic repository abstraction that hides useful database capabilities.
- Overusing dependency injection containers for simple dependencies.
- Treating type tests as a substitute for runtime tests.

## 9. Interview Questions and Answers

**Q1. Why is TypeScript not enough to validate an API request?**  
Types are erased at runtime. External input must be parsed and validated using guards or a schema validator before business logic trusts it.

**Q2. What is schema-first validation?**  
A runtime schema defines allowed input and validation rules; a TypeScript type can be inferred from that schema so runtime and compile-time contracts stay aligned.

**Q3. What is the difference between DTO and domain entity?**  
A DTO is shaped for data transfer and may reflect API compatibility. A domain entity models business identity and invariants. Keeping them separate avoids leaking internal persistence or business structure.

**Q4. How do discriminated unions help error handling?**  
They enumerate expected error variants and allow exhaustive branching, making missing cases visible during type checking.

**Q5. Explain dependency inversion in a TypeScript service.**  
High-level use cases depend on abstractions such as a repository interface, while infrastructure supplies an implementation. This makes business logic testable without a live database.

**Q6. How would you test a service that depends on a database?**  
Inject a repository contract and use a fake/in-memory implementation for unit tests; use integration tests against a real test database to verify adapter behavior.

**Q7. Should frontend and backend share the same TypeScript types?**  
They can share stable API contracts or generated schemas, but should not automatically share internal domain or database models. Independent deployment and versioning may require explicit contract packages.

**Q8. How should environment variables be handled?**  
Treat them as untrusted strings, validate required values and formats at startup, then expose a typed immutable configuration object to the rest of the application.

**Q9. What is a Result type?**  
A discriminated union such as `{ ok: true; value: T } | { ok: false; error: E }` that makes expected success/failure outcomes explicit.

**Q10. Does a typed frontend guarantee secure input?**  
No. Clients are modifiable and can send arbitrary requests. Validate and authorize on the server.

**Q11. How would you avoid overengineering a small TypeScript application?**  
Start with cohesive modules and direct dependencies. Introduce layers, interfaces, dependency injection, or project references when there is a real need for substitution, testing, ownership, or build isolation.

**Q12. What should CI verify in a TypeScript repository?**  
At minimum, install reproducibly, type-check, run tests, lint as appropriate, and build. Add integration/contract checks and dependency/security checks based on the system's risk.

## 10. Practical Exercises
1. Separate a small user-registration feature into domain, application, and infrastructure layers.
2. Validate an HTTP payload from `unknown` using a runtime schema.
3. Model validation, conflict, and not-found errors as a discriminated union.
4. Unit-test a service using an in-memory repository fake.
5. Validate environment configuration at application startup.

## 11. Key Takeaways
- TypeScript improves internal contracts but cannot validate external runtime data.
- Architecture should protect domain rules from infrastructure details.
- Schema validation, tests, and server-side authorization complement static types.
- Share stable contracts carefully; avoid accidental coupling between services.

## Further Reading
- [Zod Documentation](https://zod.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Node.js Environment Variables](https://nodejs.org/en/learn/command-line/how-to-read-environment-variables-from-nodejs)
