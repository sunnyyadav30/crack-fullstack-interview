# 25. Amazon Cognito and Application Identity

## Learning objectives
- Distinguish application-user identity from IAM identity and AWS workload permissions.
- Explain Cognito User Pools, Identity Pools, federation and JWTs.
- Design authentication and authorization flows for browser, mobile and backend applications.
- Apply secure token handling, OAuth 2.0/OIDC concepts and least-privilege access.
- Recognize Cognito scaling, security, integration and operational trade-offs.

## 1. Application identity versus AWS identity

Application identity answers: **Who is the end user, and what may this user do in the product?** IAM answers: **Which principal may call an AWS API against an AWS resource?** They are related but not interchangeable.

A customer signing into an e-commerce application is an application user. The backend normally uses its own IAM workload role to call DynamoDB, S3 or other AWS services. Do not give every customer an IAM user.

| Concern | Application identity | AWS resource identity |
|---|---|---|
| Principal | Customer, employee or application user | IAM user, role, federated principal |
| Main purpose | Sign-in and application authorization | AWS API authorization |
| Typical token | OIDC ID/access token | Temporary AWS credentials |
| Authorization | Application roles, scopes and resource ownership | IAM and resource policies |
| Example | User can view their own orders | ECS task can read one S3 prefix |

## 2. Amazon Cognito building blocks

### 2.1 User Pools

A Cognito User Pool is a user directory and identity provider for application sign-up, sign-in, account recovery, MFA and token issuance. It can authenticate users with native credentials and federated identity providers, subject to configuration and supported features.

A successful authentication flow can issue:
- **ID token:** identity claims about the authenticated user; intended for the client to understand who signed in.
- **Access token:** authorization-related claims and scopes for calling protected APIs.
- **Refresh token:** used to obtain new tokens without asking the user to sign in again, subject to expiry and revocation behavior.

Treat JWTs as signed claims, not encrypted secrets. A token's payload is generally readable by its holder. Do not put secrets or sensitive personal data in claims.

### 2.2 Identity Pools

An Identity Pool can exchange supported identity information for temporary AWS credentials. These credentials allow a client application to access specifically authorized AWS resources directly when that architecture is appropriate.

Identity Pools do not replace User Pools. A User Pool authenticates users and issues tokens; an Identity Pool can map authenticated or guest identities to IAM roles and temporary AWS credentials.

Direct client access to AWS resources increases the importance of role mapping, resource policies, short-lived credentials and data-level authorization. For many applications, a backend API is a safer place to enforce complex business rules.

### 2.3 Federation

Cognito can federate with social providers and enterprise identity providers using supported protocols such as OIDC and SAML. Federation lets an organization reuse an existing identity system rather than maintain separate passwords.

## 3. Authentication and token flow

```mermaid
sequenceDiagram
  autonumber
  participant U as Browser / mobile app
  participant C as Cognito User Pool
  participant API as Backend API
  participant IAM as Backend IAM role
  participant DB as Application database
  U->>C: Sign in / federate
  C-->>U: ID, access and refresh tokens
  U->>API: HTTPS request with access token
  API->>API: Validate signature, issuer, audience/client and expiry
  API->>API: Check scopes and application authorization
  API->>IAM: Use workload role for AWS API access
  IAM-->>API: Temporary AWS credentials
  API->>DB: Query authorized user data
  DB-->>API: Result
  API-->>U: Application response
```

The backend validates the token using trusted issuer metadata and signing keys. Validate the token type and intended audience/client according to the API's design. Do not accept an ID token as an API access token merely because it is a valid JWT.

## 4. OAuth 2.0 and OpenID Connect concepts

OAuth 2.0 is an authorization framework; OpenID Connect (OIDC) adds an authentication layer and standardized identity claims.

- **Authorization Code flow with PKCE:** recommended for public clients such as browser-based and native applications that cannot safely keep a client secret.
- **Client Credentials flow:** machine-to-machine authorization for confidential clients; it represents an application, not a human user.
- **Scopes:** delegated permissions requested by a client and represented in access-token claims according to provider configuration.
- **Issuer and audience:** identify the authority that issued a token and the intended recipient.
- **JWKS:** public signing keys used by a verifier to validate JWT signatures; cache keys carefully and support rotation.

Do not implement password handling or token validation from scratch when a maintained library and the provider's documented flow are available.

## 5. Application authorization

Authentication does not prove that a user may access every object. Enforce authorization on every server-side operation.

Example policy:
- User A may read order A.
- User A must not read order B by changing an identifier in the URL.
- A support role may access a limited set of customer records with audit logging.
- An administrator may perform privileged actions only through explicit, monitored controls.

An authorization check should combine the authenticated subject, requested action, target resource, tenant boundary and relevant business state. Avoid trusting role names or user IDs supplied by the browser.

## 6. Secure token and session handling

- Use Authorization Code with PKCE for public clients.
- Prefer secure, HttpOnly, SameSite cookies for browser session designs where appropriate; understand CSRF and XSS trade-offs.
- Avoid storing long-lived tokens in local storage when a safer architecture is available.
- Validate issuer, signature, expiration, token use/type, audience/client and scopes.
- Rotate and revoke sessions according to threat model and product requirements.
- Keep access tokens short-lived enough for the risk model; plan refresh-token rotation and revocation behavior.
- Do not log raw tokens, passwords, recovery codes or authorization headers.
- Apply MFA and adaptive risk controls where required.
- Protect redirect URIs and avoid open redirects.

## 7. Cognito integration patterns

### Backend-for-frontend pattern

```mermaid
flowchart LR
  B[Browser] --> BFF[Backend for frontend]
  BFF --> C[Cognito]
  BFF --> API[Private application APIs]
  API --> DB[(Database)]
  API --> AWS[IAM workload role]
  AWS --> S3[(S3 / AWS services)]
```

A BFF can keep access tokens server-side and issue an application session cookie. It adds backend infrastructure but can simplify browser token handling.

### Direct-to-S3 upload

A backend authenticates the user, authorizes the target object and issues a narrowly scoped presigned URL. The browser uploads directly to a private bucket. The presigned URL is a bearer capability: anyone holding it can use it until its constraints expire.

## 8. Common mistakes
- Confusing Cognito User Pools with IAM.
- Treating a valid JWT as proof of authorization to every object.
- Accepting an ID token where an API access token is required.
- Skipping issuer, audience, expiry or signature validation.
- Putting sensitive data in JWT claims.
- Trusting user IDs or roles sent in request bodies.
- Giving an Identity Pool broad access to an entire bucket.
- Storing tokens insecurely or logging them.
- Forgetting account recovery, MFA, user lifecycle and support workflows.

## 9. Interview questions and answers

### Q1. What is the difference between a User Pool and an Identity Pool?
**Answer:** A User Pool is an application user directory and OIDC identity provider. An Identity Pool can exchange supported identities for temporary AWS credentials mapped to IAM roles.

### Q2. What is the difference between an ID token and an access token?
**Answer:** An ID token communicates authentication claims to the client. An access token represents authorization to access a protected API or resource according to scopes and provider semantics.

### Q3. Why use Authorization Code with PKCE?
**Answer:** PKCE binds the authorization code exchange to a client-generated verifier, reducing code interception risk for public clients that cannot protect a client secret.

### Q4. Does Cognito replace IAM?
**Answer:** No. Cognito handles application identity and can federate identities. IAM controls access to AWS resources. A backend typically uses its own IAM role regardless of which customer signed in.

### Q5. Is a valid JWT enough to authorize access to an order?
**Answer:** No. The API must validate the token and then check whether that subject is allowed to access the specific order in the relevant tenant and business context.

### Q6. When would you use an Identity Pool?
**Answer:** When a client needs temporary AWS credentials to access selected AWS resources directly, with tightly scoped role mapping. If business authorization is complex, a backend API is often preferable.

### Q7. How do you validate a JWT?
**Answer:** Verify its signature using trusted issuer keys, validate issuer, audience/client, expiry and token use, then enforce scopes and application authorization.

### Q8. How should a browser application store tokens?
**Answer:** Choose a session architecture based on the threat model. A BFF with secure HttpOnly cookies can keep tokens out of browser JavaScript; cookie designs must also address CSRF. Avoid casually storing long-lived bearer tokens in local storage.

## 10. Practical exercises
1. Draw a sign-in flow for a React application and Node.js API using Cognito and Authorization Code with PKCE.
2. Implement server-side JWT verification using a maintained OIDC/JWT library and issuer JWKS.
3. Add an object-level authorization test proving one user cannot fetch another user's order.
4. Compare direct-to-S3 presigned uploads with backend-proxied uploads.
5. Design user lifecycle flows for sign-up, MFA, recovery, disablement and account deletion.

## Additional identity architecture diagrams

### User Pool and Identity Pool responsibilities

```mermaid
flowchart TB
  USER[Application user] --> AUTH[Cognito User Pool]
  AUTH --> TOK[OIDC ID and access tokens]
  TOK --> API[Backend API]
  TOK --> FED[Optional identity federation path]
  FED --> IDP[Cognito Identity Pool]
  IDP --> STS[AWS STS]
  STS --> CREDS[Temporary AWS credentials]
  CREDS --> RES[Scoped AWS resource access]
  API --> ROLE[Backend workload IAM role]
  ROLE --> DATA[(Application data and AWS services)]
```

The common backend pattern uses the backend's IAM role for AWS access. An Identity Pool is an optional design when the client itself needs temporary AWS credentials for specifically authorized resources.

### Authorization code with PKCE

```mermaid
sequenceDiagram
  participant APP as Public client
  participant AUTH as Cognito authorization endpoint
  participant TOKEN as Cognito token endpoint
  APP->>APP: Generate code verifier and challenge
  APP->>AUTH: Authorization request + challenge
  AUTH-->>APP: Redirect with authorization code
  APP->>TOKEN: Code + verifier
  TOKEN->>TOKEN: Verify PKCE challenge
  TOKEN-->>APP: Tokens
  APP->>APP: Validate token context before use
```

PKCE protects the authorization-code exchange; it does not replace token validation, redirect URI protection or application authorization.


## 11. Key takeaways
- Cognito User Pools authenticate application users; IAM authorizes AWS API actions.
- ID, access and refresh tokens have different purposes.
- JWT signature validation is only the start; application authorization remains mandatory.
- PKCE, secure session handling and least privilege reduce common identity risks.
- Identity Pools can provide temporary AWS credentials but require careful role mapping.

## Further reading
- [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html)
- [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)
- [Cognito Identity Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html)
- [OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
