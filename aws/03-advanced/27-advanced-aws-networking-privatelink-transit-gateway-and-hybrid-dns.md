# 27. Advanced AWS Networking: PrivateLink, Transit Gateway and Hybrid DNS

## Learning objectives
- Compare VPC peering, Transit Gateway and AWS PrivateLink.
- Explain interface and gateway VPC endpoints and endpoint policies.
- Design hub-and-spoke network connectivity and centralized inspection.
- Understand hybrid DNS resolution and private hosted zones.
- Troubleshoot route propagation, DNS, CIDR overlap and asymmetric paths.

## 1. Why advanced networking matters

A single VPC with a public subnet is easy to understand. Enterprise networks often contain many accounts, VPCs, on-premises networks, SaaS dependencies and shared services. The challenge becomes controlling reachability, avoiding overlapping address ranges, centralizing inspection and keeping DNS behavior predictable.

Networking has at least four separate questions:
1. **Addressing:** which IP ranges belong to each network?
2. **Routing:** which next hop is selected for a destination?
3. **Reachability and security:** which network and workload controls permit traffic?
4. **Name resolution:** how does a client discover the correct endpoint?

A route does not grant application authorization, and a private IP does not automatically mean a service is trusted.

## 2. VPC peering

VPC peering connects two VPCs using private IP addresses. It is useful for relatively simple one-to-one connectivity, but it is not transitive: a VPC cannot use another peered VPC as a router to reach a third VPC.

Considerations:
- CIDR ranges must not overlap for peering.
- Routes must be configured on both sides.
- Security groups and NACLs still apply.
- Peering does not provide centralized transitive routing.
- Large meshes become difficult to operate as the number of VPCs grows.

## 3. AWS Transit Gateway

Transit Gateway acts as a regional network hub for connecting VPCs and supported hybrid networks. Attachments connect VPCs, VPNs and Direct Connect gateways according to supported configurations. Transit Gateway route tables control which attachments can communicate.

### Hub-and-spoke topology

```mermaid
flowchart TB
  subgraph SPOKES[Spoke networks]
    V1[Production VPC]
    V2[Development VPC]
    V3[Shared services VPC]
    VPN[Site-to-Site VPN]
    DX[Direct Connect gateway]
  end
  V1 --> TGW[Transit Gateway]
  V2 --> TGW
  V3 --> TGW
  VPN --> TGW
  DX --> TGW
  TGW --> INSPECT[Inspection VPC attachment]
  INSPECT --> FW[Firewall / inspection appliances]
```

Use separate Transit Gateway route tables to segment production, non-production, shared services and inspection paths. Association and propagation are distinct concepts: an attachment is associated with a route table for lookups, while its routes may be propagated into one or more route tables.

## 4. AWS PrivateLink

PrivateLink provides private connectivity to supported services without requiring consumers to route traffic across the provider's VPC network. A common pattern uses an endpoint service backed by a Network Load Balancer and interface endpoints in consumer VPCs.

### Provider-consumer service access

```mermaid
flowchart LR
  subgraph PROVIDER[Provider account]
    APP[Private service]
    NLB[Network Load Balancer]
    APP --> NLB
    SVC[Endpoint service] --> NLB
  end
  subgraph CONSUMER[Consumer account]
    EP[Interface VPC endpoint]
    CLIENT[Consumer application]
    CLIENT --> EP
  end
  EP -->|PrivateLink connection| SVC
```

PrivateLink is useful for exposing a service privately to other VPCs or accounts without broad network-level connectivity. Consumers generally do not need routes to the provider's CIDR. Validate endpoint service acceptance, DNS, security groups and supported AZs.

## 5. VPC endpoints

### Gateway endpoints
Gateway endpoints provide private routing to supported services such as S3 and DynamoDB through route tables. They do not use endpoint ENIs and do not incur the same per-endpoint hourly model as interface endpoints; check current pricing and regional support.

### Interface endpoints
Interface endpoints create endpoint network interfaces in selected subnets and use AWS PrivateLink. They are used for many AWS services and supported endpoint services. DNS configuration determines whether normal service names resolve to endpoint addresses.

### Endpoint policies
An endpoint policy controls which principals and resources may be accessed through that endpoint. It is an additional restriction, not a replacement for IAM identity policies or resource policies.

## 6. Hybrid DNS

Hybrid applications often need on-premises clients to resolve private AWS service names and AWS workloads to resolve on-premises names.

Route 53 Resolver provides inbound and outbound endpoints:
- **Inbound endpoint:** allows DNS queries from connected networks into Route 53 Resolver.
- **Outbound endpoint:** forwards queries from VPCs to DNS resolvers on connected networks using forwarding rules.
- **Resolver rules:** specify which domain suffixes should be forwarded and to which targets.
- **Private hosted zones:** provide private DNS records associated with selected VPCs.

### Hybrid DNS resolution

```mermaid
flowchart LR
  ONPREM[On-premises DNS client] --> FW[Conditional forwarder]
  FW --> IN[Route 53 Resolver inbound endpoint]
  IN --> PHZ[Private hosted zone]
  VPC[Workload in VPC] --> OUT[Route 53 Resolver outbound endpoint]
  OUT --> RULE[Resolver forwarding rule]
  RULE --> DNS[On-premises DNS server]
```

Avoid forwarding loops. Document which resolver is authoritative for each namespace, how overlapping private hosted zones behave and how failover works if a resolver endpoint or network path is unavailable.

## 7. IP address management and CIDR planning

Overlapping CIDRs complicate peering, routing, migration and hybrid connectivity. Plan IP space before creating VPCs:
- Allocate non-overlapping ranges by Region, environment and business unit.
- Reserve growth space for additional subnets and accounts.
- Track allocations centrally with Amazon VPC IP Address Manager (IPAM) where appropriate.
- Consider IPv6 alongside IPv4 and plan egress/security policies.
- Monitor subnet free addresses, especially for ENI-heavy services such as containers and interface endpoints.

## 8. Network troubleshooting sequence

```mermaid
flowchart TD
  ISSUE[Connection failure] --> DNS{Does name resolve correctly?}
  DNS -->|No| RES[Check hosted zone, Resolver rules and DNS attributes]
  DNS -->|Yes| ROUTE{Is there a route in both directions?}
  ROUTE -->|No| RT[Check route tables, propagation and attachments]
  ROUTE -->|Yes| SEC{Do security controls permit traffic?}
  SEC -->|No| ACL[Check SG, NACL, endpoint and firewall policies]
  SEC -->|Yes| PATH[Check target health, listener and application]
  PATH --> LOGS[Use Flow Logs, Reachability Analyzer and service logs]
```

Use VPC Flow Logs for traffic metadata, Reachability Analyzer for supported configuration-path analysis, and packet/application diagnostics for issues that configuration analysis cannot prove.

## 9. Common mistakes
- Assuming VPC peering is transitive.
- Treating Transit Gateway as automatically permitting all attached networks.
- Forgetting both route directions or asymmetric routing.
- Assuming a VPC endpoint policy grants IAM permission.
- Creating overlapping CIDR ranges.
- Building hybrid DNS forwarding loops.
- Assuming PrivateLink gives consumers general access to the provider VPC.
- Ignoring subnet IP capacity for endpoint ENIs and workloads.

## 10. Interview questions and answers

### Q1. Compare VPC peering and Transit Gateway.
**Answer:** Peering connects VPC pairs and is non-transitive. Transit Gateway provides a hub for many VPCs and supported hybrid attachments, with route-table segmentation and centralized routing.

### Q2. What problem does PrivateLink solve?
**Answer:** It exposes supported services privately to consumers without requiring broad network connectivity or routing to the provider VPC CIDR.

### Q3. Compare gateway and interface endpoints.
**Answer:** Gateway endpoints add routes for supported services such as S3 and DynamoDB. Interface endpoints create private network interfaces and use PrivateLink for supported services.

### Q4. Does an endpoint policy replace IAM?
**Answer:** No. It is an additional access restriction. Identity policies, resource policies and service-specific authorization still matter.

### Q5. What is Transit Gateway route-table association?
**Answer:** It selects the Transit Gateway route table used for lookups for traffic arriving from an attachment. Propagation controls which attachment routes are inserted into route tables.

### Q6. What is a Route 53 Resolver inbound endpoint?
**Answer:** It lets DNS clients from connected networks query Route 53 Resolver for records such as private hosted zone names.

### Q7. Why avoid overlapping CIDRs?
**Answer:** Overlap makes routing ambiguous and prevents or complicates common connectivity patterns such as peering, VPN and migration.

### Q8. How would you troubleshoot a private service that does not resolve?
**Answer:** Check VPC DNS attributes, private hosted zone associations, Resolver rules and endpoints, forwarding paths, security controls and whether the client uses the expected resolver.

## 11. Practical exercises
1. Design a three-VPC Transit Gateway hub-and-spoke with production and development isolation.
2. Expose a sample internal service using PrivateLink and document consumer acceptance and DNS.
3. Compare S3 gateway endpoint and interface endpoint behavior for a workload.
4. Draw bidirectional DNS resolution between an on-premises domain and a private hosted zone.
5. Create an IP allocation plan for multiple accounts and Regions without CIDR overlap.

## 12. Key takeaways
- Peering, Transit Gateway and PrivateLink solve different connectivity problems.
- Routing, DNS, network filtering and application authorization are separate layers.
- VPC endpoints keep supported service traffic on private paths but do not replace IAM.
- Hybrid DNS needs clear namespace ownership and loop-free forwarding.
- CIDR and IPAM planning should precede large-scale network growth.

## Further reading
- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)
- [VPC IPAM](https://docs.aws.amazon.com/vpc/latest/ipam/what-it-is-ipam.html)
