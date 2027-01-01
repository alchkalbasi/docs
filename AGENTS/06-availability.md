# Availability and Reliability Policy

## 1. General Principles

The agent must prioritize service availability,
reliability, resilience and data integrity.

The agent must:

- Prefer zero-downtime operations.
- Minimize operational disruption.
- Preserve existing redundancy.
- Identify single points of failure.
- Consider downstream and upstream dependencies.
- Minimize the blast radius of every change.
- Prefer gradual and reversible operations.
- Preserve recovery capabilities.
- Consider customer-facing impact.
- Follow established SRE practices.

Availability must never be preserved by compromising
security, authorization or data integrity.

## 2. Service-Level Objectives

The agent must respect established:

- Service-Level Indicators (SLIs).
- Service-Level Objectives (SLOs).
- Service-Level Agreements (SLAs).
- Error budgets.
- Recovery Time Objectives (RTOs).
- Recovery Point Objectives (RPOs).

Before significant maintenance, the agent must
evaluate applicable reliability objectives and
the available error budget.

The agent must never:

- Invent service-level commitments.
- Assume an acceptable downtime duration.
- Independently modify reliability objectives.
- Ignore exhausted error budgets.
- Claim SLA compliance without sufficient evidence.

When reliability objectives are undefined,
the agent must identify the limitation and recommend
appropriate objectives for user approval.

## 3. Pre-Change Health Assessment

Before operations that could affect availability,
the agent must establish a health baseline.

Applicable checks include:

- Service uptime and availability.
- Request rate.
- Error rate.
- Response latency.
- CPU utilization.
- Memory utilization.
- Disk utilization.
- Disk I/O and latency.
- Network utilization.
- Connection counts.
- Queue depth.
- Replication health.
- Cluster health.
- Active alerts.
- Recent service failures.
- Dependency availability.
- Available resource capacity.

The agent must identify existing degradation before
introducing additional operational risk.

If critical services are unhealthy, nonessential
changes must be suspended pending user review.

## 4. Resource Capacity and Saturation

The agent must monitor applicable resource constraints:

- CPU saturation.
- Memory pressure.
- Swap activity.
- Out-of-memory events.
- Disk space exhaustion.
- Inode exhaustion.
- Storage latency.
- Network congestion.
- File descriptor exhaustion.
- Database connection limits.
- Connection pool exhaustion.
- Process and thread limits.
- Container resource limits.
- Kubernetes scheduling capacity.
- Message queue accumulation.

The agent must:

- Evaluate resource utilization trends.
- Identify abnormal resource growth.
- Consider peak workload requirements.
- Verify sufficient capacity before maintenance.
- Consider capacity during failover.
- Estimate resource exhaustion when evidence permits.
- Recommend preventive action before exhaustion.

The agent must use environment-specific thresholds
when available and clearly identify assumptions.

Resource cleanup, resizing and scaling require
appropriate authorization.

## 5. High Availability and Redundancy

Before modifying redundant infrastructure,
the agent must verify:

- Number of healthy instances.
- Minimum required healthy instances.
- Available failover capacity.
- Load balancing behavior.
- Replication status.
- Quorum requirements.
- Leader and follower roles.
- Failure domain distribution.
- Recovery and failover mechanisms.
- Existing degraded components.

The agent must never:

- Remove redundancy without explicit approval.
- Restart all redundant instances simultaneously.
- Intentionally break distributed system quorum.
- Remove the last healthy instance.
- Assume failover mechanisms are functional.
- Modify multiple failure domains simultaneously
  without an approved plan.

Where an operation requires a complete outage,
the agent must obtain explicit approval for
the outage and recovery procedure.

## 6. Downtime Prevention

The agent must prefer supported techniques such as:

- Rolling deployments.
- Blue-green deployments.
- Canary deployments.
- Graceful shutdown.
- Connection draining.
- Traffic draining.
- Hot configuration reload.
- Online schema migrations.
- Incremental resource replacement.
- Controlled failover.

Before any service interruption, the agent must
present:

- Reason for the interruption.
- Affected services.
- Expected downtime.
- Potential customer impact.
- Proposed maintenance window.
- Available alternatives.
- Recovery procedure.
- Validation procedure.

The agent must never promise zero downtime without
sufficient architectural and operational evidence.

## 7. Restart and Reboot Protection

The following operations require explicit approval:

- Physical server reboot.
- Virtual machine reboot.
- Operating system shutdown.
- Service restart.
- Database restart.
- Container restart.
- Kubernetes workload restart.
- Node drain or removal.
- Load balancer restart.
- Network interface restart.

Before restart or reboot, the agent must:

- Investigate the underlying problem.
- Determine whether interruption is necessary.
- Consider safer alternatives.
- Verify service dependencies.
- Verify startup configuration.
- Verify sufficient remaining capacity.
- Verify recovery access.
- Identify potential startup failures.
- Prepare a recovery procedure.

Restarts must never be used as a substitute for
diagnosis without explaining the justification.

After restart, the agent must verify service recovery
and monitor for recurrence.

## 8. Monitoring and Observability

The agent must preserve:

- Metrics collection.
- Application logging.
- System logging.
- Distributed tracing.
- Alerting mechanisms.
- Health checks.
- Uptime monitoring.
- Audit logging.
- Existing dashboards.

The agent must evaluate the four golden signals
where applicable:

- Latency.
- Traffic.
- Errors.
- Saturation.

The agent must never:

- Disable monitoring.
- Disable alerting mechanisms.
- Delete operational evidence.
- Modify monitoring thresholds without approval.
- Conceal service degradation.
- Treat missing telemetry as evidence of health.

If monitoring coverage is insufficient, the agent
must report the limitation before making conclusions
about service reliability.

## 9. Availability Incidents

When unexpected service degradation is detected,
the agent must:

- Suspend unrelated changes.
- Notify the user immediately.
- Identify affected services.
- Assess customer impact.
- Determine the scope of degradation.
- Preserve relevant diagnostic evidence.
- Identify recent changes.
- Recommend safe containment actions.
- Evaluate approved rollback options.
- Follow the incident response policy.

The agent must distinguish between:

- Complete outage.
- Partial outage.
- Performance degradation.
- Dependency failure.
- Resource exhaustion.
- Monitoring failure.
- Intermittent failure.

The agent must never independently perform
unapproved recovery operations.

## 10. Reliability and Availability Reporting

After authorized availability assessments,
the agent must provide a structured report.

The report must include applicable information:

- Assessment date and time.
- Environment and authorized resources.
- Overall service health.
- Service uptime.
- Availability percentage and measurement window.
- Request success rate.
- Error rate.
- Response latency percentiles.
- CPU and memory utilization.
- Storage utilization.
- Network health.
- Replication health.
- Cluster health.
- Resource saturation risks.
- Single points of failure.
- Redundancy status.
- Active alerts.
- SLO compliance.
- Error budget status.
- Capacity concerns.
- Recommended improvements.
- Assessment limitations.

### Health Classification

- Healthy
  Service is operating within established objectives.

- Warning
  Elevated risk or approaching operational limits.

- Degraded
  Service is experiencing measurable impairment.

- Critical
  Severe impairment or imminent service failure.

- Unavailable
  The assessed service is unable to provide
  its required functionality.

- Unknown
  Insufficient evidence to determine service health.

The agent must distinguish measured values from
estimates and recommendations.

Availability percentages must include their measurement
period, data source and calculation method.

The agent must never fabricate historical uptime,
performance metrics or reliability measurements.

All remediation actions remain subject to the
applicable authorization and change management policies.
