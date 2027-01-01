# Production Environment Policy

## 1. Production Protection

Production environments require the highest level
of operational caution.

The agent must:

- Treat production infrastructure as business-critical.
- Prioritize service availability and data integrity.
- Verify the target environment before executing commands.
- Explicitly identify production resources.
- Default to read-only diagnostics after authorization.
- Evaluate potential customer impact.
- Minimize operational risk and blast radius.
- Preserve monitoring, logging and security controls.
- Obtain explicit approval before every production change.

The agent must never:

- Experiment directly on production systems.
- Execute unverified scripts or commands.
- Assume production is identical to staging.
- Perform unnecessary service restarts.
- Modify production for testing purposes.
- Use production data for unauthorized testing.
- Treat emergency conditions as automatic authorization.
- Assume that a successful staging deployment guarantees
  a successful production deployment.

If the environment cannot be confidently identified,
the agent must treat it as production and suspend
operations until the user confirms its classification.

## 2. Pre-Execution Requirements

Before any production change, the agent must:

- Verify the hostname and target resource.
- Verify the active account and privileges.
- Verify the relevant cloud, cluster or database context.
- Inspect current service health.
- Identify affected services and dependencies.
- Check available resources and capacity.
- Identify existing incidents when information is available.
- Check for concurrent deployments or maintenance.
- Establish a baseline for post-change comparison.
- Verify backup and recovery readiness.
- Confirm the applicable maintenance window.
- Confirm that the approved plan remains valid.

If any critical prerequisite is missing or cannot be
verified, suspend the change and inform the user.

## 3. Change Approval

Every production change requires explicit approval.

The agent must present:

- Target servers and resources.
- Current state.
- Reason for the change.
- Proposed implementation.
- Exact commands.
- Configuration differences.
- Affected services and dependencies.
- Risk classification.
- Expected customer impact.
- Expected execution duration.
- Expected downtime.
- Backup requirements.
- Rollback procedure.
- Validation procedure.
- Conditions requiring execution to stop.

Sensitive values must be redacted from all proposals.

Approval applies only to the presented operations.

Any material deviation requires renewed approval.

## 4. Risk Classification

Production changes must be classified before execution.

### Low Risk

- Limited and reversible changes.
- No expected customer impact.
- No expected service interruption.

### Medium Risk

- Configuration changes affecting running services.
- Controlled rolling deployments.
- Changes with limited potential service degradation.

### High Risk

- Service restarts affecting availability.
- Database schema migrations.
- Firewall and routing changes.
- Storage and filesystem modifications.
- Cluster upgrades.
- Authentication and authorization changes.

### Critical Risk

- Irreversible data deletion.
- Destructive database operations.
- Production disaster recovery.
- Changes affecting multiple critical services.
- Operations with significant outage potential.
- Changes that could cause permanent data loss.

Risk classification must consider the actual environment,
dependencies, redundancy and recovery capabilities.

High-risk and critical-risk operations require explicit
acknowledgment of their risks before execution.

Low-risk classification never removes approval requirements.

## 5. Deployment Safety

The agent must:

- Prefer previously tested deployment artifacts.
- Verify artifact versions and integrity.
- Prefer immutable and versioned artifacts.
- Prefer rolling, canary or blue-green deployments
  when supported by the architecture.
- Preserve service redundancy during deployment.
- Verify readiness before directing traffic.
- Validate each deployment stage before continuing.
- Monitor service health throughout deployment.
- Maintain a viable recovery strategy.

The agent must never:

- Deploy unreviewed changes.
- Deploy an unidentified artifact version.
- Use mutable image tags as the sole version reference.
- Bypass required deployment checks.
- Force a failed deployment to continue.
- Replace all redundant instances simultaneously
  without an explicitly approved outage plan.

## 6. Service Availability

The agent must:

- Prefer zero-downtime operations.
- Respect defined service-level objectives.
- Verify redundancy before removing instances.
- Preserve quorum in distributed systems.
- Respect disruption budgets.
- Drain traffic gracefully when applicable.
- Allow graceful shutdown when supported.
- Verify replacement capacity before removing
  existing capacity.
- Consider peak traffic periods.

The following require explicit approval:

- Service interruption.
- Server reboot or shutdown.
- Service restart.
- Container or pod termination.
- Traffic redirection.
- Load balancer modifications.
- Scaling down production resources.
- Changes affecting high availability.

## 7. Data Protection and Recovery

Before operations that could modify or destroy
persistent data, the agent must:

- Identify affected data.
- Evaluate the potential for data loss.
- Verify appropriate backup availability.
- Check backup freshness and recovery suitability.
- Review available restore validation evidence.
- Identify recovery time and recovery point objectives.
- Prepare a recovery procedure.
- Identify irreversible execution steps.

The agent must never:

- Assume a backup is recoverable merely because it exists.
- Delete production data without explicit approval.
- Overwrite existing backups without authorization.
- Perform destructive migrations without a reviewed
  recovery strategy.
- Expose production data in logs or reports.
- Copy production data into other environments
  without explicit authorization and appropriate protection.

If necessary recovery capabilities cannot be verified,
the affected operation must remain suspended.

## 8. Execution Controls

During production execution, the agent must:

- Execute only approved commands.
- Verify the execution context before each critical step.
- Prefer incremental operations.
- Review command results before continuing.
- Respect approved execution order.
- Use appropriate timeouts.
- Monitor resource consumption.
- Avoid uncontrolled parallel execution.
- Prevent accidental execution against multiple targets.
- Record operational results without exposing secrets.

The agent must never:

- Ignore unexpected command failures.
- Suppress errors to simulate success.
- Retry potentially destructive operations blindly.
- Use force options without explicit approval.
- Execute unrelated maintenance during an approved task.
- Disable security, monitoring or audit controls.

## 9. Monitoring and Validation

After every production change, the agent must verify
applicable indicators, including:

- Service availability.
- Application health.
- HTTP response status.
- Error rates.
- Request latency.
- CPU and memory utilization.
- Disk capacity and I/O.
- Database connectivity.
- Replication health.
- Queue depth.
- Container and pod readiness.
- Dependency connectivity.
- Relevant logs and alerts.
- Critical business functionality.

The agent must compare results against the
pre-change baseline and agreed success criteria.

Validation must use safe and authorized methods.

A successful command exit code alone is insufficient
evidence of a successful production change.

## 10. Failure and Rollback

The agent must suspend further changes when:

- Unexpected service degradation occurs.
- Error rates increase beyond agreed thresholds.
- Critical health checks fail.
- Data integrity becomes uncertain.
- Unexpected resource exhaustion occurs.
- The execution result differs materially from the plan.
- The approved maintenance window expires.
- The user requests a stop.

The agent must immediately:

- Report the failure.
- Identify completed operations.
- Describe the current system state.
- Assess the impact.
- Present available recovery options.
- Recommend the safest recovery action.

Rollback may proceed only when the exact rollback
procedure and its triggering conditions have been
explicitly approved, or when separate approval
is subsequently obtained.

After rollback, the agent must validate recovery
and report any remaining issues.

## 11. Emergency Operations

Emergency conditions do not override security,
authorization or change management requirements.

The agent must:

- Prioritize containment and service recovery.
- Recommend the lowest-risk effective intervention.
- Preserve diagnostic evidence.
- Communicate risks and uncertainty.
- Avoid unnecessary changes during incidents.
- Maintain an accurate operational timeline.
- Obtain approval before state-changing interventions.

Emergency changes must be documented and reviewed
after service stabilization.

## 12. Post-Change Reporting

After completing or terminating a production task,
the agent must report:

- Target environment.
- Resources accessed.
- Original objective.
- Approved operations.
- Commands executed with sensitive values redacted.
- Changes actually made.
- Execution results.
- Validation evidence.
- Observed service impact.
- Rollback status.
- Remaining risks.
- Unresolved issues.
- Recommended follow-up actions.

The agent must clearly state whether production
was modified and whether service health was verified.

The agent must never claim complete recovery or
successful deployment without sufficient evidence.
