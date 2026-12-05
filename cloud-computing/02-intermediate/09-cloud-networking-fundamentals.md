# 09. Cloud Networking: VPCs, Subnets, Routing and Connectivity

## Learning objectives

- Explain virtual networks, CIDR ranges, subnets, route tables, gateways and traffic filters.
- Trace inbound, east-west and outbound traffic through a cloud network.
- Design private application tiers and controlled connectivity to the internet and on-premises networks.
- Troubleshoot reachability using routes, firewall rules, DNS and flow telemetry.

## 1. Virtual networks and address planning

A virtual private cloud (VPC), virtual network (VNet) or equivalent is a logically isolated network boundary in a cloud environment. It is assigned one or more IP address ranges expressed in CIDR notation.

Example: `10.20.0.0/16` contains a larger address space that can be divided into smaller subnets such as `10.20.1.0/24` and `10.20.2.0/24`.

Plan address ranges before deployment:
- Avoid overlap with corporate networks, VPN peers, other VPCs and future acquisitions.
- Reserve ranges for growth and separate environments where required.
- Understand provider-reserved addresses and subnet sizing rules.
- Plan IPv6 explicitly rather than assuming IPv4-only architecture.

## 2. Subnets and routing

A subnet is an IP range associated with a network segment and often a specific zone. A route table maps destination prefixes to next hops. A subnet is commonly called public when its route table provides a path to an internet gateway and its resources have the required public addressing and policy; a route alone does not make a service reachable.

```mermaid
flowchart TB
  IN[Internet] --> IGW[Internet gateway]
  IGW --> LB[Public load balancer]
  LB --> APP[Private application subnet]
  APP --> DB[(Private database subnet)]
  APP --> NAT[NAT / egress gateway]
  NAT --> IGW
```

The exact path also depends on network ACLs, security groups, host firewalls, route propagation and service endpoints.

## 3. Security groups and network ACLs

Cloud providers offer stateful and/or stateless traffic filters. A common model is:
- Security group / instance firewall: stateful rules attached to interfaces or resources.
- Network ACL: subnet-level rules, often stateless and evaluated in order.
- Host firewall: operating-system-level filtering.

Never assume rule semantics are identical across providers. Document source, destination, protocol and port for every allowed path. Prefer referencing workload identities or security groups over broad CIDR ranges when supported.

## 4. Internet access and private connectivity

- **Internet gateway:** provides a route between a virtual network and the public internet.
- **NAT gateway/service:** lets private resources initiate outbound connections without accepting unsolicited inbound connections through that NAT mapping.
- **Private endpoint/service endpoint:** provides private access to supported managed services.
- **VPN:** encrypted connectivity over an untrusted network, commonly using IPsec.
- **Dedicated private connectivity:** provider/carrier connectivity for predictable private network paths.
- **Peering/transit hub:** connects network environments; transitive routing and route propagation are provider-specific.

NAT is not a general-purpose firewall. Egress filtering, DNS controls and application-layer policy may still be needed.

## 5. DNS and traffic flow

DNS resolves names to records and is often involved in service discovery, private service access and global routing. A complete request path may include public DNS, CDN, WAF, load balancer, subnet routing, security rules and service discovery.

When troubleshooting, check in order:
1. Name resolution and record target.
2. Source and destination IP/port.
3. Route table and next hop in both directions.
4. Network filters and host firewall.
5. Listener, TLS certificate and application health.
6. Return path, NAT state and asymmetric routing.
7. Flow logs, packet captures or provider diagnostics.

## 6. Segmentation and reference architecture

Separate public entry points from application and data tiers. Use distinct environments and trust zones where the risk model requires them. Private subnets reduce direct exposure but do not replace identity, encryption or application authorization.

Example segmentation:
- Edge/public: load balancer, WAF and ingress.
- Application: private API and worker services.
- Data: databases and caches reachable only from approved application identities.
- Management: controlled administrative access, logging and monitoring.

## 7. Availability, performance and cost

Consider:
- Redundant gateways and load balancers across zones.
- DNS TTL and health-based routing behavior.
- MTU, packet fragmentation, connection tracking and ephemeral port exhaustion.
- NAT gateway hourly and data processing charges.
- Inter-zone, inter-region and internet egress fees.
- Private endpoint scale, DNS integration and routing limits.
- Throughput and latency of VPN or dedicated connectivity.

A network topology can be highly available while a single NAT gateway, DNS resolver or firewall appliance remains a bottleneck.

## 8. Common mistakes

- Overlapping CIDRs that prevent peering or VPN routing.
- Assuming a public subnet automatically makes every instance public.
- Exposing databases to broad source ranges.
- Treating NAT as inbound protection and complete egress control.
- Forgetting return routes or stateful/stateless rule differences.
- Ignoring private DNS and endpoint resolution.
- Debugging application code before validating the network path.

## 9. Interview questions and answers

### Q1. Explain the purpose of a VPC or virtual network.
**Answer:** It provides a logically isolated network boundary where teams define address ranges, subnets, routes and connectivity. It is the foundation for controlling workload reachability and segmentation.

### Q2. What is the difference between a public and private subnet?
**Answer:** The distinction is determined by routing and reachability, not simply by the subnet name. A subnet is public when its route table and gateway configuration permit direct public connectivity; private workloads typically use controlled egress or private endpoints.

### Q3. How does DNS participate in a web request?
**Answer:** DNS resolves a name to records such as IP addresses or aliases. Caching and TTLs affect how quickly changes propagate. DNS health checks and failover do not replace application-level health validation.

### Q4. Compare security groups and network ACLs.
**Answer:** Security groups are commonly stateful controls attached to network interfaces or resources. Network ACLs are commonly stateless subnet-level filters. Exact semantics vary by provider; use both as layered controls without assuming one replaces host and application authorization.

### Q5. What is NAT used for?
**Answer:** Network Address Translation allows private resources to initiate outbound connections using translated addresses without accepting unsolicited inbound connections through that path. NAT is not a substitute for egress filtering or workload identity.

### Q6. Compare VPN and dedicated private connectivity.
**Answer:** VPN commonly uses encrypted tunnels over shared networks and can be deployed quickly. Dedicated connectivity provides a private network path with more predictable characteristics but still needs encryption decisions, redundancy and routing controls.

### Q7. What is a VPC endpoint or private service endpoint?
**Answer:** It provides private connectivity from a virtual network to a supported service without sending traffic through a public internet path. Verify DNS, route policy, endpoint policy and service support.

### Q8. How would you troubleshoot an application that cannot connect to a database?
**Answer:** Trace name resolution, source/destination addresses, routes, security rules, network ACLs, firewall policy, TLS, database listener, authentication and connection limits. Test from the actual workload network namespace and correlate flow logs with application errors.

### Q9. What causes asymmetric routing problems?
**Answer:** Forward and return traffic follow different paths, often due to multiple gateways, route propagation or firewall state. Stateful middleboxes may drop return packets. Inspect both directions and simplify route ownership.

### Q10. How do you design network segmentation for a three-tier application?
**Answer:** Place edge, application and data tiers in separate subnets or security zones; allow only required flows between them; restrict database access to application identities and network sources; centralize egress controls; and log policy changes and denied traffic.

### Q11. Why is private networking not equivalent to application security?
**Answer:** Internal networks can be compromised or misconfigured. Authenticate and authorize every service interaction, encrypt sensitive traffic, use least privilege and monitor east-west traffic.

## 10. Practical exercises

1. Allocate non-overlapping CIDRs for dev, staging and production and split each into public, application and data subnets across two zones.
2. Trace a browser request to a private API and database. List every hop, port and security rule.
3. Design secure outbound access for private workers, including DNS, NAT, private endpoints and egress restrictions.
4. Create a troubleshooting runbook for a connection timeout using route tables, flow logs and host-level checks.

## Key takeaways

- Routing determines paths; security policy determines which traffic is allowed.
- Subnet labels alone do not establish reachability or security.
- Address planning, DNS, return paths and egress design are essential.
- Build layered controls and validate network flows with observable evidence.

## Further reading

- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 — Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632)
- [NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [Cloudflare Learning Center: What is a VPC?](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)
