# 12. GraphQL and Federation

## Learning objectives
- Understand GraphQL schemas, queries, mutations and resolvers.
- Explain schema composition and GraphQL Federation.
- Recognize N+1 query and resolver fan-out problems.
- Apply authorization, complexity limits and caching.
- Choose between GraphQL, REST and gRPC.

## 1. GraphQL in a service architecture

GraphQL is a query language and execution model for APIs. A client asks for a graph-shaped selection of fields and the server resolves those fields according to a schema.

It is useful when clients need flexible aggregation across related data, particularly when web and mobile clients have different data needs. It is not inherently a database query language and should not expose arbitrary access to service persistence.

## 2. Schema and resolver model

A schema defines types, fields, queries and mutations. Resolvers implement how each field is obtained.

    type Product {
      id: ID!
      name: String!
      price: Money!
    }

    type Query {
      product(id: ID!): Product
    }

A resolver may call an owning service API, a local read model or a data loader. Keep business invariants in the service that owns the capability; a GraphQL layer should compose data and enforce edge policies, not become the hidden owner of every domain rule.

## 3. GraphQL request lifecycle

~~~mermaid
sequenceDiagram
  participant Client
  participant G as GraphQL Gateway
  participant C as Catalog
  participant I as Inventory
  Client->>G: Query product and availability
  G->>G: Parse, validate and plan
  G->>C: Fetch product
  G->>I: Fetch availability
  C-->>G: Product fields
  I-->>G: Availability
  G-->>Client: GraphQL response
~~~

The execution engine parses and validates the document, checks authorization and complexity policies, executes resolvers and assembles a response. Resolver execution may be parallel for independent fields, but nested dependencies can create serial work and fan-out.

## 4. N+1 problem and batching

A query for 100 orders with each order's customer may cause:
- One call to fetch orders.
- 100 separate customer calls.

This is the N+1 problem. Use request-scoped batching/caching (for example DataLoader), bulk APIs or a purpose-built read model. Batching must preserve authorization and tenant boundaries; do not share request caches across users.

## 5. Federation

GraphQL Federation allows independently owned subgraphs to contribute to a composed supergraph. A router/gateway plans and distributes queries to the relevant subgraphs.

~~~mermaid
flowchart TD
  Client --> Router[GraphQL Router]
  Router --> Catalog[Catalog Subgraph]
  Router --> Inventory[Inventory Subgraph]
  Router --> Reviews[Reviews Subgraph]
  Catalog --> CDB[(Catalog Data)]
  Inventory --> IDB[(Inventory Data)]
  Reviews --> RDB[(Reviews Data)]
~~~

Federation enables domain teams to own parts of a graph, but adds schema composition, entity resolution, query planning, version compatibility and operational dependencies. Avoid making every service a subgraph unless it contributes useful graph semantics.

## 6. Security and performance

- Authorize at field/resource level, not just at the router.
- Apply query depth and complexity limits.
- Bound aliases, batch sizes and response sizes.
- Protect against expensive nested fan-out.
- Use persisted/allowlisted queries where appropriate.
- Apply rate limits by caller and cost, not only request count.
- Avoid leaking internal errors and resolver details.
- Cache carefully with user, tenant and authorization scope.

GraphQL can use HTTP caching for suitable GET queries, but response shape and user-specific data complicate shared caching.

## 7. GraphQL vs REST vs gRPC

| Need | Good candidate |
|---|---|
| Public resource API with broad interoperability | REST |
| Flexible client-specific graph query | GraphQL |
| Strongly typed internal RPC and streaming | gRPC |
| Durable asynchronous integration | Messaging/event broker |

These technologies can coexist. A GraphQL edge may compose REST/gRPC services and read models; it should not bypass service ownership.

## 8. Common mistakes
- Putting all business logic in resolvers.
- Exposing database entities directly.
- Ignoring N+1 and unbounded query complexity.
- Assuming federation automatically creates good service boundaries.
- Applying authorization only at the gateway.
- Caching user-specific fields across tenants.
- Creating a supergraph with circular subgraph dependencies.

## 9. Interview questions and answers

**Q1. What is a GraphQL resolver?**  
A function that obtains or computes the value of a schema field. It may call services, a read model or local logic.

**Q2. What is the N+1 problem?**  
A parent query returns N records and a nested resolver performs one extra call per record. Batching, caching or bulk reads reduce the calls.

**Q3. What is Federation?**  
A way to compose independently owned GraphQL subgraphs into a supergraph served by a router.

**Q4. Is GraphQL a replacement for REST?**  
Not necessarily. GraphQL suits flexible graph queries; REST suits resource-oriented APIs and broad tooling. Both may coexist.

**Q5. How do you protect a GraphQL API from expensive queries?**  
Use depth/complexity limits, batching, rate limits, persisted queries, resolver timeouts and bounded downstream fan-out.

**Q6. Where should authorization live?**  
At the edge for broad policies and in owning services/resolvers for resource-level decisions. Never assume the router is the only enforcement point.

## 10. Practical exercises
1. Design a GraphQL schema for Product, Inventory and Review.
2. Trace an N+1 query and redesign it with batching.
3. Draw a supergraph with three independently owned subgraphs.
4. Define query depth, cost and rate-limit policies.
5. Explain how tenant-aware caching prevents cross-tenant data leakage.

**Validation:** Include schema ownership, resolver flow, authorization, complexity controls and downstream failure behavior.

## Key takeaways
- GraphQL provides client-selected graph-shaped data.
- Resolvers should compose capabilities without taking over domain ownership.
- N+1 and resolver fan-out need deliberate controls.
- Federation distributes schema ownership but adds composition complexity.
- Query complexity and authorization are production security concerns.

## Further reading
- [GraphQL Specification](https://spec.graphql.org/)
- [Apollo Federation Documentation](https://www.apollographql.com/docs/federation/)
- [GraphQL DataLoader](https://github.com/graphql/dataloader)
