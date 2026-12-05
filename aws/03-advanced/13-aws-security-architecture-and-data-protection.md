# 13. AWS Security Architecture and Data Protection

## Learning objectives
- Apply defense in depth and least privilege to AWS workloads.
- Understand KMS, envelope encryption, Secrets Manager and Parameter Store.
- Explain data protection, TLS, key policies and certificate management.
- Design security controls across identity, network, compute and data layers.

## 1. Security architecture
Security architecture begins with assets, threat actors, trust boundaries and business impact. Apply preventive, detective and responsive controls across identity, network, compute, application and data. Security is a continuous operating discipline, not a one-time configuration task.

Use a threat model to identify data flows, entry points, privileged paths, sensitive data and failure consequences. Prioritize controls according to risk and verify them through testing and audit evidence.

## 2. AWS Key Management Service
AWS KMS manages cryptographic keys and cryptographic operations. A KMS key is controlled by key policies, IAM policies where applicable, grants and service integrations. Key policy design is critical: a principal may have IAM permission but still be unable to use a key if key policy or grants do not permit it.

### 2.1 Envelope encryption
Envelope encryption uses a data key to encrypt application data; the data key is itself encrypted under a KMS key. The application or integrated service stores ciphertext and encrypted data key, then requests authorized decryption when needed. This avoids sending large data payloads through the KMS key operation.

### 2.2 Key lifecycle
Define key ownership, rotation policy, deletion safeguards, grants, cross-account use and recovery requirements. Disabling or scheduling deletion of a key can make dependent data unavailable. Test key access and recovery procedures.

## 3. Secrets Manager and Parameter Store
- **Secrets Manager** is designed for secret storage, access control, auditing and rotation workflows.
- **Systems Manager Parameter Store** stores configuration parameters and supports secure string values integrated with KMS.

Choose based on rotation, lifecycle, integration, hierarchy and cost requirements. Neither service makes a secret safe if IAM permissions are overly broad or values are logged.

## 4. Encryption and certificates
Encrypt sensitive data in transit using TLS and at rest using service-supported encryption. AWS Certificate Manager (ACM) provisions and manages supported TLS certificates for integrated services. Understand certificate validation, renewal, private CA requirements and service-region constraints.

Encryption does not replace access control. A principal that can decrypt data or use a key may still be an authorized data-exposure path.

## 5. Data protection controls
- Classify data and define retention/deletion.
- Restrict access using IAM and resource policies.
- Use private connectivity where appropriate.
- Enable service logging and audit trails.
- Protect backups and replicas with encryption and access controls.
- Avoid sensitive information in logs, traces, tags and support artifacts.
- Review cross-account and cross-Region replication permissions.

## 6. Common mistakes
- Assuming encryption alone prevents data exposure.
- Granting broad KMS key usage or administration.
- Storing credentials in source code or logs.
- Confusing Parameter Store configuration with a full secret-rotation workflow.
- Deleting or disabling keys without dependency analysis.
- Forgetting that replicas, backups and logs may contain sensitive data.

## 7. Interview questions and answers

### Q1. What is AWS KMS?
**Answer:** KMS is a managed service for creating and controlling cryptographic keys and performing supported cryptographic operations. Policies and grants determine who can administer or use keys.

### Q2. Explain envelope encryption.
**Answer:** Data is encrypted using a data key, and that data key is encrypted under a KMS key. The encrypted data key is stored with ciphertext and decrypted only by authorized principals when needed.

### Q3. Why is a KMS key policy important?
**Answer:** It is a primary access-control mechanism for a KMS key. IAM allows alone may not be sufficient unless the key policy enables IAM policy delegation or otherwise authorizes the principal.

### Q4. Compare Secrets Manager and Parameter Store.
**Answer:** Secrets Manager focuses on secret lifecycle and rotation integrations. Parameter Store provides hierarchical configuration and secure parameter storage. Choose based on rotation, integrations, access patterns and cost.

### Q5. Does encryption at rest protect data from an authorized compromised application?
**Answer:** Not necessarily. If the compromised application identity can retrieve plaintext or use decryption permissions, encryption at rest may not prevent exposure. Least privilege and application controls remain necessary.

### Q6. What is key rotation?
**Answer:** It changes cryptographic key material according to a defined policy or process. Rotation does not automatically re-encrypt every existing object in every service; understand service-specific behavior.

### Q7. What happens if a KMS key is disabled?
**Answer:** Operations requiring that key can fail, making encrypted data unavailable until the key is re-enabled or an appropriate recovery path exists. Key state changes should be controlled and monitored.

### Q8. How should application secrets be accessed?
**Answer:** Give the workload a least-privilege role, retrieve secrets at runtime through an approved service, avoid logging values and rotate them with tested overlap and rollout procedures.

### Q9. What does ACM provide?
**Answer:** ACM provisions and manages supported public and private certificates for integrated AWS services. Certificate use depends on service and Region constraints.

### Q10. How do you secure backups?
**Answer:** Encrypt them, restrict access, define retention and deletion, separate administrative permissions where appropriate, and regularly test restoration and integrity.

### Q11. What is defense in depth?
**Answer:** It layers identity, network, compute, application and data controls so a single control failure does not automatically expose the workload.

### Q12. How would you investigate suspected secret exposure?
**Answer:** Revoke or rotate affected credentials, identify where they were exposed, inspect access logs and usage, contain impacted identities, preserve evidence and remove the secret from active artifacts and history where possible.

## 8. Practical exercises
1. Draw an envelope-encryption flow with an application data key and KMS key.
2. Compare Secrets Manager and Parameter Store for database credentials and ordinary application configuration.
3. Create a data protection matrix for primary data, backups, logs and replicas.
4. Design a safe key-disable and key-deletion approval process.

## 9. Key takeaways
- KMS key policies and IAM permissions work together.
- Envelope encryption is a common pattern for protecting application data.
- Secrets need lifecycle, rotation and least-privilege access.
- Encryption does not replace authorization or data governance.
- Backups, replicas and logs must be included in data protection design.

## Further reading
- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Envelope encryption](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
