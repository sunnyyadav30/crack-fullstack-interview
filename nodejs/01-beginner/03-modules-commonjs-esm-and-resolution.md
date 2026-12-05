# Modules: CommonJS, ES Modules and Resolution

## Learning objectives

Understand Node's module systems, loading behavior, resolution and interoperability.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- CommonJS uses `require()` and `module.exports`; ECMAScript Modules use static `import` and `export`. Node supports both, with package configuration and file extensions influencing interpretation.
- CommonJS modules are wrapped and evaluated when loaded; their exports are cached by resolved filename. Requiring the same resolved module generally returns the cached exports object.
- ESM has a static module structure, live bindings and an asynchronous-capable linking model. `package.json` fields such as `type`, plus `.mjs` and `.cjs`, help determine module format.
- Resolution considers relative paths, package exports, package boundaries and installed dependencies. Circular dependencies can expose partially initialized CommonJS exports; ESM cycles have different live-binding semantics.

## Internal working

```text
import / require
      |
 resolve specifier
      |
 determine module format
      |
 link / evaluate module
      |
 cache module record
      |
 expose exports to caller
```

## Practical example

```js
// math.mjs
export const add = (a, b) => a + b;

// app.mjs
import { add } from './math.mjs';
console.log(add(2, 3)); // 5
```

## Production considerations and trade-offs

Use one module system consistently where possible. Define explicit package entry points with `exports`; avoid deep imports into another package's private files. Be deliberate when mixing ESM and CommonJS.

## Interview questions

1. **Compare CommonJS and ESM beyond syntax.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **What does module caching mean, and when can it surprise you?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How do circular dependencies behave in CommonJS?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How would you migrate a large CommonJS service incrementally?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Create equivalent CommonJS and ESM modules, inspect their resolution behavior, and construct a small circular dependency to observe initialization.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Node modules: https://nodejs.org/api/modules.html
- ECMAScript modules: https://nodejs.org/api/esm.html
