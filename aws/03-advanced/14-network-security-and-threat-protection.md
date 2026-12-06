# 14. Network Security and Threat Protection

## Learning objectives
- Explain AWS network security layers and private connectivity.
- Understand WAF, Shield, Network Firewall, GuardDuty, Inspector and Security Hub.
- Distinguish preventive, detective and responsive security services.
- Design threat detection and incident response workflows.

## 1. Network defense in depth
Protect network paths with VPC segmentation, security groups, NACLs, routing controls, private endpoints, firewalls and application-layer validation. Network location is not identity: authenticate and authorize service calls even inside private networks.

Segment workloads by trust level and data sensitivity. Restrict east-west communication and outbound egress; broad outbound access can enable data exfiltration or command-and-control traffic.

## 2. AWS WAF and Shield
AWS WAF is a web application firewall that inspects HTTP(S) requests using web ACLs, rules and managed rule groups. It can help mitigate common web exploits, abusive traffic and request patterns. Tune rules to avoid false positives and monitor sampled requests and logs.

AWS Shield provides managed DDoS protection. Shield Standard is included for AWS customers; Shield Advanced provides additional protections and response-related capabilities under its service terms. DDoS defense also requires architecture, scaling, origin protection and operational readiness.

## 3. AWS Network Firewall
AWS Network Firewall provides managed network firewall capabilities for VPC traffic inspection. It supports stateful and stateless rule groups and can be inserted into routing paths. Routing symmetry, AZ resilience, throughput and failure behavior must be designed carefully.

## 4. Threat detection and posture services
- **GuardDuty:** threat detection using supported data sources and findings.
- **Inspector:** vulnerability management for supported compute and software resources.
- **Security Hub:** centralizes and prioritizes security findings and security posture signals from integrated services.
- **AWS Config:** records supported resource configuration and evaluates compliance rules.
- **CloudTrail:** records supported AWS API activity for audit and investigation.

These services detect or aggregate signals; teams still need ownership, triage, containment and remediation workflows.

## 5. Private connectivity
Use VPC endpoints and AWS PrivateLink to access supported services privately. Use VPN or Direct Connect for hybrid paths. Private connectivity reduces public exposure but does not automatically encrypt every path or authorize every caller.

## 6. Incident response workflow
1. Detect and validate the finding.
2. Identify affected account, resource, identity and data.
3. Contain by isolating workloads or revoking credentials.
4. Preserve logs and forensic evidence.
5. Eradicate persistence and remediate the root cause.
6. Recover from trusted artifacts and validated backups.
7. Review lessons, controls and detection coverage.

Pre-plan cross-account incident access and evidence retention. A response role should be available even when ordinary identity systems are impaired.

## 7. Common mistakes
- Treating WAF as a complete application security solution.
- Assuming Shield eliminates DDoS architecture planning.
- Deploying firewalls without validating route symmetry.
- Ignoring outbound egress paths.
- Treating GuardDuty findings as incidents without triage context—or ignoring them.
- Failing to retain CloudTrail and network logs centrally.

## 8. Interview questions and answers

### Q1. What is AWS WAF?
**Answer:** WAF inspects web requests using rules and managed rule groups to block or allow traffic based on request characteristics. It is an application-layer control and requires tuning and monitoring.

### Q2. Compare AWS WAF and AWS Shield.
**Answer:** WAF filters HTTP(S) requests using web rules. Shield focuses on DDoS protection at supported network and application layers. They are complementary.

### Q3. What is GuardDuty?
**Answer:** GuardDuty is a threat detection service that analyzes supported telemetry and produces security findings for suspicious activity. Findings need investigation and response.

### Q4. What is Amazon Inspector?
**Answer:** Inspector identifies vulnerabilities and exposure risks for supported compute resources and software components. Coverage depends on supported resource types and configuration.

### Q5. What is Security Hub?
**Answer:** Security Hub aggregates and prioritizes security findings and posture signals from AWS services and integrations, helping teams manage a consolidated security view.

### Q6. What is AWS Network Firewall?
**Answer:** It is a managed network firewall for inspecting and filtering VPC traffic using stateless and stateful rule groups. Route design and failure behavior are critical.

### Q7. Does a private subnet guarantee security?
**Answer:** No. Private addressing reduces direct internet exposure but does not establish caller identity or application authorization. Workloads still need least privilege, segmentation, encryption and monitoring.

### Q8. What is the difference between preventive and detective controls?
**Answer:** Preventive controls block unsafe actions before they occur. Detective controls identify suspicious behavior or configuration drift after or during operation. Both are necessary.

### Q9. How would you respond to a GuardDuty finding for compromised credentials?
**Answer:** Validate the finding, identify the principal and activity, disable or restrict the credential, revoke sessions where possible, inspect CloudTrail for actions, preserve evidence, assess affected resources and remediate persistence.

### Q10. Why is centralized logging important for security?
**Answer:** It improves cross-account visibility, investigation and retention, and makes it harder for a compromised workload account to alter all evidence. Access and integrity of the log archive must also be protected.

### Q11. What risks arise when inserting a firewall into a VPC route path?
**Answer:** Asymmetric routing, single-AZ dependencies, capacity limits, route propagation mistakes and fail-open/fail-closed behavior can interrupt traffic or bypass inspection. Test both directions and failure scenarios.

### Q12. How do you reduce application-layer attack surface?
**Answer:** Validate inputs, use WAF rules, enforce authentication and authorization, rate-limit sensitive operations, patch dependencies, protect secrets and monitor anomalous behavior.

## 9. Practical exercises
1. Map WAF, Shield, Network Firewall, GuardDuty and Security Hub to preventive, detective or response use cases.
2. Draw an inspected VPC traffic path and identify routing symmetry requirements.
3. Write a response checklist for a compromised IAM access key.
4. Define a centralized log archive design for multiple workload accounts.

## Architecture diagrams: network defense and incident response

### Layered ingress protection

```mermaid
flowchart LR
  CLIENT[Internet client] --> EDGE[CloudFront / edge]
  EDGE --> WAF[AWS WAF rules]
  WAF --> SHIELD[AWS Shield protections]
  SHIELD --> ALB[Application Load Balancer]
  ALB --> APP[Private application targets]
  APP --> DATA[(Private data tier)]
  APP --> EGRESS[Controlled egress / inspection]
```

WAF evaluates HTTP requests at supported integration points; Shield focuses on DDoS protection. Security groups, routing and application authorization remain necessary. Avoid assuming a WAF protects traffic paths that bypass its integration.

### Centralized inspection VPC

```mermaid
flowchart TB
  subgraph SPOKES[Workload VPCs]
    V1[Production VPC]
    V2[Development VPC]
    V3[Shared services VPC]
  end
  V1 --> TGW[Transit Gateway]
  V2 --> TGW
  V3 --> TGW
  TGW --> INSPECT[Inspection VPC]
  INSPECT --> FW[AWS Network Firewall / appliances]
  FW --> DEST[Internet / on-premises / other VPC]
  LOG[Central security logging] <-- FW
```

Central inspection requires symmetric routing, correct route tables, capacity planning and failure-mode analysis. A firewall inserted into a path can become a bottleneck or single point of failure if its topology is not resilient.

### Security finding response workflow

```mermaid
flowchart TD
  FIND[GuardDuty / Inspector / Config finding] --> TRIAGE[Validate severity and scope]
  TRIAGE --> CONTAIN[Contain identity, instance or network path]
  CONTAIN --> PRESERVE[Preserve logs and forensic evidence]
  PRESERVE --> ERADICATE[Remove persistence and rotate exposed credentials]
  ERADICATE --> RECOVER[Restore trusted workload]
  RECOVER --> REVIEW[Root cause and preventive controls]
```

Containment should be proportionate and preserve evidence. Define who can isolate resources and how production recovery is authorized before an incident.


## 10. Key takeaways
- Network security requires segmentation, identity and application authorization.
- WAF, Shield and Network Firewall protect different layers.
- GuardDuty, Inspector and Security Hub support detection and posture workflows.
- Findings require clear ownership and incident response.
- Centralized, protected audit evidence is essential.

## Further reading
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS Shield](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html)
- [AWS Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)
- [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)


## Deep dive: Network threat boundaries and inspection paths

Network security is the combination of reachability, inspection and application-level trust. Start with a data-flow diagram that identifies ingress, east-west traffic, egress, management paths and connections to external networks. Then define which component is allowed to communicate with which destination and why.

### Layered network controls

- **Security groups** are stateful controls attached to network interfaces and should express workload-to-workload intent.
- **Network ACLs** are stateless subnet-level filters useful for additional boundary controls, but are harder to maintain for complex ephemeral-port traffic.
- **AWS Network Firewall** provides managed network inspection and filtering for supported VPC traffic paths.
- **AWS WAF** evaluates HTTP(S) requests using rules such as managed rule groups, rate-based rules and custom match conditions.
- **AWS Shield** provides DDoS protection capabilities; choose the appropriate tier and architecture for the threat profile.
- **Route 53 Resolver DNS Firewall** can help control DNS queries from VPCs.
- **GuardDuty** detects suspicious activity from supported telemetry; it is a detection service, not a packet firewall.

### Ingress and egress are different problems

Ingress controls decide which clients can reach the workload. Egress controls decide where a compromised or misconfigured workload can send data. Teams often focus on inbound security groups and leave outbound access broadly open. Consider controlled egress through inspection points, domain-aware proxies or service endpoints where appropriate. Avoid assuming that a private subnet has no internet egress if it routes through NAT.

### Centralized inspection architecture

~~~mermaid
flowchart LR
  Internet((Internet)) --> Edge[CloudFront / WAF / Shield]
  Edge --> ALB[Public load balancer]
  ALB --> App[Private application tier]
  App --> FW[Central egress inspection]
  FW --> Dest[Approved external destinations]
  App --> VPCE[VPC endpoints]
  VPCE --> AWS[AWS service APIs]
~~~

Actual routing and appliance insertion depend on VPC topology, route tables, Gateway Load Balancer or Network Firewall design. Centralization improves policy consistency but can create bottlenecks and failure dependencies; design for multi-AZ resilience and test route symmetry.

### Incident investigation

When suspicious traffic is detected, preserve relevant logs and timestamps, identify affected ENIs and principals, correlate VPC Flow Logs with DNS, CloudTrail, WAF and workload logs, and determine whether the event is blocked or merely observed. Containment may involve security-group changes, quarantine subnets, credential revocation or workload replacement. Preserve forensic evidence before destroying compromised resources when feasible.

## Additional practical exercise

Design ingress and egress controls for a public API with private workers. Specify WAF rules, security groups, endpoint usage, DNS controls, egress restrictions, logging and incident containment. Explain how a compromised worker could attempt data exfiltration and which controls would detect or prevent it.
