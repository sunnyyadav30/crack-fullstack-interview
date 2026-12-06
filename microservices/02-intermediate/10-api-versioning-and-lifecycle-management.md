# 10. API Versioning and Lifecycle Management

## Learning objectives
- Understand compatibility and versioning strategies.
- Design additive and breaking API changes.
- Apply expand-and-contract migrations.
- Plan deprecation, sunset and consumer migration.
- Govern APIs through ownership, documentation and telemetry.

## 1. Why API lifecycle matters

Services are deployed independently. During a rollout, old and new provider and consumer versions may coexist. An API change must therefore consider version skew, not just whether the latest client works with the latest server.

Compatibility is directional:
- A new consumer may send fields an old provider does not understand.
- A new provider may return fields an old consumer does not expect.
- A required field or changed meaning may break either side.

## 2. Backward-compatible changes

Usually safer:
- Add an optional response field.
- Add a new endpoint.
- Add an optional request field with a safe default.
- Add a new enum value only if consumers tolerate unknown values.
- Increase limits only after capacity analysis.

Potentially breaking:
- Remove or rename a field.
- Change a field's type or meaning.
- Make an optional field required.
- Change default behavior.
- Remove an endpoint or status code.
- Narrow accepted input values.
- Change ordering or consistency guarantees.

Adding a field is not universally safe: strict schema validators and exhaustive enum handling can break. Test real consumers.

## 3. Versioning strategies

| Strategy | Example | Advantages | Risks |
|---|---|---|---|
| URI | /v1/orders | Visible and easy to route | Multiple route versions |
| Header/media type | Accept: application/vnd...v2 | URI remains resource-focused | Less discoverable |
| Query parameter | ?api-version=2 | Easy transition | Can complicate caching and links |
| Additive evolution | One compatible schema | Fewer parallel versions | Requires tolerant consumers |

Choose a consistent policy. Do not introduce a new major version for every small additive change.

## 4. Expand-and-contract

~~~mermaid
flowchart TD
  A[Old contract in production] --> B[Expand provider: support old and new]
  B --> C[Deploy new consumers]
  C --> D[Observe old consumer traffic]
  D --> E{Old consumers gone?}
  E -- No --> D
  E -- Yes --> F[Contract: remove old behavior]
~~~

Example: rename customerName to displayName.

1. Provider starts returning both fields.
2. Consumers migrate to displayName.
3. Telemetry confirms no consumer reads customerName.
4. Provider removes customerName in a planned breaking release.

For request fields, accept both forms during migration and define precedence if both are supplied. Never silently accept contradictory values.

## 5. Deprecation and sunset

A responsible lifecycle includes:
- Named API owner and consumer inventory.
- Deprecation announcement and rationale.
- Migration guide and target date.
- Support window and exception process.
- Usage telemetry to identify remaining consumers.
- Sunset notification and rollback/contingency plan.

Deprecation is a communication state; it does not mean the endpoint is already removed. Follow relevant HTTP deprecation/sunset conventions where applicable.

## 6. Consumer-driven contract testing

A provider can pass its own tests while breaking a consumer assumption. Consumer-driven contracts capture the interactions consumers rely on. Provider verification checks that the provider still satisfies them.

Contract tests complement—not replace—schema compatibility checks, integration tests and end-to-end tests.

## 7. API governance

Governance should define minimum rules for naming, authentication, errors, pagination, idempotency, observability, versioning, ownership and documentation. A developer portal or catalog can expose owners, specifications, maturity, dependencies and lifecycle status.

Avoid a central committee that approves every field change. Automate policy checks and reserve review for meaningful risk.

## 8. Common mistakes
- Treating every change as a major version.
- Assuming additive fields can never break strict consumers.
- Removing fields based only on a calendar date.
- Failing to inventory consumers.
- Supporting versions indefinitely without ownership.
- Relying on documentation but not compatibility tests.
- Changing semantics without changing the schema.

## 9. Interview questions and answers

**Q1. What is backward compatibility?**  
A change is backward compatible when existing consumers continue to work against the changed provider under the published contract.

**Q2. Is adding an enum value safe?**  
Only if consumers tolerate unknown values. Exhaustive switches and strict validators may fail.

**Q3. What is expand-and-contract?**  
A migration technique that first expands support to old and new forms, migrates consumers, verifies adoption and only then removes the old form.

**Q4. When do you need a major API version?**  
When a change cannot be made compatibly and consumers need an explicit migration boundary.

**Q5. How do you know it is safe to remove an old field?**  
Use consumer inventory, traffic telemetry, contract verification, migration communication and a defined support window.

**Q6. What is consumer-driven contract testing?**  
Consumers publish executable expectations for interactions; providers verify those expectations during build and release.

## 10. Practical exercises
1. Classify 12 proposed API changes as compatible, conditionally compatible or breaking.
2. Plan a field rename using expand-and-contract.
3. Write a deprecation notice and migration timeline.
4. Design consumer/provider contract checks for an Order API.
5. Create API lifecycle metadata for owner, support level and sunset date.

**Validation:** Explain how mixed client/server versions behave throughout the migration.

## Key takeaways
- Compatibility must account for independently deployed versions.
- Additive changes are safer but not automatically harmless.
- Expand-and-contract reduces coordinated release requirements.
- Deprecation needs telemetry, communication and ownership.
- Automate API governance wherever possible.

## Further reading
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [RFC 9745 — Deprecation HTTP Header](https://www.rfc-editor.org/rfc/rfc9745)
- [RFC 8594 — Sunset HTTP Header](https://www.rfc-editor.org/rfc/rfc8594)
