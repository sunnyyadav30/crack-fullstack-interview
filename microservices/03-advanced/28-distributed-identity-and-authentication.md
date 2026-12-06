# 28. Distributed Identity and Authentication

## Learning objectives
- Distinguish authentication, authorization and identity propagation.
- Explain OAuth 2.0 and OpenID Connect roles and flows.
- Understand service credentials, token exchange and token validation.
- Apply least privilege and avoid confused-deputy behavior.
- Recognize token and credential lifecycle risks.

## 1. Identity in distributed systems

Authentication establishes who or what is calling. Authorization decides what that identity may do. A distributed request may carry an end-user identity, a workload identity or both.

Do not confuse:
- User authentication: proving a human identity.
- Workload authentication: proving a service/process identity.
- Authorization: evaluating permissions for an action/resource.
- Delegation: allowing a service to act on behalf of a user within constrained authority.

## 2. OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorization framework for delegated access. OpenID Connect (OIDC) adds an identity layer and ID tokens for authentication.

Typical roles:
- Resource owner: user.
- Client: application requesting access.
- Authorization server: issues tokens.
- Resource server: API validating access tokens.

Use Authorization Code with PKCE for public clients such as browser/mobile apps. Use Client Credentials for service-to-service access where no user is involved. Avoid obsolete implicit and resource-owner-password flows.

## 3. Access tokens and JWT

A JWT commonly contains claims such as issuer (iss), subject (sub), audience (aud), expiry (exp), issued-at (iat), scopes/roles and token ID (jti).

A resource server should validate:
- Signature using trusted keys and allowed algorithms.
- Issuer and audience.
- Expiration and not-before.
- Required scopes/claims.
- Token type and intended use.
- Key rotation and clock-skew policy.

A JWT is signed, not necessarily encrypted. Do not put secrets or unnecessary personal data in claims. Never accept an algorithm or key source chosen by an untrusted token header without strict policy.

## 4. Service-to-service identity

A service can authenticate using workload identity, mTLS certificates or OAuth client credentials. Prefer short-lived, rotated credentials and platform-managed identity over static secrets embedded in images or repositories.

For delegated user access, decide whether the downstream service receives a user token, an exchanged token with narrower audience/scope, or a service identity plus explicit actor context. Preserve who initiated the action and which workload performed it.

## 5. Token exchange and delegation

A gateway should not blindly forward an access token to every downstream service. Audience restriction limits where a token is accepted. Token exchange can issue a new token for a specific downstream audience with narrower scopes and delegated context.

Use the least authority necessary. A service should not gain broad privileges simply because an upstream service has them.

## 6. Identity propagation

Propagate trusted identity context through authenticated channels. Do not trust arbitrary headers such as X-User-Id from public clients. Strip or overwrite untrusted headers at the edge and cryptographically validate tokens at the resource boundary.

## 7. Common mistakes
- Treating an ID token as an API access token.
- Skipping audience validation.
- Accepting unsigned or weakly validated JWTs.
- Using long-lived shared client secrets.
- Forwarding broad user tokens to every service.
- Trusting user identity headers from the internet.
- Confusing authentication with authorization.
- Logging bearer tokens.

## 8. Interview questions and answers

**Q1. Authentication vs authorization?**  
Authentication establishes identity; authorization evaluates whether that identity can perform an action on a resource.

**Q2. OAuth 2.0 vs OIDC?**  
OAuth 2.0 is an authorization framework. OIDC adds an identity layer and ID token for authentication.

**Q3. Access token vs ID token?**  
An access token is presented to a resource server for API access. An ID token communicates authentication information to the client. They are not interchangeable.

**Q4. Why validate audience?**  
It ensures a token was intended for this resource server, reducing token substitution and confused-deputy risk.

**Q5. What is Client Credentials flow?**  
An OAuth grant for a confidential client/service obtaining a token for its own workload identity, not on behalf of a user.

**Q6. How do you propagate user identity securely?**  
Use validated tokens or constrained token exchange, preserve actor/delegation context and never trust arbitrary identity headers.

## 9. Practical exercises
1. Design authentication for browser-to-API and service-to-service calls.
2. List JWT validations required by an Order API.
3. Decide when to use client credentials versus delegated user identity.
4. Design token exchange for Order calling Payment.
5. Create a credential rotation and revocation plan.

**Validation:** Include issuer, audience, scopes, expiry, key rotation and least-privilege rules.

## Key takeaways
- Identity, authentication and authorization are distinct.
- OAuth 2.0 handles delegated authorization; OIDC adds authentication identity.
- Access tokens must be validated for signature, issuer, audience and lifetime.
- Workload identity and short-lived credentials are preferable to static secrets.
- Propagate only the minimum authority required downstream.

## Further reading
- [OAuth 2.0 Security Best Current Practice — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- [OpenID Connect](https://openid.net/developers/how-connect-works/)
- [OAuth 2.0 Token Exchange — RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)
