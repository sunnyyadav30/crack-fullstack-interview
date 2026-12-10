# Arrays, Strings and Hashing in UI Applications

This is a supplementary frontend chapter. The primary data-structure explanations and Node.js implementations are in [Arrays, Strings and Hashing](02-arrays-strings-and-hashing.md).

Use these patterns only where they solve a real UI problem. The examples use framework-independent JavaScript and can be adapted to React or other UI frameworks.

---

## 1. Arrays: rendering and updating ordered UI data

Arrays commonly represent ordered collections rendered by a UI: search results, table rows, navigation items, notifications, and form fields.

### Render a list

```jsx
function SearchResults({ results }) {
  return (
    <ul>
      {results.map((result) => (
        <li key={result.id}>{result.title}</li>
      ))}
    </ul>
  );
}
```

Use a stable item identifier for the key. Avoid array indexes when items can be inserted, removed, filtered, or reordered because the UI framework may associate component state with the wrong item.

### Update one item immutably

```js
function updateTask(tasks, taskId, patch) {
  return tasks.map((task) =>
    task.id === taskId ? { ...task, ...patch } : task
  );
}
```

This returns a new array and a new object for the updated task. It avoids mutating state that may be shared with other parts of the UI.

### UI trade-offs

- Mapping a collection to elements is O(n) in the number of items.
- Large lists may need pagination, virtualization, or windowing to avoid creating too many DOM nodes.
- Stable keys help preserve component identity; they do not by themselves make rendering fast.
- Avoid unnecessary copies of very large collections; measure update and render costs.

---

## 2. Strings: input, search, and display formatting

Strings are used for form values, search queries, labels, validation messages, and display formatting.

### Normalize a search query

```js
function normalizeQuery(query) {
  return query.trim().toLocaleLowerCase();
}

function filterProducts(products, query) {
  const normalizedQuery = normalizeQuery(query);

  if (!normalizedQuery) {
    return products;
  }

  return products.filter((product) =>
    product.name.toLocaleLowerCase().includes(normalizedQuery)
  );
}
```

For locale-sensitive text, define the product's language and comparison requirements rather than assuming lowercasing is sufficient for every language.

### Practical considerations

- Keep the raw input value separate from a normalized value when the original formatting matters.
- Debounce expensive remote search requests; debouncing is a UI interaction strategy, not a property of strings.
- Escape or safely render user-provided text. Do not insert untrusted input into HTML using unsafe APIs.
- Be aware that JavaScript string length counts UTF-16 code units, not necessarily visible characters.

---

## 3. Map: indexing UI data and managing selections

A Map can provide efficient lookup by an item's stable identifier.

### Build an index for repeated lookups

```js
const productById = new Map(
  products.map((product) => [product.id, product])
);

function getProductLabel(productId) {
  return productById.get(productId)?.name ?? "Unknown product";
}
```

Build the index when the source collection changes. Rebuilding it on every render may waste work; in React, memoize derived indexes when profiling shows that doing so is useful.

### Manage selected rows

```js
const selectedById = new Map();

function selectRow(row) {
  selectedById.set(row.id, row);
}

function deselectRow(rowId) {
  selectedById.delete(rowId);
}
```

In a UI framework with state management, do not mutate a Map held in state and expect the framework to detect the change. Create a new Map when updating state:

```js
setSelectedById((previous) => {
  const next = new Map(previous);
  next.set(row.id, row);
  return next;
});
```

This example uses React's state setter. The same principle applies to other reactive systems: follow the framework's state update contract.

---

## 4. Set: unique selections and membership checks

Set is useful for tracking selected IDs, expanded rows, enabled filters, or items already added to a client-side collection.

### Toggle a selected item in React

```jsx
function useSelectedIds() {
  const [selectedIds, setSelectedIds] = React.useState(() => new Set());

  function toggle(id) {
    setSelectedIds((previous) => {
      const next = new Set(previous);

      if (next.has(id)) {
        next.delete(id);
      } else {
        next.add(id);
      }

      return next;
    });
  }

  return { selectedIds, toggle };
}
```

Membership checks with Set are commonly modeled as average O(1), which is useful when checking many IDs against the same selection collection.

### Practical UI scenarios

- Multi-select table rows.
- Selected filter chips.
- Expanded accordion item IDs.
- Preventing duplicate client-side additions.
- Tracking which notifications have been dismissed during the current UI session.

Do not treat client-side selection or deduplication as an authorization or data-integrity boundary. The server must validate permissions and enforce important uniqueness rules.

---

## Choosing Between Array, Map and Set in UI

| UI requirement | Structure |
|---|---|
| Preserve display order and render a list | Array |
| Find an item repeatedly by stable ID | Map |
| Track unique selected IDs | Set |
| Store form fields by their names | Object or form-state abstraction |
| Search text entered by a user | String |

## Interview Questions

**Q1. Why should list items use stable keys instead of array indexes?**

Stable keys let the rendering system associate an item with its component identity across insertions, removals, and reordering. Index keys can cause state or DOM reuse to be associated with a different logical item.

**Q2. When would you use a Map instead of repeatedly calling `find()` on an array?**

When the same collection is queried repeatedly by identifier. Build an index once and use Map lookups. Consider the memory cost and keep the index synchronized with source data.

**Q3. Why should you create a new Set when updating React state?**

React state updates should use a new reference when the collection changes. Mutating the existing Set preserves its reference and may not trigger the expected update behavior.

**Q4. Would you use Set or Array for selected table row IDs?**

Set is a good fit when uniqueness and membership checks dominate. An array may be preferable when order is important or when the collection is small and simple. The UI may use both if it needs ordered selection and fast membership checks.

**Q5. How would you render thousands of rows efficiently?**

Use pagination or list virtualization/windowing, stable keys, avoid unnecessary derived work, and profile rendering. Choosing an Array or Map alone does not solve DOM volume.

**Q6. Is client-side validation enough to prevent duplicate submissions?**

No. It improves user experience, but the server must enforce business rules because clients can be modified, bypassed, or send concurrent requests.

## Key Takeaways

- Arrays represent ordered UI collections.
- Maps are useful for repeated lookup by stable identifiers.
- Sets are useful for unique selections and membership checks.
- Immutable updates matter when working with state-driven UI frameworks.
- Stable keys, virtualization, and profiling matter for large lists.
- UI-side validation and selection are not substitutes for server-side validation and authorization.
