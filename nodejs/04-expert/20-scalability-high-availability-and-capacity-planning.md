# Scalability, High Availability and Capacity Planning

## Learning objectives
Design Node.js services that scale predictably and remain available during load and component failure.

## Core concepts
- Scale vertically by increasing resources and horizontally by adding instances. Horizontal scaling requires stateless request handling or shared external state, load balancing and deliberate session strategy.
- Capacity planning starts with workload assumptions: request rate, payload sizes, CPU per request, memory per connection, dependency limits, peak-to-average ratio and growth. Validate assumptions with load tests.
- Availability depends on redundancy, health checks, failure domains, deployment strategy and dependency behavior. Replica count alone does not create resilience if all replicas share one failing dependency or zone.
- Use backpressure, admission control, queue limits and load shedding to protect the system under overload. Autoscaling reacts with delay; it is not a substitute for overload protection.

## Architecture flow
```text
clients -> load balancer -> Node replica pool
                         -> Node replica pool
                              |
                    shared cache / database / queue
                              |
                 metrics -> autoscaling / alerting
```

## Production considerations
Set explicit capacity targets and headroom. Understand per-instance connection limits and aggregate downstream load. Use readiness separately from liveness; a dependency outage should not necessarily trigger a restart storm.

## Interview questions
1. How would you scale a stateful Node application horizontally?
2. How do you estimate required replicas from throughput and CPU budgets?
3. Why can aggressive autoscaling worsen a database outage?
4. How do you design graceful degradation when a dependency is unavailable?

A strong answer states assumptions, estimates resource needs, identifies bottlenecks and describes overload behavior—not just “add more instances.”

## Practical exercise
Capacity-plan an API at peak traffic. Estimate CPU, memory, DB connections and queue throughput; identify the first bottleneck and propose a load-shedding policy.

## Further reading
- https://nodejs.org/api/cluster.html
- https://sre.google/sre-book/handling-overload/
