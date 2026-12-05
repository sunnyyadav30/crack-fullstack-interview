# Chapter 01: Introduction to Next.js and Project Setup

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain what Next.js is and how it builds on React.
- Identify the problems a framework can solve beyond rendering components.
- Describe the major capabilities of Next.js without confusing framework features with React features.
- Create a new App Router project with TypeScript.
- Navigate the important files and folders in a generated project.
- Build a small page using a layout, page component, and reusable component.
- Run the development server and create a production build.
- Explain, at a high level, what happens when a browser requests a Next.js page.
- Configure environment variables safely and distinguish server-only values from public values.
- Know where to find version-specific information in the official documentation.

## 1. Introduction to Next.js

### 1.1 What is Next.js?

**Next.js is a React framework for building web applications.** React provides the component model used to describe user interfaces. Next.js adds an application structure and a set of integrated capabilities around React, including routing, rendering options, server-side functionality, asset optimization, and production tooling.

A framework is different from a UI library. A UI library primarily gives you building blocks. A framework also provides conventions for how an application is organized and how common application tasks are handled.

For example, React helps you create a component:

```tsx
function Welcome() {
  return <h1>Welcome</h1>;
}
```

Next.js gives that component a place in an application. In the App Router, a file named `app/page.tsx` defines the UI for the root route. The framework also knows how to compose that page with layouts, load the route, and prepare it for the browser.

Next.js does not replace React, JavaScript, HTML, or CSS. It builds on them.

### 1.2 Why was Next.js introduced?

A browser application needs more than components. A production application also has to solve problems such as:

- **Routing:** How does a URL map to a screen?
- **Rendering:** Where and when should the UI be rendered?
- **Data access:** How does a page obtain the data it needs?
- **Backend interaction:** Where should trusted server-side work happen?
- **Performance:** How are scripts, images, fonts, and navigation handled?
- **Operations:** How is the application built, configured, and deployed?

A team can assemble separate libraries and infrastructure to solve these concerns. That can work well, but the team must choose the tools, integrate them, and maintain the boundaries between them.

Next.js provides an integrated set of conventions and features for these common needs. This reduces the amount of application infrastructure a team must assemble itself. It does not remove the need to understand the underlying browser, React, HTTP, security, and deployment concepts.

### 1.3 React vs Next.js

| Concern | React | Next.js |
|---|---|---|
| Primary role | UI library | React framework |
| Components | Provides components and rendering APIs | Uses React components |
| Routing | Does not prescribe a built-in application router | Provides file-system routing |
| Rendering | Supports client rendering and server-related React capabilities | Integrates rendering approaches into an application framework |
| Backend endpoints | Not a complete backend framework | Provides server-side features such as Route Handlers |
| Project conventions | Flexible; the team chooses its structure | Provides conventions such as the App Router |
| Build and deployment | Depends on the chosen toolchain and platform | Provides framework-aware build output and deployment integrations |

A React application can be built without Next.js. For example, a client-rendered React application can use a separate router, API server, and build tool. Next.js is useful when its integrated routing, server rendering, server-side code, and optimization features match the needs of the product.

**Important:** Next.js is not automatically the right choice for every interface. A small embedded widget or an existing client-side application may not need a full-stack framework.

### 1.4 What Next.js provides

The following are broad capability areas. Each will be studied in detail in later chapters.

| Capability | What it helps with |
|---|---|
| App Router | Organizes routes using folders and special files |
| Layouts | Shares UI such as navigation across related pages |
| Server and Client Components | Places rendering and interactivity on appropriate sides of the server/client boundary |
| Data fetching | Loads data as part of server-rendered application work or from the browser when appropriate |
| Rendering strategies | Supports different ways to produce and deliver UI |
| Route Handlers | Exposes HTTP endpoints from the application |
| Server Actions / Server Functions | Supports server-side mutations initiated by application UI |
| Metadata | Defines page metadata for browsers and search engines |
| Image and font tooling | Helps deliver visual assets efficiently |
| Build tooling | Compiles and prepares the application for deployment |

Do not try to master every capability in this introductory chapter. The goal is to understand the framework's role and create a working project.

## 2. How a Next.js Application Fits Together

### 2.1 A simplified architecture

A typical Next.js application has a browser-facing UI, framework-managed routing and rendering, and server-side application code. It may also communicate with databases or external services.

```mermaid
flowchart TD
    U[User] --> B[Browser]
    B -->|HTTP request| N[Next.js application]
    N --> R[Routing and rendering]
    R --> C[React components]
    R --> S[Server-side application code]
    S --> D[(Database or external services)]
    D --> S
    C --> H[HTML and React payload]
    S --> H
    H -->|HTTP response| B
    B --> UI[Rendered interface]
```

This is a conceptual diagram, not a promise that every request follows one identical execution path. The exact work depends on the route, rendering configuration, cache state, deployment platform, and whether the user is navigating to a page or requesting another resource.

### 2.2 The App Router

The App Router is Next.js's file-system router. Files and folders under the `app` directory define route segments and UI conventions.

For example:

```text
app/
├── layout.tsx
├── page.tsx
├── about/
│   └── page.tsx
└── products/
    └── page.tsx
```

This structure defines:

| File | URL | Purpose |
|---|---|---|
| `app/page.tsx` | `/` | Home page |
| `app/about/page.tsx` | `/about` | About page |
| `app/products/page.tsx` | `/products` | Products page |
| `app/layout.tsx` | Shared around child routes | Root layout |

The file-system router is based on conventions. A folder name alone does not necessarily create a publicly accessible page; special files such as `page.tsx` and `route.ts` give a segment its behavior. Routing is covered in Chapter 02.

### 2.3 Server and Client Components: first look

In the App Router, components are Server Components by default. A Server Component is rendered as part of server-side React work. It is suitable for UI that does not need browser-only interaction.

A component that needs browser event handlers, state, effects, or browser APIs must be a Client Component. The `'use client'` directive marks a client entry point.

```tsx
// app/page.tsx
export default function Page() {
  return <h1>This page can be rendered on the server.</h1>;
}
```

A small interactive component can be marked as a client entry point:

```tsx
// app/components/counter.tsx
'use client';

import { useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((current) => current + 1)}>
      Clicked {count} times
    </button>
  );
}
```

The directive does not mean that the component is never pre-rendered on the server. It establishes a client boundary so the component can use client-side React features and be included in the client bundle. The distinction, serialization boundary, and composition patterns are covered in Chapter 03.

## 3. Prerequisites and Development Environment

Before creating a project, make sure the development environment is ready.

### 3.1 Required knowledge

You should be comfortable with:

- HTML elements and document structure.
- CSS fundamentals.
- JavaScript, including modules, functions, and asynchronous code.
- React components, props, JSX, and basic Hooks.
- Using a terminal and installing packages with a package manager.

Next.js builds on React. If components, props, and JSX are unfamiliar, study the React beginner chapters first.

### 3.2 Install Node.js

Next.js 16.5 documentation lists **Node.js 20.9 or later** as the minimum requirement. Use a supported Node.js release and check the requirement again when upgrading Next.js.

Verify your installation:

```bash
node --version
npm --version
```

A version manager such as nvm, fnm, or Volta can help teams use a consistent Node.js version across projects. The specific tool is a team choice.

### 3.3 Choose a package manager

Common options include:

- npm
- pnpm
- Yarn
- Bun

Use the package manager already adopted by your team when joining an existing project. In a new project, choose one and commit its lockfile. Avoid mixing package managers in the same project because that can create inconsistent dependency resolution.

The commands in this chapter use **npm**.

## 4. Create Your First Next.js Project

### 4.1 Use create-next-app

The official project generator is `create-next-app`. It creates the initial project structure and can configure TypeScript, linting, styling, the App Router, and other options.

Run:

```bash
npx create-next-app@latest my-next-app
```

The CLI asks configuration questions. For this learning track, choose:

- TypeScript: Yes
- Linter: ESLint (or the linter your team standardizes on)
- Tailwind CSS: choose based on the project; this chapter's examples use plain CSS
- Code inside a `src/` directory: either choice is valid; examples below assume no `src/` directory
- App Router: Yes
- Import alias: keep the default `@/*` unless your project needs another alias

The recommended defaults offered by the CLI can change between releases. Read the prompts rather than assuming that an old screenshot or tutorial describes the current defaults.

If you want the recommended defaults without interactive prompts, the official documentation currently demonstrates:

```bash
npx create-next-app@latest my-next-app --yes
```

That command uses the CLI's current defaults and saved preferences. If you need a specific project configuration, use the interactive prompts or explicit CLI options instead.

### 4.2 Start the development server

Move into the project and start it:

```bash
cd my-next-app
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

The development server watches your source files and provides a development-oriented feedback loop. When you edit a page, the browser can receive the update without requiring you to manually rebuild the application each time.

Stop the server with `Ctrl+C` in the terminal.

### 4.3 Inspect installed versions

Check which versions were installed:

```bash
npm ls next react react-dom
```

The package manifest and lockfile record the dependency versions used by the project. Keep them in version control so other developers and CI can install a reproducible dependency tree.

Do not independently force React to an arbitrary version in an App Router project. Follow the React version compatibility guidance for the Next.js release and the generated project. The App Router integrates React releases/features in a framework-managed way; the Pages Router has different React version handling.

### 4.4 Important package scripts

A generated project's `package.json` commonly contains scripts similar to:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  }
}
```

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the local development server |
| `npm run build` | Creates an optimized production build |
| `npm run start` | Serves the production build using the Next.js server |
| `npm run lint` | Runs the configured linter, if the script exists |

Scripts can differ based on the options selected by the generator and subsequent project changes. Inspect your own `package.json` rather than assuming every project has exactly the same scripts.

A useful first production check is:

```bash
npm run build
npm run start
```

Run the build first. The start command expects a production build to exist. In Next.js 16, linting is not automatically performed by `next build`; run the configured linter separately in local development or CI.

## 5. Understand the Project Structure

A generated App Router project may look similar to this (exact files depend on CLI choices):

```text
my-next-app/
├── app/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── public/
│   ├── file.svg
│   └── ...
├── node_modules/
├── .gitignore
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── package-lock.json
└── tsconfig.json
```

If you chose the `src/` option, application code is placed under `src/app` and possibly `src/components`, while configuration files generally remain at the project root.

### 5.1 The `app/` directory

The `app` directory contains App Router route segments and special files.

- `page.tsx`: UI for a route.
- `layout.tsx`: Shared UI that wraps a route segment and its children.
- `loading.tsx`: Loading UI for a route segment.
- `error.tsx`: Error UI for a route segment.
- `not-found.tsx`: Not-found UI for a route segment.
- `route.ts`: An HTTP Route Handler.

You will study these conventions in detail in the routing and server chapters. Do not create every special file in every folder; add one when the route needs that behavior.

### 5.2 The `public/` directory

Place static files that should be served directly from the site root in `public/`.

For example:

```text
public/
└── images/
    └── logo.png
```

The file can be referenced by the URL `/images/logo.png`. The `public` directory is for static assets, not for application source code or private files.

### 5.3 Components and library code

As an application grows, teams often add folders such as:

- `components/`: reusable UI components.
- `lib/`: shared utilities, data-access helpers, and integrations.
- `types/`: shared TypeScript types, if useful.
- `hooks/`: custom React Hooks, if useful.

These are organizational conventions, not mandatory Next.js folders. Choose a structure that helps the team find code and understand dependencies. Do not create empty folders just because a tutorial lists them.

### 5.4 Configuration and dependency files

| File | Responsibility |
|---|---|
| `package.json` | Dependencies and project scripts |
| `package-lock.json` | npm's resolved dependency tree |
| `next.config.ts` | Next.js configuration |
| `tsconfig.json` | TypeScript compiler configuration |
| `eslint.config.mjs` | ESLint configuration in projects using this format |
| `next-env.d.ts` | Next.js TypeScript environment declarations; generated/maintained by the framework |

Do not edit generated framework declaration files unless the official documentation explicitly instructs you to.

## 6. Build a Small Next.js Application

Now replace the starter page with a small learning dashboard. This example demonstrates a root layout, a route page, a reusable component, and CSS.

### 6.1 Create a reusable component

Create `app/components/course-card.tsx`:

```tsx
type CourseCardProps = {
  title: string;
  description: string;
  lessons: number;
};

export function CourseCard({
  title,
  description,
  lessons,
}: CourseCardProps) {
  return (
    <article className="course-card">
      <h2>{title}</h2>
      <p>{description}</p>
      <p>{lessons} lessons</p>
    </article>
  );
}
```

What is happening?

1. `CourseCardProps` describes the data the component expects.
2. The component receives those values through props.
3. JSX describes the UI structure.
4. The component is reusable because its content is supplied by the caller.
5. There is no `'use client'` directive because this component does not need state, event handlers, Effects, or browser APIs. It can remain a Server Component in the App Router.

### 6.2 Use the component in a page

Replace `app/page.tsx` with:

```tsx
import { CourseCard } from './components/course-card';

const courses = [
  {
    title: 'HTML and CSS',
    description: 'Build structured and responsive interfaces.',
    lessons: 10,
  },
  {
    title: 'JavaScript',
    description: 'Understand the language and browser runtime.',
    lessons: 14,
  },
  {
    title: 'React',
    description: 'Build interfaces with reusable components.',
    lessons: 12,
  },
];

export default function HomePage() {
  return (
    <main className="container">
      <p className="eyebrow">Learning dashboard</p>
      <h1>Build your frontend foundations</h1>
      <p className="intro">
        Follow a structured path and practice one concept at a time.
      </p>

      <section className="course-grid" aria-label="Available courses">
        {courses.map((course) => (
          <CourseCard key={course.title} {...course} />
        ))}
      </section>
    </main>
  );
}
```

The `map` call creates one card per course. The `key` gives React a stable identity for each item among its siblings. In a real application, prefer a stable unique identifier from the data when one is available.

### 6.3 Configure the root layout

The root layout is required in an App Router application. Replace or adapt `app/layout.tsx`:

```tsx
import type { Metadata } from 'next';
import './globals.css';

export const metadata: Metadata = {
  title: 'Learning Dashboard',
  description: 'A small Next.js learning project',
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

The root layout:

- Provides the document-level `html` and `body` elements.
- Wraps the active route through the `children` prop.
- Imports global CSS.
- Exports metadata for the route tree.

A layout is not the same as a page. The page supplies route-specific content; the layout supplies shared structure around that content.

### 6.4 Add basic styling

Replace `app/globals.css` with:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  color: #172033;
  background: #f5f7fb;
  font-family: Arial, Helvetica, sans-serif;
}

.container {
  width: min(100% - 2rem, 960px);
  margin: 0 auto;
  padding: 4rem 0;
}

.eyebrow {
  color: #465fba;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

h1 {
  max-width: 700px;
  margin-bottom: 0.75rem;
  font-size: clamp(2rem, 5vw, 3.5rem);
}

.intro {
  max-width: 620px;
  color: #536078;
  line-height: 1.6;
}

.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}

.course-card {
  padding: 1.25rem;
  border: 1px solid #dfe4ee;
  border-radius: 12px;
  background: white;
}

.course-card p {
  color: #536078;
  line-height: 1.5;
}
```

### 6.5 Verify the result

Start the development server:

```bash
npm run dev
```

Visit `http://localhost:3000`. You should see a heading and three course cards.

Then create a production build:

```bash
npm run build
```

If the build fails, read the first meaningful error in the terminal. Check import paths, file names (including letter casing), TypeScript errors, and missing dependencies before changing unrelated configuration.

## 7. How a Request Is Handled: High-Level View

When a user opens a Next.js URL, the browser and application cooperate to produce the page. A simplified first-load flow is:

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant N as Next.js server
    participant R as React
    participant D as Data source

    U->>B: Open a URL
    B->>N: Send HTTP request
    N->>N: Match the route
    N->>R: Render the route's component tree
    opt Route needs server data
        R->>D: Read required data
        D-->>R: Return data
    end
    R-->>N: Produce the server response representation
    N-->>B: Return response
    B->>B: Parse and display the document
    opt Client Components are present
        B->>B: Load client JavaScript and hydrate interactive parts
    end
    B-->>U: Display the page
```

This is a learning model. Actual rendering and navigation can involve streaming, caches, pre-rendered output, React Server Component payloads, client-side transitions, and platform-specific behavior. Those details are covered in later chapters.

### 7.1 Development vs production

| Development | Production |
|---|---|
| Optimized for fast feedback and debugging | Optimized for serving the built application |
| Watches source changes | Runs compiled build output |
| Includes development diagnostics | Uses production behavior and optimizations |
| Started with `next dev` | Built with `next build`, then served with `next start` or a supported deployment platform |

Do not use development performance as a reliable measure of production performance. Build and test the application in a production-like environment before release.

## 8. Environment Variables and Basic Configuration

Applications often need configuration such as an API endpoint, feature flag, or database connection string. Environment variables let the application receive configuration without hard-coding values into source files.

### 8.1 Local environment files

A local project may use files such as:

- `.env.local`: local developer-specific values.
- `.env.development`: development environment values.
- `.env.production`: production environment values.
- `.env`: default environment values.

Use the precedence rules in the official documentation when multiple files define the same variable. Keep local secrets out of source control. The generated `.gitignore` normally excludes local environment files; verify it before committing.

Example `.env.local`:

```dotenv
DATABASE_URL="postgresql://user:password@localhost:5432/app"
NEXT_PUBLIC_SITE_NAME="Learning Dashboard"
```

The database URL is a secret and must only be read by server-side code. The site name is deliberately public.

### 8.2 Server-only and public variables

By default, environment variables are available to server-side code. Variables prefixed with `NEXT_PUBLIC_` can be inlined into JavaScript sent to the browser.

For example:

```tsx
// Server-side module or Server Component
const databaseUrl = process.env.DATABASE_URL;
```

A public value can be read by browser code:

```tsx
const siteName = process.env.NEXT_PUBLIC_SITE_NAME;
```

**Never prefix a secret with `NEXT_PUBLIC_`.** Do not expose database credentials, private API keys, signing secrets, or privileged tokens to browser code. Treat every public variable as readable by users.

Public environment values are generally embedded during the build. Changing a deployment environment variable after a build may not change a value already inlined into the client bundle; consult the versioned environment-variable documentation for exact behavior.

### 8.3 Configuration file

Next.js configuration is commonly stored in `next.config.ts`:

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // Add only configuration your application needs.
};

export default nextConfig;
```

Do not add configuration options just because they appear in an example online. Check that an option exists and is supported in the Next.js version used by the project.

## 9. Advantages, Limitations and Trade-offs

### Advantages

- **Integrated conventions:** Routing, layouts, rendering, and build tooling work together.
- **Flexible rendering:** Different routes and UI regions can use approaches appropriate to their data and interaction needs.
- **Server-side capabilities:** Trusted data access and server logic can live within the application architecture.
- **Performance features:** The framework provides tools for navigation, images, fonts, and code delivery.
- **Ecosystem:** Official documentation, examples, integrations, and deployment options support common application workflows.

### Limitations

- **More concepts to learn:** Developers must understand React plus framework-specific conventions and server/client boundaries.
- **Version-sensitive behavior:** Defaults and APIs can change. Older tutorials may describe deprecated or different behavior.
- **Deployment considerations:** Some features depend on runtime, hosting platform, filesystem, or caching support.
- **Abstraction cost:** Framework conventions can feel restrictive when an application has unusual infrastructure requirements.
- **Debugging across boundaries:** A problem may originate in the browser, server, framework, network, or external service.

### When should you choose Next.js?

Next.js is a strong candidate when an application benefits from React plus integrated routing, server rendering, server-side data access, and framework-managed production features.

A simpler client-rendered React setup may be sufficient when:

- The application is a small interactive widget embedded in another site.
- The team already has a mature backend and frontend platform.
- Server rendering and framework routing provide little value for the product.
- The additional framework conventions would add more complexity than they remove.

Choose based on product requirements, team experience, operational constraints, and the deployment environment—not because a framework is popular.

## 10. Best Practices

1. **Learn React fundamentals first.** Understand components, props, state, and rendering before adding framework-specific abstractions.
2. **Use the App Router for new learning projects.** Understand the Pages Router as an existing supported routing model, but do not mix its conventions into an App Router tutorial.
3. **Keep server-only code on the server.** Do not import database clients or secret-bearing modules into Client Components.
4. **Use TypeScript intentionally.** Type component props, function boundaries, and data contracts; do not silence errors with broad `any` types.
5. **Keep the lockfile.** Commit the lockfile and use consistent package-manager commands in local development and CI.
6. **Validate environment configuration.** Fail clearly when a required server variable is missing; never print secrets in logs.
7. **Run production builds.** A successful development server does not guarantee a successful production build.
8. **Check versioned documentation.** Confirm APIs and defaults against the release used by the project.
9. **Keep components focused.** Separate reusable UI from data access and domain logic when doing so improves clarity.
10. **Avoid premature configuration.** Start with generated defaults and add configuration only to solve a real requirement.

## 11. Common Mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Treating Next.js as a replacement for React | Next.js uses React; the component model still matters | Learn React and then learn the framework conventions |
| Following an old Pages Router tutorial for an App Router project | File conventions and APIs differ | Check whether the tutorial targets App Router or Pages Router |
| Adding `'use client'` to every file | Expands client-side JavaScript and blurs boundaries | Add client boundaries only where browser interactivity is required |
| Putting secrets in `NEXT_PUBLIC_` variables | Values can be exposed to browser users | Keep secrets in server-only environment variables |
| Assuming every folder creates a route | App Router uses special file conventions | Use `page.tsx` for page UI and learn the other route conventions |
| Running `next start` before building | No production build may exist | Run `npm run build` first |
| Ignoring the lockfile | Different machines may install different dependency trees | Commit and use the project's lockfile |
| Copying configuration from an older version | Options and defaults may have changed | Check the documentation for the installed version |

## 12. Real-World Application: A Learning Portal

Imagine building a learning portal with:

- Public course catalogue pages.
- Individual lesson pages.
- A sign-in flow.
- A dashboard showing a learner's progress.
- An administrative area for managing courses.

At a high level, the framework can organize the UI into route segments and shared layouts. Public pages can be structured separately from authenticated areas. Server-side code can retrieve protected data, while interactive components handle browser interactions such as opening a menu or updating a local selection.

A sensible first implementation plan is:

1. Create the project and confirm the installed versions.
2. Build the root layout and public home page.
3. Add course and lesson routes.
4. Define where course data is stored and accessed.
5. Add authentication and enforce authorization on the server.
6. Add client interactivity only where it is needed.
7. Test the production build and deployment configuration.

This chapter implements only the starter project. Routing, data access, authentication, and production architecture are deliberately studied in later chapters.

## 13. Interview Questions and Answers

### 1. What is Next.js?

Next.js is a React framework for building web applications. React supplies the component model, while Next.js adds conventions and integrated capabilities such as file-system routing, layouts, server-side functionality, rendering options, and production tooling. It helps teams build complete applications without assembling every piece of infrastructure independently.

### 2. What is the difference between React and Next.js?

React is a UI library. It provides components and APIs for describing and updating interfaces. Next.js is a framework built around React. It provides application-level conventions such as routing, layouts, server rendering integration, Route Handlers, and build/deployment tooling. A React application can exist without Next.js; a Next.js application uses React.

### 3. Does Next.js replace React?

No. Next.js uses React to build the UI. It adds framework features around React rather than replacing React's component model, JSX, props, state, or Hooks.

### 4. What is the App Router?

The App Router is Next.js's file-system routing system based on the `app` directory. Special files such as `page.tsx` define route UI, while `layout.tsx` defines shared UI around child routes. It also integrates React features such as Server Components and Suspense.

### 5. What is the purpose of `page.tsx`?

A `page.tsx` file defines the UI for a route segment. For example, `app/about/page.tsx` defines the page at `/about`. A folder without the relevant special file does not automatically expose a page route.

### 6. What is the purpose of `layout.tsx`?

A layout defines UI shared by the route segment and its nested routes. It receives the nested route content through its `children` prop. The root layout is required in an App Router application and defines the document's `html` and `body` elements.

### 7. What is the difference between `app/` and `public/`?

The `app/` directory contains application route files and related UI conventions. The `public/` directory contains static assets that should be served directly from the site root, such as images and icons. Application source code and private files should not be placed in `public/`.

### 8. What does `create-next-app` do?

It is the official project-generation CLI. It creates a starter application and can configure options such as TypeScript, linting, Tailwind CSS, the App Router, source directory placement, and import aliases. The available prompts and defaults can change, so developers should inspect the options offered by the installed CLI.

### 9. What is the difference between development and production mode?

Development mode is designed for local work, fast feedback, and diagnostics. Production mode uses the optimized build output. The usual workflow is to run `next dev` while developing, run `next build` to create a production build, and then run `next start` or deploy using a supported platform.

### 10. What is the purpose of `next.config.ts`?

It is the Next.js configuration file. It is used to configure supported framework behavior. It should contain only settings the application actually needs, and each option should be checked against the documentation for the project's Next.js version.

### 11. What is the difference between a Server Component and a Client Component?

In the App Router, components are Server Components by default. They are useful for server-rendered UI and server-side data access. Client Components are marked through a `'use client'` boundary and can use browser event handlers, state, Effects, and browser APIs. The directive establishes a client boundary; it does not mean the component can never participate in initial server pre-rendering.

### 12. What does the `NEXT_PUBLIC_` prefix mean?

It marks an environment variable as eligible to be included in client-side JavaScript. Therefore, its value must not be secret. Database credentials, private API keys, signing keys, and privileged tokens must remain server-only.

### 13. Why should a project commit its lockfile?

The lockfile records the resolved dependency versions. Committing it helps developers, CI, and deployment environments install a consistent dependency tree. It improves reproducibility but does not replace testing or dependency maintenance.

### 14. Can every React application benefit from Next.js?

No. Next.js is useful when its routing, rendering, server-side, and production features solve real application needs. A small widget or an application already supported by a mature frontend platform may be simpler with a client-side React setup. The decision should follow requirements and operational constraints.

### 15. Why should you run a production build before deployment?

A development server and a production build use different execution paths and optimizations. Building before deployment catches issues that may not appear during ordinary local development and verifies that the application can be compiled for production. The deployment environment must still be tested because runtime configuration and platform behavior can introduce additional problems.

## 14. Practical Exercises

### Exercise 1: Create a project

Create a new App Router project using TypeScript.

**Acceptance criteria:**

- The development server starts successfully.
- You can open the home page in a browser.
- You can identify the installed Next.js and React package versions.
- The lockfile is present.

### Exercise 2: Explore the project structure

Inspect the generated project and write one sentence explaining the responsibility of each of these:

- `app/`
- `app/page.tsx`
- `app/layout.tsx`
- `public/`
- `package.json`
- `next.config.ts`
- `tsconfig.json`

Then identify which files are generated configuration and which files contain application UI.

### Exercise 3: Build a reusable component

Create a `ProfileCard` component that accepts:

- `name: string`
- `role: string`
- `description: string`

Render at least three profiles from an array. Use a stable key for each item and add basic responsive styling.

### Exercise 4: Add a client interaction

Create a small `'use client'` component that toggles between showing and hiding a short description.

Explain:

- Why this component needs a client boundary.
- Which part of the page can remain a Server Component.
- Why marking the entire application as client-side would be unnecessary.

### Exercise 5: Practice environment configuration

Create a public site-name variable and a server-only placeholder variable in `.env.local`.

Verify that:

- The public variable is used only for non-sensitive display information.
- The secret variable is not imported into a Client Component.
- The environment file is ignored by Git.
- No secret value appears in committed source code or browser bundles.

Do not use real production credentials for this exercise.

### Exercise 6: Production readiness

Run the configured lint command (if present), then run a production build.

Record:

- The commands you ran.
- Any warnings or errors.
- How you resolved them.
- The installed Node.js and Next.js versions.

## 15. Key Takeaways

- Next.js is a React framework; it does not replace React.
- The framework provides routing, layouts, rendering integration, server-side capabilities, and production tooling.
- The App Router uses file-system conventions under `app/`.
- `page.tsx` defines route UI, while `layout.tsx` provides shared structure.
- The `public/` directory is for static assets.
- The official `create-next-app` CLI is the recommended starting point for a new project.
- Keep dependencies and lockfiles consistent, and verify the versions installed.
- Treat `NEXT_PUBLIC_` values as public; never expose secrets to the browser.
- Development success does not replace a production build and deployment test.
- Learn the underlying React and web platform concepts instead of memorizing framework commands.

## Further Reading

Use the documentation matching the version installed in your project. The following official resources are the starting points for this chapter:

- [Next.js Documentation](https://nextjs.org/docs)
- [Getting Started with the App Router](https://nextjs.org/docs/app/getting-started)
- [Installation and System Requirements](https://nextjs.org/docs/app/getting-started/installation)
- [Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [create-next-app CLI Reference](https://nextjs.org/docs/app/api-reference/cli/create-next-app)
- [Next.js Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [React Documentation](https://react.dev/learn)
