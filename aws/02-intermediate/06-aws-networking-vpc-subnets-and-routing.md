# 06. AWS Networking: VPC, Subnets and Routing

## Learning objectives
- Explain VPCs, CIDR ranges, subnets and route tables.
- Understand Internet Gateways, NAT Gateways and VPC endpoints.
- Compare security groups and network ACLs.
- Design segmented network paths and troubleshoot connectivity.

## 1. Amazon VPC
Amazon Virtual Private Cloud (VPC) provides a logically isolated network for AWS resources. A VPC is created in a Region and spans that Region's Availability Zones. Its IPv4 CIDR defines a private address range; additional IPv4 or IPv6 ranges can be associated subject to service constraints.

Plan CIDRs to avoid overlap with on-premises, peered VPCs and other connected networks. Address planning becomes expensive to change after connectivity is established.

## 2. Subnets
A subnet is a range of IP addresses within one AZ. A subnet is public or private based on its routing and connectivity, not its name:
- A public subnet has a route that directs internet-bound IPv4 traffic to an Internet Gateway, and resources need suitable public addressing and security rules.
- A private subnet has no direct route to an Internet Gateway for inbound internet reachability. It may use NAT for outbound IPv4 access or VPC endpoints for private service access.

A subnet is tied to one AZ. For resilience, create appropriate subnets in multiple AZs.

## 3. Route tables and gateways
Each subnet is associated with a route table. The most specific matching route is selected. A VPC has a local route for communication within its CIDR.

- **Internet Gateway (IGW):** enables internet connectivity for resources with appropriate routes and public addressing.
- **NAT Gateway:** allows private IPv4 resources to initiate outbound internet connections without accepting unsolicited inbound connections through that NAT path. Deploying NAT per AZ can improve resilience but increases cost.
- **Egress-only Internet Gateway:** supports outbound-only IPv6 internet connectivity.
- **VPC endpoints:** provide private connectivity to supported AWS services. Gateway endpoints support selected services such as S3 and DynamoDB; interface endpoints use AWS PrivateLink.

## 4. Security groups and network ACLs

| Feature | Security group | Network ACL |
|---|---|---|
| Scope | Network interface/resource | Subnet |
| State | Stateful | Stateless |
| Rules | Allow rules | Allow and deny rules |
| Return traffic | Automatically tracked | Must be explicitly permitted |
| Typical role | Workload-level traffic control | Additional subnet boundary filter |

Use security groups as the primary workload-level control and NACLs for specific subnet-wide requirements. Neither replaces application authentication and authorization.

## 5. VPC connectivity
- **VPC peering:** point-to-point connectivity between VPCs; peering is not transitive.
- **Transit Gateway:** hub-and-spoke connectivity for many VPCs and supported networks.
- **Site-to-Site VPN:** encrypted connectivity over the internet.
- **Direct Connect:** dedicated network connectivity to AWS; encryption is a separate design consideration.
- **PrivateLink:** private service access without broad network connectivity between consumer and provider VPCs.

Choose based on topology, scale, routing, isolation, cost and operational ownership.

## 6. Example three-tier network
```mermaid
flowchart TB
  Internet --> IGW[Internet Gateway]
  IGW --> Public[Public subnets: ALB / NAT]
  Public --> PrivateApp[Private app subnets]
  PrivateApp --> PrivateDB[Private database subnets]
  PrivateApp --> NAT[NAT Gateway for outbound IPv4]
  PrivateApp --> VPCE[VPC endpoints]
```

Keep databases private and allow only required application-to-database traffic. Do not put a database in a public subnet simply to make connectivity easier.

## 7. Troubleshooting sequence
1. Verify DNS and destination address.
2. Confirm source and destination subnets and CIDRs.
3. Inspect both directions of route tables.
4. Check IGW/NAT/VPC endpoint configuration.
5. Inspect security groups, NACLs and host firewalls.
6. Confirm service listener, TLS and application authentication.
7. Use VPC Flow Logs and Reachability Analyzer where applicable.

## 8. Common mistakes
- CIDR overlap with connected networks.
- Calling a subnet public without a valid IGW route and public addressing.
- Assuming NAT Gateway permits inbound connections.
- Forgetting NACL return-path rules.
- Assuming VPC peering is transitive.
- Using one NAT path as a hidden AZ dependency.
- Treating private IP reachability as authorization.

## 9. Interview questions and answers

### Q1. What is a VPC?
**Answer:** A VPC is a logically isolated virtual network in an AWS Region where resources use defined IP ranges, subnets, routes and network controls.

### Q2. What makes a subnet public?
**Answer:** Its route table directs internet-bound traffic to an Internet Gateway. Resources also need suitable public addressing and security rules to communicate with the internet.

### Q3. Does a private subnet have internet access?
**Answer:** It may have outbound IPv4 access through a NAT Gateway or private access to supported AWS services through VPC endpoints. It does not have direct inbound internet reachability through an IGW route.

### Q4. Compare security groups and NACLs.
**Answer:** Security groups are stateful resource-level allow filters. NACLs are stateless subnet-level allow/deny filters where return traffic must be explicitly permitted.

### Q5. What is a NAT Gateway?
**Answer:** A managed network address translation service that allows private IPv4 resources to initiate outbound connections. It does not provide unsolicited inbound connectivity to those private resources.

### Q6. What is a VPC endpoint?
**Answer:** It provides private connectivity from a VPC to supported AWS services or endpoint services. Endpoint type, DNS, route and endpoint policies affect behavior.

### Q7. Why is VPC peering not a hub-and-spoke solution?
**Answer:** Peering is point-to-point and does not provide transitive routing. Transit Gateway is generally better suited to centralized connectivity across many networks.

### Q8. What is the purpose of a route table?
**Answer:** It determines the next hop for traffic based on destination CIDR or supported route criteria. The most specific matching route is selected.

### Q9. How would you troubleshoot an EC2 instance that cannot reach an RDS database?
**Answer:** Check DNS, CIDR and routes, security-group references, NACL return traffic, host firewall, database listener, TLS, credentials and database connection limits. Test from the actual source instance.

### Q10. Why deploy NAT Gateways across multiple AZs?
**Answer:** A NAT Gateway is AZ-scoped. Using an AZ-local NAT path can reduce cross-AZ dependency and improve resilience, though it increases fixed cost.

### Q11. What is Transit Gateway?
**Answer:** A managed network hub that connects VPCs and supported on-premises networks using centralized routing domains. Route-table design and segmentation remain essential.

## 10. Practical exercises
1. Design public, application-private and database-private subnets across two AZs.
2. Write a traffic matrix listing allowed source, destination, protocol and port for a three-tier service.
3. Compare VPC peering, Transit Gateway and PrivateLink for three connectivity scenarios.
4. Troubleshoot a hypothetical connection failure using routes, security groups, NACLs and flow logs.

## Architecture diagrams: VPC routing and security paths

### Public and private subnet topology across Availability Zones

```mermaid
flowchart TB
  INTERNET((Internet)) --> IGW[Internet Gateway]
  subgraph VPC[VPC CIDR]
    subgraph AZA[Availability Zone A]
      PA[Public subnet A: ALB / NAT]
      PRA[Private app subnet A]
      DBA[Isolated data subnet A]
    end
    subgraph AZB[Availability Zone B]
      PB[Public subnet B: ALB / NAT]
      PRB[Private app subnet B]
      DBB[Isolated data subnet B]
    end
    PA --> PRA
    PB --> PRB
    PRA --> DBA
    PRB --> DBB
  end
  IGW --> PA
  IGW --> PB
  PRA --> NA[NAT Gateway A]
  PRB --> NB[NAT Gateway B]
  NA --> IGW
  NB --> IGW
```

A subnet is public when its route table has a route to an Internet Gateway and the workload has the required public addressing and security configuration. A private subnet may use a NAT Gateway for outbound IPv4 internet access; the NAT Gateway does not permit unsolicited inbound internet connections.

### Packet path and security evaluation

```mermaid
sequenceDiagram
  participant C as Client
  participant IGW as Internet Gateway
  participant ALB as ALB
  participant APP as Application target
  participant DB as Database
  C->>IGW: HTTPS request
  IGW->>ALB: Route to public subnet
  Note over ALB: Subnet NACL and ALB security group
  ALB->>APP: Forward to target port
  Note over APP: App subnet route, NACL and target security group
  APP->>DB: Database connection
  Note over DB: DB security group permits app security group
  DB-->>APP: Query response
  APP-->>ALB: HTTP response
  ALB-->>C: HTTPS response
```

Security groups are stateful and attached to network interfaces; NACLs are stateless subnet-level filters. Return traffic and ephemeral ports therefore need different consideration for NACLs.

### VPC connectivity decision flow

```mermaid
flowchart TD
  A[Need connectivity to AWS service or another network?] --> B{AWS service access?}
  B -->|Yes| C{S3 or DynamoDB gateway endpoint?}
  C -->|Yes| G[Gateway VPC endpoint]
  C -->|No| I[Interface endpoint / PrivateLink]
  B -->|No| D{Another VPC or many networks?}
  D -->|Single simple VPC pair| P[VPC peering]
  D -->|Many VPCs / transitive routing| T[Transit Gateway]
  D -->|On-premises| H[Site-to-Site VPN or Direct Connect]
```

Choose connectivity based on routing scale, transitivity, address overlap, availability and cost. Peering is not transitive; Transit Gateway is designed for hub-and-spoke connectivity.


## 11. Key takeaways
- A VPC is regional; each subnet belongs to one AZ.
- Public/private subnet classification depends on routes and addressing.
- Security groups are stateful; NACLs are stateless.
- NAT supports outbound IPv4 access, not unsolicited inbound access.
- Network reachability is not application authorization.

## Further reading
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)


## Deep dive: How a packet reaches an AWS workload

VPC networking becomes easier when every connection is traced hop by hop. A route table selects a next hop based on the destination. Security groups filter traffic at network interfaces and are stateful. Network ACLs filter at subnet boundaries and are stateless. DNS, host firewalls, application listeners and authentication add separate layers; a successful route lookup alone does not establish end-to-end connectivity.

### Public and private are routing properties

A subnet is commonly called public when its associated route table sends internet-bound IPv4 traffic to an Internet Gateway. A resource also needs a public address and suitable security rules to communicate directly with the internet. A private subnet does not have that direct route. It may reach the internet through a NAT Gateway, or access supported AWS services through VPC endpoints without using public internet routing.

~~~mermaid
flowchart TB
  Internet((Internet)) --> IGW[Internet Gateway]
  IGW --> Public[Public subnet: load balancer]
  Public --> App[Private application subnet]
  App --> DB[Private database subnet]
  App --> NAT[NAT Gateway in public subnet]
  NAT --> IGW
  App --> S3EP[S3 gateway endpoint]
  S3EP --> S3[(Amazon S3)]
~~~

### Route selection and return paths

VPC route tables use the most specific matching route. A subnet has an implicit association with the main route table unless explicitly associated with another. When troubleshooting, inspect both the forward and return path, including routes in connected VPCs, Transit Gateway route tables and on-premises routers. A route in one direction does not guarantee a valid reverse route.

### Security group versus NACL behavior

Security groups are attached to network interfaces and track connection state. If inbound traffic is allowed, response traffic is automatically permitted by the stateful connection tracking model. NACLs apply at subnet boundaries, evaluate ordered rules and are stateless, so both directions and ephemeral return ports must be allowed. Keep rules narrow and document the traffic matrix.

### NAT Gateway availability and cost

A NAT Gateway is AZ-scoped. If private subnets in multiple AZs all use one NAT Gateway in a single AZ, they depend on that AZ and may incur cross-AZ transfer. Deploying NAT per AZ can improve isolation and resilience but adds hourly and data-processing cost. For supported AWS service access, gateway or interface endpoints may reduce NAT dependence and keep traffic on private AWS connectivity.

### Connectivity choices

| Need | Common option | Trade-off |
|---|---|---|
| Two VPCs, limited point-to-point topology | VPC peering | Non-transitive; route management grows with mesh size |
| Many VPCs and on-premises networks | Transit Gateway | Central routing and segmentation; attachment and data costs |
| Private access to a provider service | PrivateLink | Narrow service access without broad VPC routing |
| Encrypted connection over internet | Site-to-Site VPN | Variable internet path characteristics |
| Dedicated connectivity from a site | Direct Connect | Dedicated path; encryption must be designed separately |

### A disciplined connectivity troubleshooting sequence

1. Resolve the hostname and verify the destination IP.
2. Confirm source and destination ENIs, subnets and CIDRs.
3. Inspect subnet route tables and the most-specific matching routes.
4. Verify IGW, NAT, endpoint, peering or Transit Gateway routes.
5. Check security groups on both sides and NACL rules in both directions.
6. Inspect host firewall, listening port, TLS and application authentication.
7. Use VPC Flow Logs to identify accepted or rejected traffic and Reachability Analyzer to reason about supported network paths.

## Additional practical exercise

Design a three-tier VPC across two AZs. Produce a traffic matrix for internet-to-ALB, ALB-to-application, application-to-database and application-to-S3. For each flow, identify routes, security-group rules, NACL considerations and the diagnostic evidence you would collect if it failed.
