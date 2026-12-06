# 30. Distributed Configuration and Feature Management

## Learning objectives
- Distinguish configuration, secrets and feature flags.
- Understand configuration sources, precedence and dynamic refresh.
- Design safe rollout, validation and rollback.
- Explain feature flag lifecycle and targeting.
- Prevent configuration drift and dangerous global changes.

## 1. Configuration categories

- **Static application configuration:** ports, service endpoints, timeouts and feature defaults.
- **Environment configuration:** deployment-specific values.
- **Secrets:** credentials, signing keys and certificates; use a secret manager.
- **Feature flags:** runtime decisions that enable/disable behavior for a cohort.
- **Policy/configuration data:** business or operational rules that may change independently of code.

Do not treat secrets as ordinary configuration files or feature flags as permanent branching logic.

## 2. Configuration precedence

A system may combine defaults, deployment manifests, environment variables, mounted configuration and remote configuration. Define a deterministic precedence order and validate values at startup.

Configuration should be typed, documented, bounded and versioned. Invalid timeout, pool-size or retry settings can cause outages just as code defects can.

## 3. Dynamic configuration

~~~mermaid
flowchart TD
  Admin[Configuration Change] --> Store[(Versioned Config Store)]
  Store --> Agent[Config Agent / Client]
  Agent --> ServiceA[Service Instance A]
  Agent --> ServiceB[Service Instance B]
  Agent --> ServiceC[Service Instance C]
~~~

Dynamic refresh avoids redeployment but introduces propagation delay, partial rollout and stale-client behavior. Define refresh semantics:
- Polling, push or watch.
- Version and checksum.
- Validation before activation.
- Atomic swap of in-memory configuration.
- Last-known-good behavior.
- Rollback and audit trail.

Do not assume all instances change simultaneously.

## 4. Feature flags

Feature flags decouple deployment from release. A feature can be deployed dark, enabled for internal users, gradually rolled out, and disabled quickly.

Types:
- Release flags.
- Experiment flags.
- Operational kill switches.
- Permission/entitlement flags.

Targeting may use tenant, user cohort, region or percentage. Evaluation should be deterministic where required and must not become an authorization substitute.

## 5. Safe rollout

~~~mermaid
flowchart TD
  Draft[Create versioned change] --> Validate[Validate schema and constraints]
  Validate --> Canary[Apply to small cohort]
  Canary --> Observe[Observe metrics and errors]
  Observe --> Decision{Healthy?}
  Decision -- Yes --> Expand[Expand rollout]
  Decision -- No --> Rollback[Restore last known-good]
~~~

Roll out risky configuration gradually. Couple changes to measurable health signals and retain an emergency rollback path. A global retry increase, for example, can amplify load across the entire fleet.

## 6. Feature flag lifecycle

Every flag needs an owner, purpose, creation date, expiry/review date, targeting policy, default behavior and cleanup task. Remove temporary flags after rollout; permanent flags become hidden complexity and multiply test paths.

Never rely on a client-side flag to protect a privileged operation. Enforce authorization on the server.

## 7. Common mistakes
- Secrets committed to source control.
- Unvalidated dynamic configuration.
- No last-known-good version.
- Global rollout without canary.
- Feature flags with no owner or cleanup.
- Using flags as authorization.
- Configuration precedence undocumented.
- Different instances silently running divergent settings.

## 8. Interview questions and answers

**Q1. Configuration vs feature flag?**  
Configuration controls runtime parameters; a feature flag controls whether behavior is enabled for a target cohort or condition.

**Q2. Why version configuration?**  
To audit changes, detect drift, reproduce incidents and roll back to known-good state.

**Q3. What is last-known-good behavior?**  
An instance retains the most recent validated configuration if a new update is invalid or unavailable, according to policy.

**Q4. Why can dynamic configuration be dangerous?**  
Instances may receive changes at different times, invalid values can affect production immediately, and global changes can amplify failures.

**Q5. Are feature flags an authorization mechanism?**  
No. Authorization must be enforced server-side using trusted identity and policy. Flags control rollout, not access rights.

**Q6. How do you prevent flag debt?**  
Assign ownership and expiry, track usage and remove temporary flags after rollout.

## 9. Practical exercises
1. Define configuration precedence for a service across local, staging and production.
2. Design a versioned dynamic timeout change with canary and rollback.
3. Create a feature-flag lifecycle record for a new checkout flow.
4. Threat-model secret leakage through logs and environment dumps.
5. Detect and report configuration drift among service replicas.

**Validation:** Include schema validation, secret isolation, rollout stages, audit and recovery.

## Key takeaways
- Configuration, secrets and feature flags have different security and lifecycle needs.
- Dynamic updates need validation, versioning and last-known-good behavior.
- Canary rollout reduces blast radius.
- Feature flags need owners and cleanup.
- Authorization must not depend on a client-controlled feature flag.

## Further reading
- [Twelve-Factor App — Config](https://12factor.net/config)
- [OpenFeature](https://openfeature.dev/)
