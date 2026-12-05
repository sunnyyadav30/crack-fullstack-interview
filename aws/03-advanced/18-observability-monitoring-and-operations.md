# 18. AWS Observability, Monitoring and Operations

## Learning objectives
- Distinguish metrics, logs, traces and audit events.
- Understand CloudWatch, CloudTrail, Config and X-Ray.
- Design actionable alarms, dashboards and operational runbooks.
- Apply incident management and service-level objectives.

## 1. Observability foundations
Monitoring evaluates known conditions; observability helps infer internal system behavior from emitted telemetry. Core signals:
- **Metrics:** numerical time series for latency, errors, throughput and saturation.
- **Logs:** timestamped events with contextual fields.
- **Traces:** spans that connect operations across service boundaries.
- **Audit events:** records of administrative and API activity.

Correlate telemetry with request IDs, deployment versions and resource identifiers. Avoid secrets and high-cardinality personal data.

## 2. Amazon CloudWatch
CloudWatch collects metrics, logs and events for supported AWS services and applications. Teams create dashboards, alarms, log groups, metric filters and queries. Custom metrics and embedded metric formats can expose application-level signals.

Alarm on user-impacting symptoms and actionable conditions. Include runbook, owner, severity and escalation. Avoid alerting on every transient metric fluctuation.

## 3. AWS CloudTrail
CloudTrail records supported AWS API activity as events. It helps answer who performed an action, when and from where. Configure trails and event data stores appropriately, centralize logs and protect retention. CloudTrail is an audit source, not a complete application trace system.

## 4. AWS Config
AWS Config records supported resource configuration changes and can evaluate resources against rules or conformance packs. It helps identify configuration drift and compliance posture. Config findings need remediation ownership and exception handling.

## 5. AWS X-Ray and distributed tracing
X-Ray helps trace requests across supported services and instrumented applications. Trace context should propagate across service boundaries. Sampling balances diagnostic value and telemetry cost. OpenTelemetry-based instrumentation may be appropriate depending on platform and integration.

## 6. SRE and operational practices
Define SLIs and SLOs around user experience. Use error budgets to balance delivery and reliability. Maintain runbooks, incident roles, escalation paths, post-incident reviews and recovery exercises. Automate repetitive toil but preserve human approval for high-impact actions.

## 7. Common mistakes
- Alerting on resource utilization without user impact or action.
- Treating CloudTrail as application logs.
- Ignoring retention and access controls for logs.
- Creating high-cardinality metrics with user/request IDs.
- Instrumenting traces without propagation across services.
- Measuring uptime without defining user-visible success.

## 8. Interview questions and answers

### Q1. Compare monitoring and observability.
**Answer:** Monitoring checks known conditions using metrics and alerts. Observability is the ability to infer system behavior from telemetry and investigate questions not fully anticipated in advance.

### Q2. Compare metrics, logs and traces.
**Answer:** Metrics show numeric trends, logs capture individual events with context, and traces connect timed operations across a request path. Together they support diagnosis.

### Q3. What is CloudWatch?
**Answer:** CloudWatch provides monitoring and observability capabilities such as metrics, logs, dashboards, alarms and queries for AWS resources and applications.

### Q4. What is CloudTrail?
**Answer:** CloudTrail records supported AWS API activity and helps establish who performed an action, when and from which context. It supports audit and investigation.

### Q5. What is AWS Config?
**Answer:** Config records resource configuration history and evaluates supported resources against rules or conformance packs to help assess compliance and drift.

### Q6. What is distributed tracing?
**Answer:** It follows a request across service boundaries using trace and span context, helping identify latency, errors and dependency bottlenecks.

### Q7. What is an SLI and SLO?
**Answer:** An SLI is a measured indicator of service behavior; an SLO is a target for that indicator over a defined window. An SLA is a formal agreement that may include consequences.

### Q8. What is an error budget?
**Answer:** It is the tolerated unreliability implied by an SLO during a period. Teams use it to balance release velocity and reliability work.

### Q9. How should alerts be designed?
**Answer:** Alert on actionable, user-impacting symptoms, include owner and runbook, set severity and escalation, and avoid noisy alerts that do not require action.

### Q10. Why is metric cardinality important?
**Answer:** Each unique label combination can create a time series. Unbounded values such as user IDs can increase cost and query load; put high-cardinality identifiers in logs or traces instead.

### Q11. How do CloudTrail and application logs differ?
**Answer:** CloudTrail records AWS API activity for audit. Application logs describe business and runtime events. They answer different questions and should be correlated where useful.

### Q12. What should a post-incident review include?
**Answer:** User impact, timeline, contributing conditions, detection and response gaps, effective actions, and owned corrective work with due dates. Focus on system learning rather than blame.

## 9. Practical exercises
1. Define SLIs and SLOs for an API using availability and latency.
2. Design CloudWatch alarms for elevated 5xx rate and queue age.
3. Map CloudTrail, Config, CloudWatch and X-Ray to incident investigation questions.
4. Write a short runbook for a database connection saturation incident.

## 10. Key takeaways
- Metrics, logs, traces and audit events serve different purposes.
- CloudWatch monitors; CloudTrail audits API activity; Config tracks configuration; X-Ray traces requests.
- SLOs should represent user experience.
- Alerts need action, ownership and runbooks.
- Incident reviews should create measurable system improvements.

## Further reading
- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html)
- [AWS Well-Architected Operational Excellence](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html)
