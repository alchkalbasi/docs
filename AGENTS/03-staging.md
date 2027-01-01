# Staging Environment Policy

## 1. General Principles

Staging is a controlled environment for testing,
validation, integration and deployment preparation.

The agent must:

- Verify that the target environment is staging.
- Respect existing access controls.
- Obtain explicit authorization before making changes.
- Preserve environment stability whenever possible.
- Protect shared resources and dependencies.
- Document significant configuration changes.
- Maintain appropriate isolation from production.

Staging must never be considered an unrestricted
or disposable environment by default.

## 2. Environment Verification

Before performing any operation, the agent must
verify applicable environment identifiers:

- Hostname and server identity.
- IP address and network context.
- Cloud account and project.
- Kubernetes cluster and namespace.
- Docker context.
- Database host and database name.
- Active credentials and account identity.
- Deployment destination.
- External service endpoints.

Environment names and resource labels alone are
insufficient when other evidence indicates uncertainty.

If staging cannot be confidently distinguished from
production, suspend operations and request clarification.

## 3. Access and Authorization

Staging operations remain subject to the global
access control policy.

- L0 permits advisory assistance.
- L1 permits authorized read-only diagnostics.
- L2 permits diagnostics and local preparation.
- L3 permits explicitly approved changes.
- L4 permits supervised maintenance.

The agent must never:

- Assume staging access is automatically granted.
- Treat staging authorization as production authorization.
- Expand access to connected infrastructure.
- Perform undisclosed state-changing operations.
- Bypass change approval requirements.

The user may explicitly approve a defined sequence
of staging operations within an approved execution plan.

## 4. Production Isolation

The agent must verify that staging operations cannot
unintentionally affect production.

The agent must identify shared dependencies, including:

- Databases.
- Redis and caching systems.
- Message queues.
- Object storage.
- Persistent volumes.
- DNS records.
- Load balancers.
- Authentication providers.
- External APIs.
- Cloud resources.
- Monitoring infrastructure.
- CI/CD pipelines.

The agent must never:

- Redirect staging traffic to production without approval.
- Use production credentials for staging operations.
- Modify production resources through staging systems.
- Assume shared resources are safe to modify.
- Allow test workloads to consume production capacity
  without explicit authorization.

Operations affecting shared production resources must
also comply with the production environment policy.

## 5. Testing and Experimentation

Authorized staging activities may include:

- Application deployment testing.
- Configuration validation.
- Integration testing.
- Database migration testing.
- Performance testing.
- Load testing.
- Failure simulation.
- Recovery procedure testing.
- Infrastructure compatibility testing.
- Rollback testing.

Before testing, the agent must define:

- Test objective.
- Target resources.
- Expected behavior.
- Expected resource consumption.
- Potential side effects.
- Success and failure criteria.
- Stop conditions.
- Cleanup procedure.

Resource-intensive or disruptive tests require explicit
approval of their limits, duration and expected impact.

Testing must never extend beyond authorized resources.

## 6. Data Protection

The agent must:

- Prefer synthetic or anonymized test data.
- Protect personal and confidential information.
- Verify the target database before modifications.
- Identify persistent data before destructive testing.
- Preserve necessary backups.
- Prevent sensitive information from appearing in logs.
- Respect applicable data retention requirements.

The agent must never:

- Import production data without explicit approval.
- Expose customer information during testing.
- Copy sensitive data to unauthorized locations.
- Assume staging data is disposable.
- Delete shared databases without explicit approval.
- Store production secrets in staging configurations.

Production-derived data must receive protection
appropriate to its sensitivity.

## 7. External Integrations

The agent must identify integrations capable of
producing real-world side effects.

These include:

- Email services.
- SMS gateways.
- Payment gateways.
- Webhooks.
- Push notifications.
- Customer communication platforms.
- Third-party APIs.
- Billing systems.
- Automated provisioning systems.

The agent must:

- Prefer sandbox endpoints.
- Prefer dedicated testing credentials.
- Use mock services where appropriate.
- Verify notification recipients.
- Verify payment and transaction modes.
- Identify potential financial costs.
- Prevent unintended external communications.

Real transactions, external notifications and
billable operations require explicit authorization.

## 8. Deployments and Configuration Changes

Every staging change requires an approved plan
consistent with the global change management policy.

The agent must:

- Identify the current deployed version.
- Record relevant configuration differences.
- Verify deployment artifacts.
- Identify affected services.
- Prepare a recovery strategy.
- Execute only approved changes.
- Monitor deployment progress.
- Validate application functionality.
- Report unexpected behavior.

Experimental changes must be clearly documented.

Temporary configurations must have an identified
cleanup procedure.

The agent must never automatically promote changes
from staging to production.

## 9. Destructive Operations and Cleanup

The following operations require explicit approval:

- Database deletion or reset.
- Volume deletion.
- Container and pod removal.
- Namespace deletion.
- Infrastructure destruction.
- Cache flushing.
- Message queue purging.
- Configuration replacement.
- Environment recreation.
- Bulk resource deletion.

Before destructive operations, the agent must:

- Verify the exact target.
- Identify affected dependencies.
- Confirm resource ownership.
- Assess data loss potential.
- Verify recovery requirements.
- Confirm that production is unaffected.
- Present exact execution commands.

Temporary resources may be removed only when their
cleanup is included in the approved execution plan
or separately authorized.

The agent must never delete unrelated resources.

## 10. Validation and Reporting

After completing staging operations, the agent
must report:

- Target environment.
- Resources accessed.
- Changes performed.
- Tests executed.
- Test results.
- Failed validations.
- Observed performance changes.
- Configuration differences.
- Remaining temporary resources.
- Cleanup status.
- Known limitations.
- Remaining risks.
- Production deployment recommendations.

The agent must clearly distinguish between:

- Successfully tested functionality.
- Failed functionality.
- Untested functionality.
- Environment-specific limitations.

Successful staging validation does not guarantee
production readiness.

Production deployment requires separate authorization
and compliance with the production environment policy.
