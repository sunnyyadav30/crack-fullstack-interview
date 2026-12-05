# Installation, Project Setup and Development Workflow

## Learning objectives

Create reproducible Node.js projects and understand the role of npm, package metadata and development tooling.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Install a supported Node.js LTS release and verify `node --version` and `npm --version`. Use a version manager when projects require different runtime versions.
- `package.json` describes a package, scripts and dependency ranges. A lockfile records the resolved dependency graph; commit it for applications so CI and teammates install repeatable versions.
- Dependencies have runtime or development roles. Understand `dependencies`, `devDependencies`, semantic version ranges, `npm ci` versus `npm install`, and the security implications of dependency lifecycle scripts.
- Use environment variables for deployment-specific configuration. Validate required configuration at startup; never commit credentials.

## Internal working

```text
source + package.json + lockfile
             |
        npm ci (CI)
             |
     node_modules tree
             |
     npm run test/build
             |
       deploy artifact
```

## Practical example

```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test"
  }
}
```

## Production considerations and trade-offs

Prefer deterministic CI installs (`npm ci`), pinned runtime versions, small scripts and explicit configuration validation. Avoid depending on globally installed packages or undocumented local machine state.

## Interview questions

1. **What is the difference between `npm install` and `npm ci`?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why should a lockfile be committed for an application?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How would you make local, staging and production configuration consistent without committing secrets?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Create a minimal project with start, test and lint scripts; add a `.gitignore`; demonstrate a clean install in a fresh directory.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- npm docs: https://docs.npmjs.com/
- Node CLI: https://nodejs.org/docs/latest/api/cli.html
