# 03. Identity and Access Management (IAM)

## Learning objectives
- Distinguish authentication, authorization, identities and resources.
- Understand IAM users, groups, roles, policies and trust policies.
- Explain policy evaluation, temporary credentials, STS and federation.
- Apply least privilege and troubleshoot access-denied errors.

## 1. IAM overview
AWS Identity and Access Management (IAM) controls who can authenticate and what authenticated principals can do. IAM authorization evaluates identity, requested action, resource, context and applicable policies. A valid login does not automatically grant permission to every resource.

### 1.1 IAM identities
- **User:** an IAM identity traditionally associated with a person or application; avoid long-lived user access keys for workloads.
- **Group:** a collection of IAM users to simplify permission assignment.
- **Role:** an identity with permissions that a trusted principal can assume, receiving temporary credentials.
- **Federated identity:** an external identity authenticated through a provider such as an enterprise identity provider or OIDC issuer.
- **Root user:** account-level identity with exceptional privileges; not a routine administrator identity.

Prefer workforce federation and IAM Identity Center for human access, and roles or supported workload identity mechanisms for applications.

## 2. IAM policies
A policy is a JSON document describing permissions. Identity-based policies attach to users, groups or roles. Resource-based policies attach to supported resources and specify which principals may access them. Other controls such as permissions boundaries, session policies and Organizations SCPs can further restrict effective permissions.

Example: a narrowly scoped policy allowing read access to one bucket's objects (illustrative bucket and resource names):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::example-assets/*"
  }]
}
```

Bucket listing is a separate action on the bucket ARN; object access and bucket-level permissions should not be conflated.

### 2.1 Policy evaluation
A useful mental model:
1. Establish the principal and request context.
2. Collect applicable identity, resource, session and organization controls.
3. Check explicit denies.
4. Determine whether an applicable allow exists.
5. Apply service-specific authorization and conditions.

An explicit deny overrides an allow. The complete evaluation model includes policy types and service-specific rules; consult the IAM documentation when debugging complex cross-account access.

### 2.2 Conditions
Conditions constrain access by attributes such as source IP, requested Region, principal tags, resource tags, MFA context or transport security. Conditions can improve security but may unintentionally block legitimate automation if assumptions are wrong.

## 3. Roles and temporary credentials
A role has permissions and a trust policy. The trust policy determines which principals may assume it; the permissions policy determines what the resulting role session can do.

AWS Security Token Service (STS) issues temporary credentials for operations such as AssumeRole and federation. Temporary credentials expire and reduce the exposure window compared with static keys.

For EC2, Lambda and other supported compute services, attach an execution role or instance profile as appropriate. The workload obtains credentials through the platform's credential provider rather than embedding access keys in source code.

## 4. Federation and human access
Federation allows users to authenticate through an external identity provider. Common patterns include:
- IAM Identity Center for workforce access to multiple accounts.
- SAML-based federation for enterprise identity.
- OIDC federation for supported external identities and CI/CD workflows.
- Cross-account role assumption for delegated administration.

Use separate roles for read-only, developer, operator and privileged administration tasks. Require MFA and approval or just-in-time elevation for sensitive access where appropriate.

## 5. Secrets and credential hygiene
Prefer role-based temporary credentials. When a secret is unavoidable, store and rotate it through an appropriate secret-management service. Never commit access keys to Git, container images, client-side bundles or logs.

Access keys should be rotated and removed when no longer needed. CloudTrail and credential reports can support monitoring and review, but detection does not replace prevention.

## 6. Troubleshooting access denied
Check:
- Which principal is making the request? Use `aws sts get-caller-identity`.
- Is the action correct and does the resource ARN match?
- Is there an explicit deny in an identity or resource policy?
- Do SCPs, permissions boundaries or session policies restrict access?
- Are condition keys, Region, tags, source network or MFA context satisfied?
- For encrypted resources, does the principal have required KMS permissions and does the key policy permit use?
- For cross-account access, do both the caller side and resource/trust side permit the operation?

## 7. Common mistakes
- Using access keys in application code instead of roles.
- Confusing a role trust policy with its permissions policy.
- Assuming an IAM allow overrides an explicit deny or SCP.
- Granting `Action: "*"` and `Resource: "*"` for convenience.
- Forgetting that S3 bucket and object ARNs are different.
- Treating authentication success as authorization success.
- Overlooking KMS key policies and cross-account trust.

## 8. Interview questions and answers

### Q1. What is the difference between authentication and authorization?
**Answer:** Authentication establishes the identity of a caller. Authorization decides whether that principal may perform a particular action on a resource under the request context.

### Q2. Compare IAM users and roles.
**Answer:** A user is a persistent IAM identity, while a role is assumed by a trusted principal and provides temporary session credentials. Roles are generally preferred for workloads and federated access.

### Q3. What is the difference between a role trust policy and a permissions policy?
**Answer:** The trust policy defines who may assume the role. The permissions policy defines what actions the assumed role session may perform.

### Q4. What does least privilege mean?
**Answer:** Grant only the actions, resources and conditions required for a task, and review access over time. Start narrow and expand based on observed, justified needs.

### Q5. What happens when an explicit deny and allow both apply?
**Answer:** The explicit deny takes precedence. An allow cannot override an applicable explicit deny.

### Q6. What is AWS STS?
**Answer:** AWS Security Token Service provides temporary security credentials for role assumption and supported federation flows. These credentials have an expiration and are used to make signed AWS API requests.

### Q7. Why are temporary credentials safer than long-lived access keys?
**Answer:** They expire automatically, can be scoped to a role session and reduce the period during which leaked credentials remain useful. They still require secure issuance and monitoring.

### Q8. What is a permissions boundary?
**Answer:** It sets the maximum permissions an IAM identity-based policy can grant to a user or role. It does not grant permissions by itself.

### Q9. How do cross-account roles work?
**Answer:** The target account defines a role trust policy allowing a principal from the source account to assume it. The role's permissions then govern actions in the target account, subject to all other applicable policies.

### Q10. How would you debug an S3 AccessDenied error?
**Answer:** Confirm the caller identity, action and bucket/object ARN. Inspect identity and bucket policies, explicit denies, SCPs, boundaries, conditions, object ownership and KMS key permissions if encryption is involved.

### Q11. How should CI/CD authenticate to AWS?
**Answer:** Prefer OIDC federation or another supported identity federation flow to obtain short-lived role credentials. Scope trust conditions to the expected repository, branch or workflow and grant only deployment permissions.

### Q12. Why should applications not use the root user?
**Answer:** Root has broad account-level authority and increases blast radius. Applications should use dedicated workload roles with narrow permissions and auditable identity.

## 9. Practical exercises
1. Write an IAM policy that grants read access to one S3 prefix and explain each ARN.
2. Draw a cross-account role-assumption flow showing trust policy, STS and role permissions.
3. Troubleshoot a hypothetical AccessDenied error by checking principal, action, resource, explicit denies, boundaries and KMS.
4. Review a broad policy and reduce its actions, resources and conditions.

## 10. Key takeaways
- IAM separates identities, trust and permissions.
- Roles and temporary credentials are preferred for workloads.
- Explicit deny overrides allow.
- Trust policies answer who can assume; permissions policies answer what they can do.
- Debug authorization by tracing the actual principal and every applicable policy layer.

## Further reading
- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
