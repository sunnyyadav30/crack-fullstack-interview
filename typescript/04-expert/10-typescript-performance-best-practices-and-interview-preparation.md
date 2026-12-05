# Chapter 10: TypeScript Performance, Best Practices and Interview Preparation

## Learning Objectives
- Diagnose slow TypeScript type checking and build pipelines.
- Design type APIs that remain understandable and scalable.
- Avoid unsafe assertions, widening surprises, and declaration complexity.
- Prepare for senior-level TypeScript interviews using trade-off reasoning.

## 1. Beginner: Safe Defaults

- Enable `strict` and address diagnostics rather than suppressing them globally.
- Prefer `unknown` at trust boundaries and narrow before use.
- Avoid broad `any`, unsafe casts, and non-null assertions.
- Keep types close to the domain concepts they describe.
- Use runtime schemas for external data.

A type system is most valuable when contracts are trustworthy. If every boundary is cast to a desired type, the compiler cannot protect the application.

## 2. Intermediate: Inference and API Design

### Widening and narrowing
```ts
let status = "pending";        // string (widened)
const fixedStatus = "pending"; // literal "pending"

const statuses = ["pending", "paid"]; // string[]
const exact = ["pending", "paid"] as const; // readonly tuple of literals
```
Use annotations or `as const` when literal precision is part of the contract, but avoid freezing every local value's type unnecessarily.

### Safer boundaries
```ts
function parsePort(value: unknown): number {
  if (typeof value !== "string" && typeof value !== "number") {
    throw new Error("Port must be text or number");
  }
  const port = Number(value);
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error("Invalid port");
  }
  return port;
}
```

### Library API design
- Prefer stable, minimal public types.
- Avoid exposing implementation-only generic machinery.
- Make defaults and nullability explicit.
- Use overloads only when they improve the call-site contract.
- Consider declaration compatibility and semantic versioning when changing exported types.

## 3. Advanced: Type Checker Performance

Common sources of slow checking:
- Huge unions and intersections.
- Deeply recursive conditional types.
- Repeated expansion of complex mapped types.
- Very large inferred types leaking through public APIs.
- Circular or overly broad module dependencies.
- Expensive declaration files from dependencies.

Practical diagnostics:
```bash
npx tsc --extendedDiagnostics
npx tsc --generateTrace trace-output
```
Use diagnostics and traces to identify the expensive part before changing types. Strategies include naming intermediate types, reducing union growth, simplifying recursive transformations, adding explicit public return types, and splitting project boundaries where appropriate.

### Declaration performance
Library declarations are part of the consumer's compilation workload. Keep exported types comprehensible, avoid enormous inferred signatures, and test a representative consumer project.

## 4. Expert: Sustainable Type Design
- Treat public types as versioned API surface.
- Prefer composition and discriminated unions to broad optional bags.
- Avoid leaking `any` from third-party declarations.
- Use branded types only where domain distinction prevents real classes of bugs.
- Keep type-level computation proportional to the value it provides.
- Use `satisfies` when validating an expression against a contract while preserving its more specific inferred type.

```ts
type Route = "home" | "users" | "settings";
const paths = {
  home: "/",
  users: "/users",
  settings: "/settings"
} satisfies Record<Route, string>;
```
The `satisfies` operator checks compatibility without replacing the expression's inferred type with the target type.

### Safe evolution
When changing a library's exported types:
1. Identify consumers and supported compiler versions.
2. Add a type-level regression test.
3. Determine whether the change is source-breaking even if runtime behavior is unchanged.
4. Document migration steps and version appropriately.
5. Test declaration output in a consumer fixture.

## 5. Real-World Applications
- Improving a monorepo with slow type checking.
- Publishing stable TypeScript SDKs.
- Migrating legacy `any` boundaries safely.
- Designing typed configuration and event contracts.
- Reviewing API changes for source compatibility.

## 6. Trade-offs
- More explicit types can stabilize APIs but increase maintenance.
- Complex type-level APIs can provide precision but slow editor feedback.
- `skipLibCheck` may reduce build time but hides some dependency issues.
- Strictness catches defects but may require staged migration in legacy systems.
- Branded types improve domain distinction but require controlled constructors/conversion boundaries.

## 7. Best Practices
- Measure type-check performance before optimizing.
- Keep public types simple and intentional.
- Prefer `satisfies` for checked configuration literals when preserving inference matters.
- Use type assertions only at narrow, justified boundaries.
- Add compile-time tests for exported utility types and public APIs.
- Run type checking in CI even when a bundler performs transpilation.

## 8. Common Mistakes
- Adding `any` or `@ts-ignore` instead of understanding a diagnostic.
- Building recursive utility types for cases a simple mapped type can solve.
- Exporting enormous inferred types unintentionally.
- Treating a type-only breaking change as harmless.
- Optimizing compiler settings without measuring.
- Assuming a successful type check proves runtime correctness.

## 9. Interview Questions and Answers

**Q1. How do you improve TypeScript compiler performance?**  
Measure first with extended diagnostics or a trace. Then reduce expensive recursive/conditional types and giant unions, simplify public inferred types, review dependency declarations, and establish sensible project boundaries.

**Q2. What is type widening?**  
A literal value may be generalized to a broader type, such as a mutable `let` initialized with a string becoming `string` rather than the exact literal. Use a literal annotation or `as const` when precision is required.

**Q3. What does the `satisfies` operator do?**  
It checks that an expression conforms to a target type while retaining the expression's more specific inferred type, unlike a direct annotation that gives the variable the target type.

**Q4. When is `any` acceptable?**  
At carefully isolated interoperability or migration boundaries where no better type is available, with a plan to contain it. Prefer `unknown` when values must be validated.

**Q5. What is the danger of type assertions?**  
They can make an invalid assumption appear correct to the checker without changing or validating the runtime value.

**Q6. How can a type-only change be breaking?**  
Consumers may rely on assignability, generic inference, exported names, or declaration structure. A change can break downstream compilation even when emitted JavaScript is identical.

**Q7. What is a branded type and when is it useful?**  
A branded type intersects a base type with a unique marker to distinguish semantically different values such as UserId and OrderId. It is useful when accidental interchange is a risk, but values must enter through trusted constructors/validators.

**Q8. Why avoid deeply recursive conditional types in public APIs?**  
They can be hard to understand, trigger compiler instantiation limits, and slow editor feedback for every consumer.

**Q9. Does `skipLibCheck` make an application type-safe?**  
No. It skips checking declaration files and can hide dependency type problems. It is a performance trade-off, not a correctness guarantee.

**Q10. How do you safely evolve a TypeScript library?**  
Treat declarations as public API, add compile-time tests and consumer fixtures, assess assignability/inference changes, document migrations, and release with appropriate semantic versioning.

**Q11. How would you reduce `any` in a mature codebase?**  
Inventory and prioritize boundaries, replace external `any` with `unknown`, add runtime validation, type shared contracts, migrate modules incrementally, and track suppressions rather than mass-casting everything.

**Q12. What is the difference between compile-time safety and runtime correctness?**  
Compile-time safety checks consistency of typed source under the declared assumptions. Runtime correctness also depends on external data, environment, concurrency, business rules, and actual execution; tests and runtime validation are still required.

**Q13. How would you explain a complex type to a teammate?**  
Start with the domain problem and an example input/output, show a simpler equivalent if possible, name intermediate types, explain edge cases, and consider whether the type should be replaced with a simpler API.

**Q14. What would you review before approving a new generic utility?**  
Whether it preserves a useful relationship, handles unions/nullability appropriately, has bounded complexity, has positive and negative type tests, and makes consumer code simpler.

## 10. Practical Exercises
1. Use `satisfies` to validate a route configuration while preserving literal keys.
2. Compare inferred and explicitly annotated public return types.
3. Run `tsc --extendedDiagnostics` on a sample project and interpret the output.
4. Design compile-time tests for a generic utility with valid and invalid cases.
5. Review a library API for unsafe `any`, complex public types, and source-breaking changes.

## 11. Key Takeaways
- Type checker performance should be measured, not guessed.
- Public types are part of a library's compatibility surface.
- `unknown`, narrowing, runtime validation, and narrow assertions create safer boundaries.
- Clear types are more valuable than clever types.
- Static checking complements tests and runtime correctness; it does not replace them.

## Further Reading
- [TypeScript Performance](https://github.com/microsoft/TypeScript/wiki/Performance)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [TypeScript 4.9: satisfies](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html)
