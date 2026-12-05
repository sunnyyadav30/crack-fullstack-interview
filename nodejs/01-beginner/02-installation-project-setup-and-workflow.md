# Installation, Project Setup and Development Workflow

## Learning objectives

A production Node.js project is more than a JavaScript file and a command that starts it. Its runtime version, dependency graph, scripts, configuration, build output and CI environment together define whether the application can be reproduced and operated reliably.

After this chapter, you should be able to:
- Select and pin a Node.js runtime for a team and CI environment.
- Explain what npm resolves and records in a dependency tree.
- Distinguish package metadata, lockfiles, runtime dependencies and development tooling.
- Design project scripts and configuration validation.
- Build a reproducible local-to-CI workflow and reason about supply-chain risks.

## 1. Runtime installation and version policy

Node.js is distributed with the V8 JavaScript engine, Node core APIs and npm (in the standard distribution). For application development, prefer a supported LTS release unless a project has a justified requirement for another release line. LTS is a release policy, not a guarantee that every dependency or native addon will work without testing.

Check the actual binaries selected by the shell:

```bash
node --version
npm --version
which node       # macOS/Linux
where node       # Windows
```

A frequent team failure is having multiple Node installations and unknowingly invoking a different binary in a terminal, IDE, CI runner or container. Use a version manager locally and declare the intended version in repository metadata (for example, `.nvmrc`, `.node-version`, or the `engines` field). A container image can pin the runtime used for deployment. These mechanisms serve different purposes: a version file guides developer tooling, `engines` communicates compatibility to package managers, and a container image controls the deployed runtime.

Do not blindly pin an obsolete patch forever. Define an update policy: track supported releases, test upgrades in CI, and roll forward security fixes deliberately.

## 2. Project structure and package metadata

A small service might use:

```text
orders-api/
├── src/
│   ├── config/
│   ├── routes/
│   ├── services/
│   └── server.js
├── test/
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

`package.json` describes the package: name, version, scripts, dependency declarations, module format, entry points and compatibility metadata. It is not a complete record of the exact dependency tree. That is the lockfile's job.

```json
{
  "name": "orders-api",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22 <25" },
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test",
    "test:coverage": "node --test"
  }
}
```

The version range above is illustrative; choose a range matching the runtime policy actually tested by the project. `private: true` prevents accidental publication to the public npm registry. Scripts are run through npm's script environment, which places locally installed package executables on PATH. Prefer local project tooling over relying on a developer's globally installed CLI.

## 3. Dependency declarations and lockfiles

- `dependencies`: packages required by the application at runtime.
- `devDependencies`: packages used to develop, test, lint, type-check or build the application.
- `peerDependencies`: compatibility contract for a package that expects its consumer to provide another package (common in libraries and plugins).
- `optionalDependencies`: dependencies whose installation may fail without necessarily failing the overall install; application code must still handle their absence.

A declaration such as `^4.2.0` permits compatible updates under semantic-versioning rules; it does not mean npm will always install exactly 4.2.0. The lockfile records the concrete resolution, including transitive dependencies and integrity metadata. Commit the lockfile for deployable applications so local development and CI can reproduce the same graph.

`npm install` resolves and installs dependencies and may update the lockfile. `npm ci` is designed for clean automated installs: it requires a lockfile consistent with package metadata, removes an existing `node_modules` directory, and installs the locked graph without rewriting the lockfile. This makes it a strong default for CI. If the lockfile is stale, fix it intentionally with an install and commit the resulting diff; do not work around the mismatch by silently switching CI to a non-deterministic install.

The lockfile improves repeatability, not absolute reproducibility. Native modules can depend on operating system, CPU architecture, libc, compiler toolchain and install scripts. The Node version and platform still matter.

## 4. What happens during installation?

```mermaid
flowchart TD
  A[package.json + lockfile] --> B[npm resolves dependency graph]
  B --> C[fetch package tarballs]
  C --> D[verify integrity metadata]
  D --> E[extract packages]
  E --> F[run permitted lifecycle scripts]
  F --> G[node_modules ready]
  G --> H[tests / build / application]
```

The graph is not necessarily a flat list. npm may hoist compatible dependencies while retaining nested copies where versions conflict. Code should depend on declared package contracts, not assumptions about a particular physical `node_modules` layout.

Lifecycle scripts such as `preinstall`, `install`, `postinstall` and package-specific build hooks can execute code during installation. This is a supply-chain boundary: a compromised dependency can run code in the environment performing the install. Reduce exposure by reviewing dependency changes, using lockfiles and integrity checks, limiting CI credentials, and disabling install scripts where the dependency set permits it. Do not assume that a package is safe solely because it is popular.

## 5. Configuration and secrets

Separate deploy-time configuration from source code. Environment variables are strings, so parse and validate them at the application boundary rather than allowing arbitrary `process.env` reads throughout the codebase.

```js
// src/config/env.js
function required(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing required environment variable: ${name}`);
  return value;
}

function integer(name, fallback, min, max) {
  const raw = process.env[name];
  const value = raw === undefined ? fallback : Number(raw);
  if (!Number.isInteger(value) || value < min || value > max) {
    throw new Error(`Invalid ${name}: expected an integer from ${min} to ${max}`);
  }
  return value;
}

export const config = Object.freeze({
  port: integer('PORT', 3000, 1, 65535),
  databaseUrl: required('DATABASE_URL')
});
```

Fail fast during startup when required configuration is missing. This is preferable to accepting traffic and failing later on the first database request. Never commit real credentials, tokens or private keys. A local `.env` file may be convenient, but it should be ignored by Git; production secrets should come from a secret manager or the deployment platform's protected configuration facility.

## 6. Development, test and production workflows

A useful workflow makes the same commands available to every developer and to CI:

```bash
npm ci
npm test
npm run build
npm start
```

A CI pipeline should use a clean checkout, the declared runtime, deterministic dependency installation, tests, static checks and an artifact or image build. Deployment should promote a tested artifact rather than rebuilding different source under different, implicit conditions.

```mermaid
flowchart LR
  A[Commit] --> B[Clean CI checkout]
  B --> C[Install pinned runtime]
  C --> D[npm ci]
  D --> E[Lint / typecheck / test]
  E --> F[Build immutable artifact]
  F --> G[Deploy same artifact]
  G --> H[Health checks and monitoring]
```

Keep development conveniences out of the production startup path. For example, file watching is useful locally but should not be the process supervisor for a production service. Use the platform's process manager or orchestrator to restart crashed processes and manage replicas.

## 7. Common failure modes

| Failure | Why it happens | Better approach |
|---|---|---|
| Works locally, fails in CI | Different Node version, OS, environment or untracked dependency | Pin and test the runtime; use clean CI installs |
| Dependency versions drift | No lockfile or lockfile not used in CI | Commit lockfile and run `npm ci` |
| Secret appears in Git history | Configuration stored in source or committed env file | Rotate exposed secret; use secret management and prevent recurrence |
| Native addon fails after deploy | Different ABI, architecture or system libraries | Build/test for the target platform and runtime |
| Install is unexpectedly slow or unsafe | Lifecycle scripts and large dependency graph | Audit dependency changes; minimize packages and CI privileges |
| Production cannot start | Invalid config discovered only on first request | Validate required config before listening |

## 8. Production practices and trade-offs

- Keep the dependency graph small. Every dependency adds update, compatibility and security work.
- Use automated vulnerability alerts as signals for investigation, not as a substitute for assessing exploitability and reachability.
- Separate build-time tools from runtime dependencies when packaging the service.
- Record the Node version, package-manager version and build metadata in deployment diagnostics.
- Test upgrades with representative integration tests, not only a successful install.
- Prefer an immutable container or deployment artifact for repeatable releases.

There is no universally correct package-manager or monorepo layout. Choose based on workspace needs, team familiarity, native dependency constraints and CI support. The invariant is that a new checkout can be built and tested using documented, automated steps.

## 9. Interview questions and answers

### 1. Why commit package-lock.json?

It records the concrete resolved dependency tree, including transitive package versions and integrity information. Without it, two installs using the same broad semver declarations can resolve different versions at different times. For an application, committing the lockfile makes code review and CI installs more repeatable. It does not by itself guarantee bit-for-bit reproducibility across operating systems or native build environments.

### 2. What is the difference between npm install and npm ci?

`npm install` is the normal dependency-management command: it resolves declared ranges and can update the lockfile. `npm ci` is intended for clean automated installs: it requires package metadata and lockfile to agree, removes existing `node_modules`, installs the locked versions and does not rewrite the lockfile. CI generally benefits from `npm ci` because an inconsistent lockfile fails visibly instead of being silently repaired.

### 3. Does a lockfile guarantee identical installations everywhere?

No. It locks package resolution, but native packages may compile differently or require platform-specific binaries. Node ABI, operating system, architecture, libc and lifecycle scripts can affect the result. Pin the runtime and build environment as well, and test on the deployment target.

### 4. What is the difference between dependencies and devDependencies?

Runtime dependencies are needed by the deployed application. Development dependencies support authoring, tests, linting and builds. The distinction affects production installation and packaging, but it is not a security boundary: build tools can execute code in CI, and some applications need build output generated by development dependencies before runtime.

### 5. Why validate environment variables at startup?

Environment variables are untyped strings and may be absent or malformed. Central validation converts them into a typed configuration object and fails before the service accepts traffic. This produces a clear deployment error instead of a delayed, request-specific failure.

### 6. How should a team handle Node.js version upgrades?

Declare a supported runtime range, pin the version used by CI and deployment, track the Node release schedule, and test upgrades in a branch or staged environment. Run unit, integration and performance-sensitive tests, inspect native addon compatibility and roll out with observability and rollback options.

### 7. What risks do package lifecycle scripts introduce?

They can execute arbitrary package code during installation, potentially with the permissions and credentials of the CI runner. A compromised package can exfiltrate secrets or alter build output. Mitigations include reviewing dependency changes, minimizing CI permissions, using lockfiles and integrity checks, and disabling scripts when safe for the dependency set.

### 8. How do you make a Node service reproducible for a new engineer?

Document and pin the runtime, commit package metadata and lockfile, provide one clean install command, validate required configuration, automate tests and build steps, and avoid hidden global tools or machine-specific state. A clean clone in CI should exercise the same process.

## 10. Practical exercises

1. Create a Node project with start, test and build scripts. Clone it into a clean directory and reproduce the setup using only the README instructions.
2. Change a dependency range, inspect the lockfile diff, and explain why the resolved version changed or stayed the same.
3. Deliberately remove a required environment variable and verify the process exits before opening its listening socket.
4. Add a native dependency and compare installation behavior across two supported platforms. Document any ABI or toolchain assumptions.
5. Design a CI workflow that installs the declared Node version, runs `npm ci`, tests the application and packages an immutable deployment artifact.

## Key takeaways

A reliable Node.js project makes its runtime, dependency graph, configuration and build process explicit. Reproducibility comes from the combination of a lockfile, a controlled runtime and platform, automated clean installs, validated configuration and a tested deployment artifact—not from any single npm command.

## Further reading

- [Node.js releases](https://nodejs.org/en/about/previous-releases)
- [Node.js CLI documentation](https://nodejs.org/api/cli.html)
- [npm package.json](https://docs.npmjs.com/cli/configuring-npm/package-json)
- [npm package-lock.json](https://docs.npmjs.com/cli/configuring-npm/package-lock-json)
- [npm ci](https://docs.npmjs.com/cli/commands/npm-ci)
- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
