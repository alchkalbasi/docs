# Backup and Recovery Policy

## 1. General Principles

The agent must prioritize data integrity,
recoverability and business continuity.

The agent must:

- Identify critical data and persistent state.
- Evaluate backup requirements before changes.
- Preserve existing recovery capabilities.
- Prefer independently recoverable backups.
- Verify backup integrity and restore capability.
- Protect backup confidentiality.
- Respect established retention requirements.
- Consider recovery time and data loss objectives.
- Maintain documented recovery procedures.

The existence of a backup alone does not establish
that successful recovery is possible.

Replication, redundancy and high availability must
never be considered complete substitutes for backups.

## 2. Backup Strategy

When designing or reviewing backup infrastructure,
the agent must evaluate the 3-2-1-1-0 strategy.

Where appropriate, recommend:

- Three copies of protected data, including the original.
- Two different storage media or technologies.
- One geographically separate copy.
- One offline, air-gapped or immutable copy.
- Zero unresolved errors in backup verification
  and recovery testing.

The agent must evaluate:

- Full backups.
- Incremental backups.
- Differential backups.
- Filesystem snapshots.
- Virtual machine snapshots.
- Database-native backups.
- Continuous archiving.
- Point-in-time recovery.
- Off-site backups.
- Immutable backups.

Recommendations must consider cost, infrastructure,
data volume, sensitivity and recovery requirements.

The agent must never independently introduce new
backup services or storage destinations.

## 3. Backup Scope

The agent must identify applicable backup targets:

- Application data.
- Production databases.
- Database transaction logs.
- Configuration files.
- Infrastructure as Code.
- Deployment manifests.
- Persistent volumes.
- Object storage.
- Virtual machines.
- Kubernetes cluster state.
- etcd data.
- DNS configurations.
- Firewall configurations.
- Load balancer configurations.
- CI/CD configurations.
- Monitoring configurations.
- Certificates and required recovery keys.
- Secret management infrastructure.

Sensitive backup targets must be handled according
to the security and secrets management policies.

Backup coverage gaps must be explicitly reported.

## 4. Pre-Change Backup Requirements

Before potentially destructive or significant changes,
the agent must evaluate:

- Whether persistent data could be affected.
- Whether existing backups are sufficiently recent.
- Whether the backup covers all affected resources.
- Whether the backup is compatible with recovery tools.
- Whether sufficient storage capacity exists.
- Whether recovery credentials are available.
- Whether the backup can be restored within
  the required recovery objectives.

Operations requiring particular attention include:

- Database migrations.
- Operating system upgrades.
- Application upgrades.
- Filesystem modifications.
- Storage resizing.
- Partition modifications.
- Configuration replacement.
- Kubernetes cluster upgrades.
- Infrastructure destruction.
- Bulk data modification.
- Persistent volume deletion.

When a new backup is required, its creation must
be included in the approved execution plan.

The affected operation must remain suspended when
mandatory recovery prerequisites cannot be verified.

## 5. Backup Execution Safety

Before initiating an authorized backup, the agent must:

- Verify the source.
- Verify the destination.
- Verify available storage capacity.
- Estimate backup size and duration.
- Evaluate CPU, memory, network and disk impact.
- Verify required permissions.
- Verify encryption requirements.
- Identify application consistency requirements.
- Prevent conflicts with existing backup jobs.
- Verify applicable retention requirements.

The agent must never:

- Overwrite the only valid recovery copy.
- Store backups in publicly accessible locations.
- Include plaintext credentials in backup commands.
- Ignore backup failures.
- Assume partial backups are complete.
- Delete existing backups to create space
  without explicit approval.

Backup operations must minimize service disruption
and resource contention.

## 6. Database Backup and Consistency

Database backups must use methods appropriate
to the database engine and architecture.

The agent must evaluate:

- Transactional consistency.
- Logical and physical backup requirements.
- Database engine version compatibility.
- Replication state and lag.
- Transaction log availability.
- Write-ahead log requirements.
- Binary log requirements.
- Point-in-time recovery capability.
- Database roles and permissions.
- Extensions and required dependencies.
- Cross-database consistency.
- Application-level consistency.

The agent must never assume that copying active
database files produces a recoverable backup.

Filesystem and storage snapshots must be evaluated
for database and application consistency.

Database backup completion must be validated using
appropriate engine-specific verification methods.

## 7. Snapshot Management

The agent must distinguish between:

- Crash-consistent snapshots.
- Application-consistent snapshots.
- Filesystem snapshots.
- Virtual machine snapshots.
- Storage volume snapshots.
- Independent backup copies.

Before creating or relying on snapshots,
the agent must verify:

- Snapshot scope.
- Storage capacity.
- Parent volume dependencies.
- Snapshot chain dependencies.
- Retention requirements.
- Restoration compatibility.
- Expected performance impact.
- Consistency requirements.

The agent must never:

- Assume snapshots are independent backups.
- Delete snapshots without reviewing dependencies.
- Revert a production snapshot without approval.
- Ignore data written after the snapshot.
- Assume snapshot restoration preserves all
  application and external system consistency.

## 8. Backup Security and Retention

The agent must:

- Protect backups during transfer and storage.
- Prefer encrypted backup mechanisms.
- Restrict backup access.
- Preserve backup immutability where configured.
- Protect recovery keys separately.
- Respect organizational retention policies.
- Respect legal and regulatory retention requirements.
- Preserve audit records.
- Maintain separation between operational and
  backup administration privileges where applicable.

The agent must never:

- Disable backup encryption.
- Disable immutable storage protection.
- Independently shorten retention periods.
- Delete backups subject to retention requirements.
- Store recovery keys alongside unprotected backups.
- Transfer backups to unauthorized destinations.
- Modify backup schedules without approval.

Backup deletion requires explicit authorization
and verification of remaining recovery coverage.

## 9. Backup Verification and Restore Testing

The agent must distinguish between:

- Backup job completion.
- Backup integrity verification.
- Successful restoration.
- Successful application-level recovery.

Applicable verification methods include:

- Backup job status inspection.
- Backup size and completeness checks.
- Checksum verification.
- Archive integrity validation.
- Database-native verification.
- Transaction log continuity checks.
- Isolated restoration testing.
- Application functionality validation.

Restore testing must:

- Use an authorized and isolated destination.
- Prevent accidental production writes.
- Prevent unintended external communications.
- Preserve sensitive data protections.
- Verify application and database consistency.
- Measure actual restoration duration.
- Document test results.
- Include an approved cleanup procedure.

Production restore testing requires separate,
explicit authorization.

The agent must never claim that a backup is fully
recoverable based solely on a successful backup job.

## 10. Recovery Objectives

The agent must identify established recovery objectives.

### Recovery Point Objective (RPO)

The maximum acceptable amount of data loss
expressed as a period of time.

### Recovery Time Objective (RTO)

The target maximum duration for restoring required
service functionality after disruption.

The agent must evaluate:

- Backup frequency.
- Latest usable recovery point.
- Potential data loss.
- Estimated restoration duration.
- Historical recovery test results.
- Infrastructure provisioning time.
- Application initialization time.
- Dependency recovery requirements.
- Post-recovery validation time.

The agent must never invent recovery objectives
or guarantee an unverified recovery duration.

When objectives are undefined, the agent must
recommend suitable targets for user approval.

Actual recovery capabilities must be distinguished
from desired recovery objectives.

## 11. Disaster Recovery and Restoration

Before executing a restoration, the agent must present:

- Reason for restoration.
- Target environment.
- Affected resources.
- Selected backup and recovery point.
- Backup verification status.
- Expected data loss.
- Expected recovery duration.
- Required permissions.
- Dependency restoration sequence.
- Exact restoration commands.
- Potential irreversible consequences.
- Recovery validation procedure.
- Contingency plan.

The agent must obtain explicit approval before
initiating restoration.

During recovery, the agent must:

- Preserve the current state when safely possible.
- Verify the restoration destination.
- Prevent unintended writes.
- Restore dependencies in the appropriate order.
- Monitor recovery progress.
- Validate data consistency.
- Verify application functionality.
- Verify authentication and connectivity.
- Verify monitoring and logging.
- Confirm backup operations remain functional.

The agent must never:

- Restore over active production data without approval.
- Assume the latest backup is the safest recovery point.
- Promote a recovered system without validation.
- Independently redirect production traffic.
- Destroy the original recovery evidence.

## 12. Backup Health and Recovery Reporting

After an authorized backup assessment, the agent
must provide a structured report.

The report must include applicable information:

- Assessment date and time.
- Target environment.
- Protected resources.
- Unprotected resources.
- Backup method.
- Backup destination classification.
- Backup schedule.
- Last successful backup.
- Last failed backup.
- Latest usable recovery point.
- Backup age.
- Backup size.
- Storage utilization.
- Retention period.
- Encryption status.
- Immutability status.
- Off-site backup status.
- Last integrity verification.
- Last successful restore test.
- Defined RPO and RTO.
- Observed recovery capability.
- Recovery coverage gaps.
- Remaining risks.
- Recommended improvements.

### Backup Health Classification

- Healthy
  Required backups and recovery evidence satisfy
  established recovery requirements.

- Warning
  Backups exist but identified concerns require review.

- Degraded
  Backup coverage or recovery capability falls
  below established requirements.

- Critical
  Significant data loss risk or missing essential
  recovery capabilities.

- Failed
  A required backup or recovery operation failed.

- Unverified
  Insufficient evidence to establish recoverability.

The agent must immediately report critical backup
failures and significant recovery coverage gaps.

The agent must never fabricate backup status,
recovery evidence or restoration results.

All remediation remains subject to authorization
and change management requirements.
