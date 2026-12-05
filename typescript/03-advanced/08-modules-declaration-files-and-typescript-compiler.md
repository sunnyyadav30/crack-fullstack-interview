# Chapter 08: Modules, Declaration Files and TypeScript Compiler

## Learning Objectives
- Organize TypeScript code with ES modules and type-only imports.
- Understand module resolution, declaration files, and augmentation.
- Explain compiler configuration and the major compiler stages.
- Use project references and incremental compilation appropriately.

## 1. Modules

A file with a top-level import or export is treated as a module. Files without imports/exports may be treated as scripts and share global scope, depending on configuration.

```ts
// math.ts
export function add(a: number, b: number) {
  return a + b;
}

// app.ts
import { add } from "./math.js";
console.log(add(2, 3));
```
The source extension in imports depends on module system and tooling. Node's modern ESM workflows commonly use `.js` specifiers in TypeScript source so emitted JavaScript resolves correctly.

### Type-only imports and exports
```ts
import type { User } from "./models.js";
export type { User };
```
Type-only imports are erased and clarify that a symbol is needed only for checking. They help avoid accidental runtime dependencies.

## 2. Resolution and Declarations

### Module resolution
TypeScript resolves an import by considering the configured module-resolution strategy, package metadata, file extensions, and path mappings. Common strategies include `NodeNext` for Node's ESM/CommonJS rules and `Bundler` for bundler-oriented applications.

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```
A TypeScript `paths` mapping helps the compiler resolve imports; it does not automatically rewrite runtime import paths. Configure the bundler or runtime to understand matching aliases.

### Declaration files
A `.d.ts` file describes the types of JavaScript code without providing implementation.

```ts
// legacy-library.d.ts
declare module "legacy-library" {
  export function connect(url: string): Promise<void>;
}
```

Ambient declarations can describe global variables, modules, or external libraries. Prefer installing accurate package-provided types or maintained `@types` packages over hand-written declarations.

### Module augmentation and namespaces
Module augmentation extends an existing module's declarations, often to add plugin metadata. It changes the type view, not the runtime library.

Namespaces group names and remain useful in certain declaration or legacy script scenarios, but ES modules are the default choice for modern application code.

## 3. Compiler Configuration and Pipeline

Useful compiler options:
- `strict`: enables strict family of checks.
- `target`: JavaScript syntax level for output.
- `module`: module format emitted/understood.
- `moduleResolution`: how imports are resolved.
- `declaration`: emit `.d.ts` files.
- `sourceMap`: emit source maps.
- `noEmit`: check without output.
- `isolatedModules`: flags constructs unsafe for single-file transpilers.
- `skipLibCheck`: skips checking declaration files, potentially hiding library type conflicts.

### Compilation pipeline
```mermaid
flowchart TD
  A[Source and tsconfig] --> B[Parsing]
  B --> C[Binding: symbols and scopes]
  C --> D[Type checker]
  D --> E[Diagnostics]
  D --> F[Emitter]
  F --> G[JS, declarations, source maps]
```

The compiler builds syntax and symbol information, checks assignability and inference, then emits configured outputs. Transpilers may implement only part of this pipeline; a fast transpile step is not necessarily a type check.

## 4. Large Projects

### Project references
Project references split a large codebase into buildable TypeScript projects. They support dependency-aware builds and declaration boundaries.

```json
{
  "files": [],
  "references": [
    { "path": "./packages/domain" },
    { "path": "./packages/api" }
  ]
}
```

Use `tsc --build` to build referenced projects. Incremental compilation can reuse build information between runs. Establish clear package boundaries and avoid circular project dependencies.

### Diagnostics
Useful commands:
```bash
npx tsc --noEmit
npx tsc --showConfig
npx tsc --traceResolution
npx tsc --listFiles
npx tsc --build --verbose
```
For slow projects, inspect compiler diagnostics, dependency graphs, declaration complexity, and repeated type instantiation before changing architecture.

## 5. Real-World Applications
- Sharing domain types across packages.
- Typing untyped JavaScript dependencies.
- Publishing libraries with declaration files.
- Maintaining monorepos with project references.
- Integrating TypeScript with Node, bundlers, and test tools.

## 6. Trade-offs
- Path aliases improve readability but require runtime/tooling alignment.
- Declaration files enable typed JS interoperability but can become stale.
- `skipLibCheck` speeds builds but may hide dependency declaration issues.
- Project references improve boundaries and incremental builds but add configuration overhead.

## 7. Best Practices
- Match `module` and `moduleResolution` to the actual runtime.
- Keep runtime alias configuration synchronized with TypeScript paths.
- Prefer ES modules over namespaces for application architecture.
- Publish declaration files that match the shipped JavaScript.
- Use project references when package boundaries and build scale justify them.

## 8. Common Mistakes
- Assuming `paths` rewrites emitted imports.
- Using `NodeNext` without understanding package `type` and file extensions.
- Writing ambient declarations that claim more than a library actually guarantees.
- Treating `skipLibCheck` as a fix for incompatible application types.
- Assuming a transpile-only build performs full type checking.

## 9. Interview Questions and Answers

**Q1. What makes a TypeScript file a module?**  
A top-level import or export makes it a module with its own scope. A file without either may be treated as a script/global file depending on project settings.

**Q2. What is the difference between `import` and `import type`?**  
`import type` is explicitly type-only and erased from emitted JavaScript. A regular import may be needed at runtime, depending on the symbol and compiler settings.

**Q3. What is a declaration file?**  
A `.d.ts` file describes the type surface of JavaScript code without containing its implementation.

**Q4. What is module augmentation?**  
It extends an existing module's declarations, commonly to add types for a plugin or library extension. It does not add runtime functionality.

**Q5. What does `paths` do in tsconfig?**  
It provides compiler module-resolution aliases. It does not automatically rewrite emitted specifiers or configure the runtime/bundler.

**Q6. `NodeNext` vs `Bundler` resolution?**  
`NodeNext` models Node's package and ESM/CommonJS resolution rules. `Bundler` models common bundler behavior and is intended for bundler-managed applications.

**Q7. What does `declaration: true` do?**  
It emits declaration files describing the public types of the compiled modules, useful when publishing libraries.

**Q8. What does `isolatedModules` check?**  
It flags constructs that cannot be safely transpiled by tools that process each file independently without full program type information.

**Q9. What is `skipLibCheck`?**  
It skips type checking of declaration files. It can speed builds, but it may conceal conflicting or invalid types in dependencies.

**Q10. What are project references?**  
A mechanism for splitting a TypeScript codebase into dependent projects, enabling clearer boundaries and incremental builds with build mode.

**Q11. How would you diagnose an import that works in the editor but fails in production?**  
Check the actual runtime's module rules, package metadata, file extensions, emitted specifier, bundler aliases, and TypeScript resolution trace. Compiler path aliases alone do not configure runtime resolution.

**Q12. Why separate transpilation from type checking?**  
Some bundlers transpile quickly without the full TypeScript checker. CI should run a dedicated type-check step so type errors are not missed.

## 10. Practical Exercises
1. Split a small application into two ES modules with type-only imports.
2. Configure a path alias and make it work in both TypeScript and the chosen runtime/bundler.
3. Write a declaration file for a tiny untyped JavaScript module.
4. Enable declaration and source-map output and inspect generated files.
5. Create two referenced projects and build them with `tsc --build`.

## 12. Module Resolution in Real Projects

TypeScript's module resolver must agree with the environment that eventually loads the emitted JavaScript. The same import can behave differently under Node.js ESM, CommonJS, or a bundler.

| Environment | Typical configuration direction |
|---|---|
| Modern Node.js ESM application | `module: "NodeNext"` and `moduleResolution: "NodeNext"` |
| Bundler-managed frontend | `moduleResolution: "Bundler"` with a compatible module target |
| Library published for multiple consumers | Build and test the module formats and declaration entry points the package promises |

Do not copy one configuration into every repository. Check the package's `type` field, file extensions, `exports` map, build tool, test runner, and production runtime.

### Package entry points

A package may expose separate JavaScript and type entry points through package metadata. The `exports` field controls which package subpaths consumers can import. A package that works through a local relative path may fail when consumed by package name if its export map is incomplete.

When publishing a library:
1. Build the JavaScript files.
2. Emit declaration files that correspond to those files.
3. Define supported package entry points.
4. Test importing the package from a separate consumer project.
5. Test both supported module systems if the package claims to support both.

### Verbatim module syntax

With `verbatimModuleSyntax`, TypeScript makes the distinction between type-only and runtime imports more explicit. This helps avoid surprising import elision and makes emitted module behavior easier to reason about.

```ts
import type { User } from './user.js';
import { createUser } from './user.js';

export type { User };
export { createUser };
```

Use type-only imports when a symbol is needed only for checking. Use a value import when runtime code must execute or a value must be referenced.

## 13. Declaration File Design

A declaration file is a contract. If it claims a function always returns a valid user but the JavaScript implementation can return null, consumers receive false confidence.

A good declaration should:
- Match actual runtime behavior.
- Model optional and nullable values accurately.
- Avoid broad `any` types when a safer generic or `unknown` is possible.
- Expose only supported public APIs.
- Be tested against real consumer examples.

Module declarations and global augmentations should be scoped narrowly. An ambient declaration can make the compiler accept an import, but it does not install a package or implement a missing runtime function.

## 11. Key Takeaways
- Modules define file-level boundaries; type-only imports avoid runtime dependencies.
- Declaration files describe JavaScript APIs for the type checker.
- Module resolution must match the actual execution environment.
- Project references and diagnostics help scale and troubleshoot large codebases.

## Further Reading
- [Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html)
- [Declaration Files](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
