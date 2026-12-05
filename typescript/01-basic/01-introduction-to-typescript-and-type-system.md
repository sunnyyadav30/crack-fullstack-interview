# Chapter 01: Introduction to TypeScript and the Type System

## Learning Objectives
- Explain what TypeScript adds to JavaScript and what it does not change.
- Understand static checking, inference, compilation, and the development workflow.
- Configure a small TypeScript project and interpret compiler diagnostics.
- Distinguish compile-time guarantees from runtime behavior.

## 1. Beginner: TypeScript Fundamentals

### What is TypeScript?
TypeScript is a programming language built on JavaScript that adds a static type system and tooling support. TypeScript source is checked by the compiler and normally transformed into JavaScript that a JavaScript runtime can execute.

```ts
function greet(name: string): string {
  return `Hello, ${name}`;
}

greet("Ada");
// greet(42); // Type error during development/build
```

The type annotation is used by the checker; it is not a runtime validator.

### TypeScript vs JavaScript
| Concern | JavaScript | TypeScript |
|---|---|---|
| Execution | Runs in JS engines | Usually compiled/transformed to JS first |
| Types | Dynamic runtime types | Static checking plus JS runtime types |
| Type annotations | Not part of standard JS syntax | Supported and erased from emitted JS |
| Runtime validation | Application responsibility | Still application responsibility |
| Tooling | Strong ecosystem | Adds type-aware navigation/refactoring |

TypeScript is a superset in the practical sense that ordinary JavaScript is generally valid TypeScript, though compiler settings and type-checking can expose unsafe assumptions.

### Static checking and inference
Static checking analyzes code without executing it. Inference means the compiler derives types from expressions when explicit annotations are unnecessary.

```ts
const count = 3;          // inferred as literal 3 in this const binding
let total = count + 2;    // inferred as number
const names = ["Ada"];   // inferred as string[]
```

Annotate public boundaries and complex intent; let inference handle obvious local values.

## 2. Intermediate: Compiler and Development Workflow

### What does tsc do?
The TypeScript compiler performs several conceptual stages:
1. Reads source files and compiler configuration.
2. Parses source into syntax structures.
3. Binds declarations and scopes.
4. Checks types and reports diagnostics.
5. Emits JavaScript, declaration files, and/or source maps when configured.

```mermaid
flowchart TD
  A[.ts source files] --> B[Parse]
  B --> C[Bind symbols and scopes]
  C --> D[Type checking]
  D --> E{Diagnostics?}
  E -->|Yes| F[Report errors]
  E -->|No or emit despite errors| G[JavaScript output]
  G --> H[JavaScript runtime]
```

Type checking and emitting are related but distinct. A build can be configured to emit despite diagnostics; production pipelines should explicitly fail when type checking fails.

### Install and run
```bash
npm install --save-dev typescript
npx tsc --init
npx tsc --noEmit
npx tsc
```

A minimal project:
```text
src/
  index.ts
tsconfig.json
package.json
```

Example configuration:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

The correct module and resolution settings depend on the runtime, bundler, and package configuration. Do not copy a Node configuration blindly into a browser bundler project.

### ECMAScript relationship
JavaScript language features are standardized through ECMAScript. TypeScript tracks and supports JavaScript features while adding type syntax and compiler-specific capabilities. A TypeScript target controls which JavaScript syntax is downleveled; it does not polyfill missing runtime APIs.

## 3. Advanced: Type System Boundaries

### Types are erased
```ts
interface User { id: string; name: string }

function display(user: User) {
  return user.name;
}
```
The emitted JavaScript contains the function but not the interface. Therefore this does not validate JSON received from an API.

```ts
const payload: unknown = JSON.parse(input);
if (
  typeof payload === "object" &&
  payload !== null &&
  "name" in payload &&
  typeof payload.name === "string"
) {
  console.log(payload.name);
}
```

For complex external data, use a runtime schema validator and treat parsed data as untrusted until validated.

### Structural type system
Compatibility is generally based on the shape of values, not their declared class or interface name.

```ts
type HasId = { id: string };
const record = { id: "u-1", label: "Ada" };
const item: HasId = record; // compatible: it has the required structure
```

### Benefits and limitations
**Benefits:** earlier defect detection, safer refactoring, editor assistance, clearer contracts, better API modeling.

**Limitations:** compilation and type design add complexity; types can be bypassed with assertions or `any`; runtime data remains untrusted; advanced types can slow builds.

## 4. Expert: Project-Level Type Safety

- Enable `strict` early; relaxing strictness later across a large codebase is expensive.
- Treat compiler configuration as part of architecture and review it like source code.
- Run type checking in CI independently of bundling when the bundler transpiles without checking.
- Use project references for larger multi-package codebases where incremental builds matter.
- Keep runtime validation at trust boundaries: HTTP requests, environment variables, database JSON, message queues, and files.

## 5. Real-World Applications
- Shared contracts between frontend and backend packages.
- Safer refactoring of large applications.
- Typed SDKs and reusable libraries.
- Catching mismatched function arguments and incomplete state handling before deployment.

## 6. Trade-offs
| Choice | Advantage | Cost |
|---|---|---|
| Explicit annotations | Clear contracts | More syntax and possible duplication |
| Inference | Less boilerplate | Inferred public API may be less intentional |
| Strict mode | Stronger guarantees | Requires modeling nullability and edge cases |
| Compile-only transpilation | Fast builds | Type errors may escape unless checked separately |

## 7. Best Practices
- Use strict compiler settings for new projects.
- Keep TypeScript and runtime versions/tooling aligned.
- Run `tsc --noEmit` (or an equivalent type-check script) in CI.
- Prefer inference for local variables and explicit types for public contracts.
- Validate untrusted runtime data; never assume a type annotation validates it.

## 8. Common Mistakes
- Believing TypeScript types exist at runtime.
- Assuming `target` adds polyfills.
- Using `any` to silence every diagnostic.
- Assuming a successful bundler build means type checking passed.
- Copying `tsconfig.json` without understanding the runtime/module system.

## 9. Interview Questions and Answers

**Q1. What is TypeScript?**  
TypeScript is JavaScript with a static type system and compile-time tooling. It is generally transformed into JavaScript before execution.

**Q2. Does TypeScript run in the browser or Node.js directly?**  
Browsers and Node.js execute JavaScript. A toolchain typically compiles or transpiles TypeScript to JavaScript first. Some development tools execute TS through a loader, but the runtime still ultimately executes JavaScript semantics.

**Q3. Is TypeScript statically typed or dynamically typed?**  
Its source is statically checked, while the emitted program retains JavaScript's dynamic runtime behavior. The type system does not insert universal runtime checks.

**Q4. What is type inference?**  
The checker derives a type from usage and initial values, such as inferring `string` from `let name = "Ada"`.

**Q5. What happens to interfaces and type aliases after compilation?**  
They are erased because they are compile-time constructs. They do not create runtime objects or validators.

**Q6. Does TypeScript guarantee that an API response matches an interface?**  
No. The response must be validated at runtime. A generic such as `fetchJson<User>()` is only a compile-time assertion unless the implementation validates the payload.

**Q7. What is the difference between `tsc` and a bundler?**  
`tsc` understands TypeScript types and can type-check and emit. Bundlers primarily resolve dependencies and package/transpile assets; many do not perform full type checking.

**Q8. What does `strict: true` do?**  
It enables a family of stricter checks, including strict null checking and strict function-related checks. It is a baseline for safer code, not a proof of correctness.

**Q9. Does `target: "ES2022"` make older browsers support every ES2022 API?**  
No. Target controls syntax transformation. Runtime APIs may require polyfills or feature detection.

**Q10. When would you use `unknown` instead of `any`?**  
At untrusted boundaries or when the type is not yet known. `unknown` forces validation/narrowing before operations, while `any` disables checking.

**Q11. Why might CI need a separate type-check command?**  
A fast transpiler or bundler can strip TypeScript syntax without checking types. A separate `tsc --noEmit` step catches type errors reliably.

**Q12. How would you introduce TypeScript into an existing JavaScript codebase?**  
Start with tooling and strictness goals, migrate leaf modules and shared contracts, type public boundaries, enable checks incrementally where needed, and avoid a mass conversion that obscures behavior changes.

## 10. Practical Exercises
1. Create a TypeScript project with `strict: true` and a `src/index.ts`.
2. Add a typed function and intentionally pass an invalid argument; observe the diagnostic.
3. Compile a file containing an interface and inspect emitted JavaScript to see type erasure.
4. Parse a JSON string as `unknown` and safely narrow one property.
5. Add a CI script that runs type checking separately from the production build.

## 11. Key Takeaways
- TypeScript checks source statically but JavaScript executes at runtime.
- Inference reduces annotation noise; explicit types document important contracts.
- Types are erased and cannot validate external data.
- Compiler configuration and CI type checking are essential parts of a reliable project.

## Further Reading
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
