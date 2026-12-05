# 04. Compute Fundamentals: Amazon EC2 and Auto Scaling

## Learning objectives
- Explain EC2 instances, AMIs, instance types, key pairs and security groups.
- Understand instance lifecycle, storage attachment and user data.
- Compare On-Demand, Savings Plans, Reserved and Spot purchasing options.
- Explain launch templates, Auto Scaling groups and health checks.
- Operate compute workloads with secure and cost-aware defaults.

## 1. Amazon EC2
Amazon Elastic Compute Cloud (EC2) provides resizable virtual compute capacity. An EC2 instance is a virtual server configured with an AMI, instance type, network placement, storage, IAM role and security controls.

### 1.1 Amazon Machine Images
An Amazon Machine Image (AMI) defines the software and configuration baseline used to launch an instance, including an operating system and optionally preinstalled software. Prefer trusted, maintained images; patch and rebuild images through a repeatable process.

### 1.2 Instance types
Instance families target different resource profiles: general purpose, compute optimized, memory optimized, storage optimized and accelerated computing. Choose using measured CPU, memory, network and storage requirements rather than family names alone. Availability varies by Region and AZ.

### 1.3 Instance lifecycle
Instances can be pending, running, stopping, stopped, shutting down or terminated. Stop/start is not identical to reboot: some instance-store data is ephemeral, public IPv4 behavior may change depending on allocation, and underlying host placement can change. Termination deletes the instance and may delete attached volumes depending on configuration.

## 2. Networking and access
An instance is launched into a VPC subnet and receives network interfaces and addresses. Security groups act as stateful virtual firewalls. Restrict inbound access to required sources; avoid exposing SSH or RDP broadly to the internet.

Use Systems Manager Session Manager or a controlled bastion/VPN pattern where suitable. Attach an IAM instance profile through a role to grant API permissions. Do not bake credentials into AMIs or user data.

## 3. Storage and bootstrap
EBS provides persistent block volumes for supported instance types and configurations. Instance store provides host-attached ephemeral storage. Back up important data and understand deletion behavior before changing termination settings.

EC2 user data can run bootstrap scripts during instance launch, commonly for initial configuration. It is not a secret store: user data can be retrievable by authorized users and should not contain passwords or access keys. Prefer immutable images and configuration automation for repeatable deployments.

## 4. Launch templates and Auto Scaling
A launch template defines instance launch parameters such as AMI, instance type, networking, storage, security groups and IAM instance profile. An Auto Scaling group (ASG) maintains desired capacity across selected subnets/AZs and can scale based on policies.

Scaling policies include target tracking, step scaling and scheduled scaling. Select metrics that represent demand, such as request count per target or queue depth, where appropriate. CPU-only scaling can miss application bottlenecks.

Health checks can use EC2 status or load-balancer health. A replacement policy should not repeatedly terminate instances for transient application issues without understanding the signal.

### 4.1 Scaling flow
```mermaid
flowchart TD
  M[CloudWatch metric] --> P[Scaling policy]
  P --> ASG[Auto Scaling group]
  ASG --> LT[Launch template]
  LT --> EC2[New EC2 instance]
  EC2 --> HC[Health checks]
  HC -->|Healthy| LB[Load balancer target]
  HC -->|Unhealthy| ASG
```

## 5. Pricing and purchasing
- **On-Demand:** flexible usage without long-term commitment.
- **Savings Plans:** commitment to a consistent amount of eligible compute usage for a term.
- **Reserved Instances:** pricing commitment for eligible configurations/services; understand flexibility rules.
- **Spot Instances:** spare capacity at lower cost but can be interrupted. Use for fault-tolerant, checkpointable or stateless work.

Compare effective cost, flexibility, interruption risk, licensing and utilization. Pricing details change; use current pricing tools and service terms.

## 6. Production practices
Use multiple AZs for resilient ASGs, load balancer health checks, immutable or versioned AMIs, patch management, instance profiles, encrypted EBS volumes, monitoring and termination lifecycle hooks when work must drain gracefully. Set desired/min/max capacity intentionally and test scale-in behavior.

## 7. Common mistakes
- Opening SSH/RDP to all IPv4 sources.
- Using static keys in user data or AMIs.
- Treating instance store as durable storage.
- Scaling only on CPU without validating workload signals.
- Forgetting ASG subnet/AZ capacity and quotas.
- Using Spot for workloads that cannot tolerate interruption.
- Assuming stopped and terminated instances have identical storage behavior.

## 8. Interview questions and answers

### Q1. What is Amazon EC2?
**Answer:** EC2 provides virtual compute instances with configurable CPU, memory, networking, storage and operating-system choices. Customers manage the guest OS and applications.

### Q2. What is an AMI?
**Answer:** An AMI is an image used to launch EC2 instances. It defines the operating-system and software baseline and may include configuration and block-device mappings.

### Q3. What is the difference between EBS and instance store?
**Answer:** EBS is network-attached block storage designed for persistence beyond an instance lifecycle when configured accordingly. Instance store is host-attached ephemeral storage and data may be lost when the instance stops, terminates or the host fails.

### Q4. What is a security group?
**Answer:** A stateful virtual firewall associated with network interfaces or resources. It controls allowed inbound and outbound traffic and tracks connection state.

### Q5. What is an EC2 instance profile?
**Answer:** It is the container used to pass an IAM role to an EC2 instance so applications can obtain temporary credentials for permitted AWS API calls.

### Q6. What is an Auto Scaling group?
**Answer:** An ASG maintains a desired number or range of EC2 instances across configured subnets and can replace unhealthy instances or adjust capacity based on scaling policies.

### Q7. Compare target tracking and scheduled scaling.
**Answer:** Target tracking adjusts capacity to maintain a metric near a target, while scheduled scaling changes capacity at known times. Both require realistic limits and workload validation.

### Q8. Why use a launch template?
**Answer:** It centralizes versioned instance launch settings and supports consistent launches, Auto Scaling and controlled configuration updates.

### Q9. When should Spot Instances be used?
**Answer:** For interruptible workloads such as batch processing, distributed workers and fault-tolerant compute that can checkpoint or retry. Do not use Spot as the sole capacity for non-interruptible critical work without a resilient fallback.

### Q10. What is the difference between stopping and terminating an instance?
**Answer:** Stopping powers off an EBS-backed instance while preserving configured EBS volumes; terminating deletes the instance and may delete volumes marked for deletion on termination. Instance-store data is ephemeral.

### Q11. How would you secure an EC2-hosted application?
**Answer:** Use private subnets where possible, narrow security groups, IAM instance profiles, patched images, encrypted storage, managed access such as Session Manager, monitoring and no embedded secrets.

### Q12. Why might an ASG fail to launch instances?
**Answer:** Possible causes include invalid launch template settings, unavailable instance capacity, quota limits, subnet IP exhaustion, IAM permission errors, incompatible AMIs or placement constraints. Inspect ASG activity history and launch errors.

## 9. Practical exercises
1. Design an EC2 launch template for a web service and document AMI, instance type, role, subnet and security-group choices.
2. Draw an ASG across two AZs behind a load balancer.
3. Compare On-Demand and Spot for a batch worker; include interruption and retry behavior.
4. Create a scaling policy proposal using request count or queue depth rather than relying only on CPU.

## 10. Key takeaways
- EC2 provides configurable virtual compute; customers manage guest OS and application layers.
- AMIs and launch templates support repeatable provisioning.
- ASGs maintain capacity and replace unhealthy instances.
- EBS and instance store have different durability semantics.
- Secure access with roles and restricted network paths, not embedded credentials.

## Further reading
- [Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
- [Launch templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
- [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/)
