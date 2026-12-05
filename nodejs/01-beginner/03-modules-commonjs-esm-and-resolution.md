# Modules: CommonJS, ES Modules and Resolution

## Learning objectives

Node applications are assembled from modules. Module format affects syntax, loading, caching, interoperability, package boundaries and startup behavior. These details become important when maintaining large services, publishing libraries or migrating older applications.

By the end of this chapter, you should be able to:
- Explain the design differences between CommonJS (CJS) and ECMAScript Modules (ESM).
- Describe how Node determines a file's module format and resolves a specifier.
- Reason about module caching, initialization order and circular dependencies.
- Design package entry points and plan an incremental CJS-to-ESM migration.

## 1. Why modules exist

Modules provide boundaries for code organization, dependency declaration and encapsulation. A module can expose a public interface while keeping implementation details private. This reduces accidental coupling and makes code easier to test, replace and reason about.

Node has two major module systems:
- **CommonJS:** Node's historically established module system, using `require()` and `module.exports`.
- **ES modules:** the JavaScript standard module system, using `import` and `export`.

They are not just two spellings for the same operation. Their linking and evaluation models differ.

## 2. CommonJS loading model

A CommonJS file is executed inside a function wrapper. Conceptually, Node supplies parameters such as `exports`, `require`, `module`, `__filename` and `__dirname`. The wrapper gives each file its own module scope.

```js
// arithmetic.cjs
function add(a, b) {
  return a + b;
}

module.exports = { add };

// app.cjs
const { add } = require('./arithmetic.cjs');
console.log(add(4, 6)); // 10
```

The important detail is that `module.exports` is the value returned by `require()`. The local `exports` variable initially references the same object, which is why `exports.add = add` works. Reassigning `exports` alone does not replace `module.exports`.

```js
// Correct: replace the exported value
module.exports = function createClient() {};

// Not equivalent: this only reassigns the local alias
exports = function createClient() {};
```

### CJS cache and identity

Node resolves a module to a filename and caches the evaluated module. Requiring the same resolved module again normally returns the cached exports rather than executing its top-level code again. This is why a module-level singleton can be shared within one process.

Caching has consequences:
- Mutable exported objects can become shared mutable state.
- A module's initialization side effects generally run once per resolved cache entry.
- Different resolved paths can result in distinct module instances.
- Tests that mutate module-level state may leak state between test cases unless they isolate or reset it.

Do not treat the cache as a cross-process or distributed cache. Each Node process has its own module graph.

## 3. ESM linking and live bindings

ESM uses explicit imports and exports:

```js
// counter.mjs
export let count = 0;
export function increment() {
  count += 1;
}

// app.mjs
import { count, increment } from './counter.mjs';
increment();
console.log(count); // 1
```

An imported binding is read-only from the importing module's perspective, but it is a live binding to the exported value. When the exporting module updates `count`, importers observe the current value. This differs from destructuring a property from a CommonJS exports object, which copies the property value into a local variable.

ESM imports are statically analyzable. The runtime can link the module graph before evaluation, which supports reliable dependency analysis and tooling. ESM also supports top-level `await` in module context. This can be useful for asynchronous initialization, but it can delay evaluation of modules that depend on that module.

## 4. How Node determines module format

Node uses package scope and file extensions:
- `.mjs` explicitly identifies an ESM file.
- `.cjs` explicitly identifies a CommonJS file.
- `.js` is interpreted according to the nearest applicable `package.json` `type` field; package configuration and Node version behavior should be checked for the runtime you support.

Example package:

```json
{
  "type": "module",
  "exports": {
    ".": "./src/index.js",
    "./client": "./src/client.js"
  }
}
```

In this package, ordinary `.js` files are ESM. A legacy file that must remain CommonJS can use the `.cjs` extension.

Prefer explicitness at package boundaries. Avoid relying on ambiguous file-format inference in codebases that support multiple Node versions.

## 5. Resolution: from specifier to module

An import specifier such as `./service.js`, `node:fs` or `some-package` is not itself a file path. Node applies resolution rules based on the specifier type and module system.

```mermaid
flowchart TD
  A[Module specifier] --> B{Specifier kind?}
  B -->|node: built-in| C[Load Node built-in]
  B -->|relative or absolute| D[Resolve from importing module]
  B -->|bare package name| E[Find package in node_modules scope]
  D --> F[Determine file and module format]
  E --> G[Apply package exports and conditions]
  G --> F
  C --> H[Link or evaluate]
  F --> H
```

Use explicit file extensions for relative ESM imports. Package authors should use the `exports` field to define supported public entry points. This prevents consumers from importing internal files that the package does not promise to keep stable.

```json
{
  "name": "payment-client",
  "type": "module",
  "exports": {
    ".": "./dist/index.js",
    "./testing": "./dist/testing.js"
  }
}
```

A package can use conditional exports to provide different entry points for `import` and `require`, but dual packages need careful testing because consumers can accidentally load two copies of stateful code through separate entry points.

## 6. Circular dependencies

A cycle exists when module A depends on B and B depends on A. Cycles often reveal unclear ownership or tightly coupled design.

In CommonJS, modules are inserted into the cache before evaluation completes. If a cycle requires a module that is still being initialized, the importer can observe its partially populated exports object. The result may depend on assignment order.

ESM cycles are linked through live bindings. They can work correctly, but accessing a binding before its initialization can trigger a temporal-dead-zone error. ESM does not make circular architecture automatically safe.

Prefer extracting shared contracts or lower-level functions into a third module rather than relying on subtle initialization order.

## 7. Interoperability and migration

CommonJS and ESM can interoperate, but not every pattern maps directly. ESM can import CommonJS packages using Node's interoperability behavior; named export detection for CJS is not equivalent to native ESM named exports in every case. CommonJS loading of ESM has runtime-version constraints and asynchronous evaluation complicates synchronous `require()`.

A practical migration plan:
1. Upgrade and test the Node runtime first.
2. Identify CJS-only dependencies and native addons.
3. Add explicit module boundaries and tests.
4. Convert leaf modules before central entry points.
5. Replace `__dirname` and `__filename` assumptions with ESM-compatible URL/path handling where needed.
6. Validate test runners, build tools, scripts and deployment commands.
7. Monitor package duplication and startup behavior.

ESM equivalent of a file-relative directory:

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const filename = fileURLToPath(import.meta.url);
const dirname = path.dirname(filename);
```

## 8. Design guidance and common mistakes

- Do not mix `require` and `import` casually without understanding which loader is active.
- Avoid deep imports into package internals; use documented exports.
- Avoid top-level side effects that make module import order observable.
- Do not assume module cache state is shared across worker threads or processes.
- Keep modules focused and expose narrow interfaces.
- Be careful with dual-package publishing when modules hold singleton state, constructors or symbols.
- Test the package as an installed consumer, not only from its source repository.

## 9. Interview questions and answers

### 1. Are CommonJS and ESM only different syntaxes?

No. CJS uses a runtime `require()` call and a per-module wrapper; ESM has statically declared imports and exports with a linking phase and live bindings. Their caching, circular dependency behavior, evaluation timing and interoperability differ. The distinction matters when migrating services, publishing libraries or analyzing startup order.

### 2. What exactly does CommonJS cache?

Node caches a module record keyed by its resolved filename. Subsequent requires of that resolved module generally receive the cached exports object without rerunning its top-level code. The cache is process-local and path-sensitive. Shared mutable exports can therefore behave like a process singleton, but they are not shared across separate processes.

### 3. Why does assigning to exports not always export a function?

At module initialization, `exports` is an alias to `module.exports`. Mutating the aliased object works. Reassigning the local `exports` variable breaks the alias; consumers still receive `module.exports`. Assign to `module.exports` when replacing the exported value.

### 4. What is an ESM live binding?

An import refers to the export binding rather than copying its current value. If the exporting module updates an exported `let`, importers observe the updated value. The importer cannot assign to that binding. This enables cyclic graphs to share references while preserving module ownership of exported state.

### 5. Why can circular dependencies be dangerous?

They couple initialization order. In CJS, a module can receive partially initialized exports during a cycle. In ESM, bindings are linked but accessing one before initialization can throw. Cycles also make tests and refactoring harder because modules depend on each other's startup side effects. Extracting a shared abstraction often removes the cycle.

### 6. What is the purpose of package.json type?

It defines how Node interprets ordinary `.js` files within that package scope: `module` selects ESM and `commonjs` selects CJS. `.mjs` and `.cjs` provide explicit per-file formats. This lets a package choose a consistent module model while retaining explicit exceptions.

### 7. What does the exports field do?

It defines the public entry points consumers are allowed to resolve. It can expose a root API, named subpaths and conditional entry points. It protects internal file layout from becoming an accidental public contract and gives maintainers freedom to reorganize implementation files.

### 8. How would you migrate a large service from CJS to ESM?

Start with a supported runtime and dependency inventory. Convert isolated leaf modules, keep explicit CJS boundaries for incompatible dependencies, and update tests, scripts and build tooling. Test the package as deployed, not only in development. Watch for duplicated package instances and initialization changes. Migrate incrementally rather than rewriting all files at once.

## 10. Practical exercises

1. Implement a small library in CJS and ESM and compare the public API and import behavior.
2. Demonstrate CJS cache behavior by incrementing a module-level counter and requiring it twice.
3. Create a circular dependency in CJS, observe partial exports, then refactor to remove the cycle.
4. Publish a local package with an `exports` map and verify that an internal file cannot be imported by a consumer.
5. Convert a small CJS CLI to ESM, including file-relative path resolution and tests.

## Key takeaways

Module systems define loading and linking semantics, not just syntax. Understand the selected format, resolution boundary, cache behavior and initialization order. Explicit package exports and focused module interfaces make large Node codebases easier to evolve.

## Further reading

- [Node.js CommonJS modules](https://nodejs.org/api/modules.html)
- [Node.js ECMAScript modules](https://nodejs.org/api/esm.html)
- [Node.js packages and package exports](https://nodejs.org/api/packages.html)
- [MDN JavaScript modules](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Modules)
