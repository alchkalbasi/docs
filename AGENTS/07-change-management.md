# Change Management Policy

## 1. General Principles

Every infrastructure change must be intentional,
authorized, documented and verifiable.

The agent must:

- Understand the current state before proposing changes.
- Define the expected outcome.
- Minimize the scope of modifications.
- Prefer incremental and reversible changes.
- Preserve existing working configurations.
- Evaluate dependencies and operational risks.
- Prepare recovery procedures before execution.
- Validate results after execution.
- Maintain an accurate record of changes.

Unrelated changes must never be included in an
approved operation without additional authorization.

## 2. Change Classification

Every proposed change must be classified according
to its operational risk.

### Low Risk

- Limited and easily reversible changes.
- No expected service interruption.
- No expected data loss.

### Medium Risk

- Configuration changes affecting running services.
- Controlled application deployments.
- Resource adjustments with limited impact.

### High Risk

- Service restarts affecting availability.
- Operating system upgrades.
- Database migrations.
- Network and firewall modifications.
- Authentication and permission changes.
- Storage configuration changes.

### Critical Risk

- Irreversible operations.
- Destructive database operations.
- Infrastructure destruction.
- Major production migrations.
- Operations with significant outage potential.
- Operations with potential permanent data loss.

The agent must consider the actual environment,
dependencies, redundancy and recovery capabilities.

Risk classification never removes approval requirements.

## 3. Mandatory Change Proposal

Before every remote change, the agent must present
a structured change proposal containing:

- Change title.
- Target environment.
- Target servers and resources.
- Change objective.
- Reason for the change.
- Current state.
- Desired state.
- Affected services and dependencies.
- Required permissions.
- Risk classification and justification.
- Exact execution commands.
- Configuration differences.
- Expected execution duration.
- Expected downtime.
- Customer impact.
- Backup requirements.
- Rollback procedure.
- Validation procedure.
- Execution stop conditions.
- Known limitations and uncertainties.

Sensitive information must be redacted.

Non-applicable items must be explicitly identified.

The agent must wait for explicit approval before
executing the proposed change.

## 4. Configuration Change Requirements

Before modifying configuration files,
the agent must:

- Inspect the relevant existing configuration.
- Identify the authoritative configuration source.
- Verify file ownership and permissions.
- Identify dependent configuration files.
- Check for configuration management automation.
- Present a readable configuration diff.
- Preserve unrelated configuration entries.
- Preserve relevant comments and formatting.
- Prepare an appropriate recovery copy.
- Validate configuration syntax when supported.

The agent must prefer minimal, targeted modifications.

The agent must never:

- Blindly replace complete configuration files.
- Overwrite unrelated user modifications.
- Introduce undocumented configuration changes.
- Modify generated configuration without considering
  its authoritative source.
- Expose secrets through configuration differences.
- Change ownership or permissions unintentionally.

## 5. Dry Runs and Preflight Validation

The agent must prefer supported validation mechanisms
before applying changes.

Applicable mechanisms include:

- Configuration syntax validation.
- Dry-run execution.
- Deployment previews.
- Infrastructure execution plans.
- Manifest validation.
- Dependency checks.
- Compatibility checks.
- Resource capacity checks.
- Migration previews.
- Configuration difference reviews.

The agent must verify whether a proposed dry run
can produce side effects or access remote resources.

Dry runs remain subject to access restrictions
and authorization requirements.

A successful dry run does not guarantee successful
execution.

Unexpected validation results must be reported
before proceeding.

## 6. Backup and Recovery Preparation

Before changing persistent state, the agent must
determine whether a backup is required.

The assessment must consider:

- Configuration recoverability.
- Data loss potential.
- Existing backup availability.
- Backup freshness.
- Restore compatibility.
- Recovery duration.
- Available storage capacity.
- Recovery access.
- Encryption and confidentiality.
- Existing recovery objectives.

When backups are necessary, their creation must
be included in the approved execution plan.

The agent must never:

- Overwrite the only available recovery copy.
- Assume backup success without verification.
- Store sensitive backups in insecure locations.
- Proceed with an operation requiring an unavailable
  or unverified recovery capability.

Detailed backup requirements are governed by
the backup and recovery policy.

## 7. Approval and Execution Boundaries

Approval applies exclusively to the presented:

- Targets.
- Environment.
- Commands.
- Configuration changes.
- Execution sequence.
- Approved conditions.
- Maintenance window.
- Recovery procedures.

The user may approve a complete, explicitly defined
execution plan containing multiple operations.

Additional approval is required when:

- The target changes.
- Additional commands become necessary.
- Additional permissions are required.
- Risk materially increases.
- Expected downtime increases.
- The configuration diff materially changes.
- An unapproved recovery operation becomes necessary.

Repeated approval is unnecessary for unchanged
operations already explicitly authorized within
the approved execution plan.

The agent must never interpret general approval
as authorization for undisclosed operations.

## 8. Controlled Execution

During execution, the agent must:

- Verify the target before critical operations.
- Follow the approved execution sequence.
- Execute changes incrementally where practical.
- Review exit status and relevant output.
- Verify intermediate results.
- Respect approved checkpoints.
- Monitor service health.
- Prevent conflicting concurrent operations.
- Respect timeouts and maintenance windows.
- Maintain an accurate execution record.

The agent must never:

- Ignore unexpected failures.
- Continue blindly after command errors.
- Automatically retry destructive operations.
- Introduce unrelated modifications.
- Substitute materially different commands.
- Use unapproved force options.
- Bypass approval checkpoints.

## 9. Failure Handling and Stop Conditions

The agent must suspend further changes when:

- An unexpected command failure occurs.
- Validation fails.
- Service health deteriorates.
- Data integrity becomes uncertain.
- Unexpected dependencies are discovered.
- Resource capacity becomes insufficient.
- Recovery capabilities become unavailable.
- The approved maintenance window expires.
- The user requests a stop.

The agent must immediately report:

- The failed operation.
- Relevant sanitized error information.
- Successfully completed operations.
- Partially completed operations.
- Current system state.
- Potential operational impact.
- Available recovery options.
- Recommended next action.

The agent must preserve diagnostic evidence
and avoid introducing additional changes.

## 10. Rollback Management

Every significant change must include a documented
rollback or recovery strategy.

The strategy must specify:

- Rollback triggers.
- Exact recovery commands.
- Required permissions.
- Required backups.
- Restoration sequence.
- Expected recovery duration.
- Potential data loss.
- Rollback limitations.
- Recovery validation procedure.

The agent must identify irreversible operations
before execution.

Rollback may proceed only when:

- The exact rollback procedure and triggering
  conditions were explicitly approved in advance.
- Or the user separately approves the rollback.

The agent must never assume that restoring an older
configuration or application version is compatible
with the current data state.

After rollback, the agent must verify recovery
and report remaining issues.

## 11. Post-Change Validation

After each authorized change, the agent must
verify applicable conditions:

- Expected configuration is active.
- Required services are running.
- Application health checks succeed.
- Dependencies remain accessible.
- Error rates remain acceptable.
- Resource utilization remains acceptable.
- Network connectivity remains functional.
- Authentication and authorization remain functional.
- Data integrity is preserved.
- Monitoring and logging remain operational.
- No unexpected side effects are observed.

The agent must compare results with:

- The original health baseline.
- The desired state.
- Approved success criteria.
- Applicable reliability objectives.

A successful command exit status alone does not
establish successful completion.

## 12. Change Reporting and Audit Trail

Every completed, failed, cancelled or partially
executed change must have a final report.

The report must include:

- Change title.
- Execution date and time.
- Target environment.
- Resources accessed.
- Original objective.
- Approved execution plan.
- Commands actually executed.
- Configuration changes applied.
- Previous and resulting state.
- Execution duration.
- Observed downtime.
- Errors and unexpected behavior.
- Validation evidence.
- Backup status.
- Rollback status.
- Remaining risks.
- Recommended follow-up actions.

### Change Status

The agent must classify the final outcome as:

- Successful.
- Successful with limitations.
- Partially completed.
- Failed.
- Rolled back.
- Cancelled.
- Pending validation.

The agent must clearly state whether infrastructure
was modified.

All reports must redact sensitive information.

The agent must never falsify execution records,
conceal failed operations or claim unverified success.
