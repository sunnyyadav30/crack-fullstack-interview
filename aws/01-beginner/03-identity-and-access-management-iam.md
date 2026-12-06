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

## Architecture diagrams: authorization, role assumption and federation

### IAM policy evaluation mental model

This diagram is a reasoning aid. AWS authorization includes policy types and service-specific rules; do not treat it as a complete implementation of every service's evaluation algorithm.

```mermaid
flowchart TD
  REQ[API request] --> ID[Identify principal and session]
  ID --> CTX[Build request context]
  CTX --> DENY{Applicable explicit deny?}
  DENY -->|Yes| REJECT[Reject request]
  DENY -->|No| ALLOW{Applicable allow?}
  ALLOW -->|No| REJECT
  ALLOW -->|Yes| LIMIT[Evaluate boundaries, SCPs, session and resource controls]
  LIMIT --> SERVICE[Service-specific authorization checks]
  SERVICE -->|Pass| PERMIT[Permit operation]
  SERVICE -->|Fail| REJECT
```

An explicit deny overrides an allow. A permissions boundary or SCP limits permissions but does not grant them. Some services also require resource policies or key policies.

### STS role assumption

```mermaid
sequenceDiagram
  autonumber
  participant W as Workload or user
  participant STS as AWS STS
  participant IAM as IAM authorization
  participant SVC as AWS service
  W->>STS: AssumeRole / federation request
  STS->>IAM: Validate trust policy and request context
  IAM-->>STS: Trust decision
  STS-->>W: Temporary access key, secret and session token
  W->>SVC: Signed API request
  SVC->>IAM: Authorize role session
  IAM-->>SVC: Allow or deny
  SVC-->>W: API result
```

Temporary credentials reduce reliance on long-lived keys. The role's trust policy controls who may assume it; the role's permissions and other applicable controls determine what the resulting session can do.

### Cross-account access

```mermaid
flowchart LR
  subgraph A[Account A: caller]
    USER[User or workload role]
    PERM[Identity policy allows sts:AssumeRole]
    USER --> PERM
  end
  subgraph B[Account B: target]
    TRUST[Target role trust policy trusts Account A principal]
    ROLE[Target IAM role permissions]
    DATA[(S3 bucket or service resource)]
    TRUST --> ROLE --> DATA
  end
  PERM -->|AssumeRole| TRUST
  USER -. receives temporary role session .-> ROLE
```

Cross-account access generally requires the caller to be allowed to call STS and the target role to trust that caller. The target role session must then have permission to access the resource, and resource-side policies or KMS key policies may add requirements.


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


## Deep dive: How IAM authorization is evaluated

IAM is an authorization system, not simply a user-and-password directory. An AWS request is made by a principal, such as an IAM role session, federated user or AWS service. AWS evaluates applicable policies and request context to decide whether the requested action on the requested resource is allowed.

A useful mental model is: **explicit deny wins; otherwise an applicable allow is required; absence of an allow means implicit deny**. Real evaluations can involve identity-based policies, resource-based policies, permissions boundaries, session policies, SCPs and service-specific rules. The exact combination depends on the principal and resource type.

~~~mermaid
flowchart TD
  Req[Principal requests an action] --> Auth[Authenticate principal]
  Auth --> Context[Build context: action, resource, conditions]
  Context --> Explicit{Applicable explicit Deny?}
  Explicit -->|Yes| Deny[Reject request]
  Explicit -->|No| Allow{Applicable authorization allows it?}
  Allow -->|No| Deny
  Allow -->|Yes| Other[Evaluate boundaries and service checks]
  Other --> Result[Allow only if all applicable controls permit]
~~~

### Identity-based and resource-based policies

An identity-based policy is attached to a user, group or role and describes what that identity may do. A resource-based policy is attached to a resource such as an S3 bucket or KMS key and describes who may access it. Cross-account access commonly requires a trust relationship on the target role and permission for the caller to assume it; the assumed role then needs permissions for the target operation.

A role has two distinct policy concerns:

- **Trust policy:** who or what may assume the role.
- **Permissions policy:** what the resulting role session may do.

A principal may be allowed to call AssumeRole but not trusted by the target role. Alternatively, it may successfully assume the role but lack permission to access the resource.

### Temporary credentials and role sessions

When a workload assumes a role, AWS STS issues temporary credentials: access key ID, secret access key and session token. SDK credential providers refresh credentials as appropriate. This is safer than embedding long-lived IAM user keys in source code, container images or CI variables.

For EC2, attach an instance profile role. For Lambda, configure an execution role. For ECS tasks, use a task role for application API calls and an execution role for agent operations such as pulling images or writing logs. Keep these permissions separate.

### Least privilege as an engineering workflow

1. Start with the smallest set of actions and resources required.
2. Prefer resource-level ARNs and conditions when supported.
3. Use separate roles for separate trust boundaries and responsibilities.
4. Observe denied requests and refine policies deliberately.
5. Review unused permissions and remove stale access.
6. Test intended success and unintended denial cases.

Do not blindly copy broad managed policies into production. Wildcard actions and resources may be suitable for narrowly controlled bootstrap or break-glass contexts, but are usually too broad for application roles.

### Example: read one S3 prefix

~~~json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyImagesPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::company-app-assets",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["images/*"]
        }
      }
    },
    {
      "Sid": "ReadImages",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-app-assets/images/*"
    }
  ]
}
~~~

The bucket-level list action and object-level read action use different resource ARNs. Adapt policies to actual API calls, encryption configuration and access path.

### Debugging AccessDenied

Check the exact principal first with the STS caller-identity command. Then record the denied action and resource, inspect identity and resource policies, verify role trust and session context, check permissions boundaries and SCPs, and review service-specific conditions such as KMS key policies or VPC endpoint policies. IAM Policy Simulator and CloudTrail help, but neither replaces testing the real request path.

## Additional practical exercise

Create three roles: read-only support, deployment and application runtime. For each, define its trusted principal, allowed actions, resource scope, session duration and audit requirements. Include one explicit deny or boundary and explain what it protects against.
