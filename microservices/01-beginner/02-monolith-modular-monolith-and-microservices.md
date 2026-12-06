# 02. Monolith, Modular Monolith and Microservices

## Learning objectives
- Distinguish deployment topology from internal code structure.
- Explain monolith, modular monolith and microservices.
- Compare data, scaling, testing, deployment and operational trade-offs.
- Choose an architecture based on constraints rather than fashion.
- Describe an evolutionary path from a monolith to services.

## 1. Architecture has multiple dimensions

A monolith is commonly one deployable application. It may be internally well structured or poorly structured. A modular monolith is one deployable application with explicit business modules and controlled dependencies. Microservices distribute capabilities across independently deployable processes and contracts.

| Architecture | Deployment units | Internal structure | Typical data boundary |
|---|---:|---|---|
| Big-ball-of-mud monolith | One | Tangled modules | Shared |
| Layered monolith | One | Technical layers | Common database |
| Modular monolith | One | Explicit business modules | Module-owned data access |
| Microservices | Many | Service-owned capabilities | Service-owned data |

A monolith is not automatically badly designed, and microservices are not automatically well designed.

## 2. Traditional monolith

A traditional monolith packages most capabilities into one deployable unit. Calls are usually in-process calls, and a local database transaction may span modules.

~~~mermaid
flowchart TD
  Client --> App[Single Application]
  subgraph App
    Catalog[Catalog Module]
    Order[Order Module]
    Payment[Payment Module]
    Inventory[Inventory Module]
  end
  App --> DB[(Application Database)]
~~~

**Strengths:** simple local development, straightforward debugging, low network overhead, simpler deployment and easier cross-module transactions.

**Weaknesses:** shared release cadence, broad regression risk, potential code coupling, scaling the whole unit, and organizational contention as teams grow.

A monolith can scale horizontally by running multiple instances behind a load balancer. The limitation is that scaling one capability often means scaling the whole application.

## 3. Modular monolith

A modular monolith keeps one deployable artifact but makes business modules explicit. Modules expose interfaces and hide internal implementation and data access.

~~~mermaid
flowchart TD
  Client --> App[Single Deployable Application]
  subgraph App
    Catalog[Catalog Module]
    Order[Order Module]
    Payment[Payment Module]
    Inventory[Inventory Module]
    Order --> Catalog
    Order --> Inventory
    Order --> Payment
  end
  Catalog --> CDB[(Catalog Data)]
  Order --> ODB[(Order Data)]
  Payment --> PDB[(Payment Data)]
  Inventory --> IDB[(Inventory Data)]
~~~

Enforce module boundaries with private packages, public interfaces, dependency rules, module-owned repositories, schema/permission boundaries, architecture tests and code review checks. A module is not truly modular if any other module can freely modify its tables or call its private classes.

## 4. Microservices

Microservices turn selected business modules into separately deployed services. Communication crosses process boundaries and requires network contracts, authentication, deadlines, observability and failure handling.

~~~mermaid
flowchart LR
  Client --> Gateway
  Gateway --> Order[Order Service]
  Order --> Inventory[Inventory Service]
  Order --> Payment[Payment Service]
  Order --> ODB[(Order Data)]
  Inventory --> IDB[(Inventory Data)]
  Payment --> PDB[(Payment Data)]
~~~

**Benefits:** independent deployment, targeted scaling, service-level resource boundaries and clearer team ownership when boundaries are sound.

**Costs:** network latency, partial failure, contract evolution, distributed data consistency, more deployment units and higher operational burden.

## 5. Compare the trade-offs

| Dimension | Monolith | Modular monolith | Microservices |
|---|---|---|---|
| Deployment | One unit | One unit | Independent units |
| Calls | In-process | In-process via module APIs | Network and messages |
| Transactions | Often cross-module ACID | Local ACID with ownership | Local transactions plus workflow |
| Scaling | Whole application | Usually whole application | Per service |
| Debugging | Often simpler | Clear module boundaries | Distributed tracing required |
| Operational cost | Lower | Low to moderate | Higher |
| Team autonomy | Can be limited | Better code ownership | Can be high |
| Failure modes | Process-level | Mostly process-level | Partial failures |

No architecture is universally best. A modular monolith may deliver most code-ownership benefits without distributed-system costs.

## 6. Choosing an architecture

Evaluate:
1. **Domain clarity:** are business capabilities and invariants understood?
2. **Team structure:** can a team own a capability end to end?
3. **Release friction:** is coordinated deployment a measurable bottleneck?
4. **Scaling profile:** do capabilities have materially different resource needs?
5. **Isolation needs:** are there security, availability or blast-radius reasons?
6. **Operational maturity:** can the organization deploy, observe, secure and recover many services?
7. **Data consistency:** can workflows tolerate local transactions and eventual consistency?
8. **Total cost:** does autonomy outweigh platform, network and coordination costs?

Choose a simple monolith when the product and team are small and domain boundaries are changing. Choose a modular monolith when internal complexity is growing but independent deployment is not yet valuable. Extract services when a stable capability has a clear owner and independent release, scale or isolation has measurable value.

## 7. Evolutionary architecture

~~~mermaid
flowchart TD
  A[Identify business capability] --> B[Define module contract]
  B --> C[Move rules and writes behind module]
  C --> D[Remove direct data access]
  D --> E[Add tests and observability]
  E --> F{Independent runtime has measurable value?}
  F -- No --> G[Keep modular monolith]
  F -- Yes --> H[Extract process and API]
  H --> I[Route traffic gradually]
  I --> J[Measure and retire old path]
~~~

Do not extract a database table first and leave business rules scattered across callers. Move the capability's behavior and authoritative writes behind its boundary. Use expand-and-contract migrations, compatibility windows and rollback plans.

## 8. Common mistakes
- Treating all monoliths as legacy or unscalable.
- Calling a codebase modular without automated dependency checks.
- Extracting services before understanding business invariants.
- Splitting by technical layer.
- Ignoring operational cost and team on-call ownership.
- Keeping synchronous chains so long that the distributed system behaves like one fragile application.

## 9. Interview questions and answers

**Q1. Is a monolith the same as a big ball of mud?**  
No. Monolith describes deployment as one unit; big ball of mud describes tangled internal structure. A modular monolith can have strong boundaries.

**Q2. What is the main benefit of a modular monolith?**  
It combines explicit internal boundaries with simpler deployment and transactions. It can preserve future extraction options without immediately paying for network communication.

**Q3. Can a monolith scale?**  
Yes. Multiple instances can run behind a load balancer. The trade-off is that scaling one capability may require scaling the whole application.

**Q4. When should a module become a microservice?**  
When its boundary is stable, it has clear ownership and independent deployment, scaling, security or fault isolation produces measurable value.

**Q5. What makes a modular monolith genuinely modular?**  
Enforced dependency direction, private implementation, controlled data ownership, explicit public interfaces and automated architecture checks.

**Q6. Why not start every product with microservices?**  
The domain is often uncertain, and the team may not need independent release or scaling. Distribution introduces deployment, observability, security and consistency work before benefits are known.

## 10. Practical exercises
1. Draw an order-management system as a layered monolith, modular monolith and microservices architecture.
2. Define module interfaces and data ownership for Order, Inventory and Payment.
3. List five signals that justify extracting Inventory into a service.
4. Propose automated rules that prevent Order from accessing Payment persistence internals.
5. Compare failure behavior of an in-process Inventory call with a network call.

**Validation:** State assumptions, measurable benefits, data boundaries, team ownership and operational costs.

## Key takeaways
- Deployment topology and internal modularity are separate dimensions.
- A modular monolith is a valid architecture and an evolutionary starting point.
- Microservices are justified by autonomy, scaling or isolation needs—not service count.
- Extract behavior and data ownership together.

## Further reading
- [Martin Fowler — Monolith First](https://martinfowler.com/bliki/MonolithFirst.html)
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Microsoft — Microservices architecture](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/)
