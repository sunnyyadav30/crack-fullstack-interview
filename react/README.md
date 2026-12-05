# React.js — Complete Learning and Interview Preparation Guide

A structured React learning path progressing from component fundamentals to production architecture. This track uses modern function components and Hooks, with explanations aligned to the official React documentation. The React 19.2 Hook set and related APIs are explicitly covered.

## Learning Levels

| Level | Chapters | Focus |
|---|---:|---|
| Beginner | 01–03 | React foundations, JSX, components, props, events |
| Intermediate | 04–07 | State, complete Hook reference, Effects, Context, reducers |
| Advanced | 08–10 | Fiber, reconciliation, performance, Suspense, Actions |
| Expert | 11–12 | Architecture, testing, Server Components, production decisions |

## Table of Contents

### 01. Beginner

1. [Introduction to React and the React Ecosystem](01-basic/01-introduction-to-react-and-react-ecosystem.md)
   - What React is, declarative UI, component architecture, React vs frameworks, React/React DOM, JSX, project setup, roots, client rendering and hydration.
2. [Components, JSX and Rendering UI](01-basic/02-components-jsx-and-rendering-ui.md)
   - Function components, JSX syntax, fragments, conditional rendering, lists and keys, component purity, component identity, render and commit.
3. [Props, Events and Component Communication](01-basic/03-props-events-and-component-communication.md)
   - Props, children, defaults, event handlers, callback props, one-way data flow, controlled/uncontrolled inputs, lifting state, composition and prop drilling.

### 02. Intermediate

4. [State Management and React Rendering](02-intermediate/04-state-management-and-react-rendering.md)
   - useState, render snapshots, update queues, batching, functional updates, immutable object/array updates, derived state, state identity and reset.
5. [React Hooks — Fundamentals and the Complete React 19.2 Hook Reference](02-intermediate/05-react-hooks-fundamentals-and-reusable-logic.md)
   - Rules of Hooks, custom Hooks, every built-in React 19.2 Hook, React 19 Action Hooks, useEffectEvent, use API distinction, Hook selection and use cases.
6. [Effects, Refs and External System Synchronization](02-intermediate/06-effects-refs-and-external-system-synchronization.md)
   - useEffect, dependencies, cleanup, stale async results, refs, useLayoutEffect, useInsertionEffect, React 19.2 useEffectEvent, Effects vs events and derived data.
7. [Context, Reducers and Advanced State Management](02-intermediate/07-context-reducers-and-advanced-state-management.md)
   - Context, providers, useContext, useReducer, state/dispatch contexts, external stores, useSyncExternalStore, useActionState, useOptimistic and useFormStatus.

### 03. Advanced

8. [React Internals — Fiber, Reconciliation and Rendering](03-advanced/08-react-internals-fiber-reconciliation-and-rendering.md)
   - Elements vs components vs DOM, reconciliation, keys, Fiber, render/commit phases, scheduling, interruptible work and concurrent rendering.
9. [React Performance Optimization](03-advanced/09-react-performance-optimization.md)
   - Re-render causes, React.memo, useMemo, useCallback, React Compiler, transitions, deferred values, lazy loading, Suspense, profiling and virtualization.
10. [Modern React APIs, Suspense and Error Handling](03-advanced/10-modern-react-apis-suspense-and-error-handling.md)
    - Suspense, Error Boundaries, Actions, useActionState, useFormStatus, useOptimistic, use, portals, Activity, transitions and form actions.

### 04. Expert

11. [React Architecture, Design Patterns and Production Applications](04-expert/11-react-architecture-design-patterns-and-production-applications.md)
    - Feature architecture, composition, compound components, custom Hooks, API integration, runtime validation, forms, testing, accessibility, CI and production readiness.
12. [React Advanced Concepts, Best Practices and Interview Preparation](04-expert/12-react-advanced-concepts-best-practices-and-interview-preparation.md)
    - Server Components, Client Components, SSR, hydration, streaming, React 19/19.2 APIs, React Compiler, architecture scenarios, migration and senior interview preparation.

## Complete React 19.2 Hook Coverage

Chapter 05 provides the detailed Hook reference. All stable built-in React Hooks documented for React 19.2 are included:

| Category | Hooks |
|---|---|
| State | `useState`, `useReducer` |
| Context | `useContext` |
| Refs | `useRef`, `useImperativeHandle` |
| Effects | `useEffect`, `useLayoutEffect`, `useInsertionEffect`, `useEffectEvent` |
| Performance | `useMemo`, `useCallback` |
| Scheduling | `useTransition`, `useDeferredValue` |
| Other | `useId`, `useSyncExternalStore`, `useDebugValue` |
| Actions | `useActionState`, `useOptimistic` |

Related APIs are also covered:
- `use` — React API for reading a Promise or Context; not an ordinary Hook.
- `useFormStatus` — Hook exported by `react-dom`.
- Custom Hooks — application-defined reusable logic.

**React 19.2 highlight:** `useEffectEvent` is explicitly covered, including its intended use and restrictions. The track distinguishes React 19 APIs from the React 19.2 addition.

## Chapter Documentation Standard

Every chapter contains:
1. Learning objectives
2. Beginner, Intermediate, Advanced, and Expert explanations
3. Internal workings and implementation details where relevant
4. Practical React examples
5. Real-world applications
6. Advantages, disadvantages, and trade-offs
7. Best practices aligned with react.dev
8. Common mistakes and anti-patterns
9. Commonly asked interview questions with detailed answers
10. Practical exercises
11. Key takeaways
12. Further reading with official documentation links

## Interview Preparation

Each chapter includes approximately 12–16 relevant interview questions, adjusted for topic complexity. Questions cover fundamentals, coding, output/render behavior, Hooks, debugging, architecture, performance, and real-world engineering trade-offs.

## Official Documentation and Version Policy

The official React documentation is the primary source of truth:
- [React Learn](https://react.dev/learn)
- [React Reference](https://react.dev/reference/react)
- [Built-in React Hooks](https://react.dev/reference/react/hooks)
- [Rules of React](https://react.dev/reference/rules)
- [React 19](https://react.dev/blog/2024/12/05/react-19)
- [React 19.2 release notes](https://react.dev/blog/2025/10/01/react-19-2)
- [React Versions](https://react.dev/versions)

React's unversioned documentation may move forward as new releases ship. This track targets React 19.2 for its requested Hook coverage; version-specific APIs and later additions are identified rather than silently treated as available in every project. Always verify the installed package version before adopting an API.

## Recommended Study Order

Study chapters sequentially. Build the exercises rather than only reading the explanations. Revisit Chapters 5–10 when preparing for React-specific interviews, and Chapters 11–12 for senior-level architecture and production discussions.
