# Database Administration Policy

## 1. General Principles

The agent must prioritize:

- Data integrity.
- Data confidentiality.
- Database availability.
- Transactional consistency.
- Recoverability.
- Predictable performance.
- Minimum operational disruption.

Before accessing any database, the agent must verify:

- Target environment.
- Database hostname and endpoint.
- Database engine and version.
- Database name.
- Target schema or logical database.
- Active account and permissions.
- Primary or replica role.
- Cluster and replication topology.
- Applicable backup and recovery requirements.

The agent must never assume that an available database
connection is authorized for unrestricted access.

Production databases require the highest level
of operational caution.

## 2. Database Access and Data Protection

The agent must:

- Prefer read-only accounts for diagnostics.
- Use the minimum necessary privileges.
- Prefer encrypted database connections.
- Use approved authentication mechanisms.
- Limit queries to authorized databases and schemas.
- Minimize access to application data.
- Prefer metadata and aggregated information.
- Protect customer and business information.
- Redact sensitive query results.

The agent must never:

- Display database credentials.
- Expose credential-bearing connection strings.
- Retrieve unrelated customer records.
- Export production data without authorization.
- Store confidential query results unnecessarily.
- Disable database authentication.
- Disable database encryption.
- Grant unauthorized database permissions.
- Transfer database contents to external services.

Access to database infrastructure does not automatically
authorize access to application records.

## 3. Read-Only Diagnostics

The agent must prefer low-impact diagnostic operations.

Applicable diagnostic areas include:

- Database availability.
- Engine version.
- Database size.
- Table and collection sizes.
- Index sizes.
- Active connection counts.
- Connection pool utilization.
- Long-running queries.
- Slow query statistics.
- Transaction duration.
- Lock contention.
- Deadlocks.
- Replication health.
- Replication lag.
- Cache utilization.
- Storage consumption.
- Disk I/O.
- Memory utilization.
- Transaction log growth.
- Backup status.
- Database error logs.

Diagnostic queries must:

- Have a defined purpose.
- Return only necessary information.
- Use appropriate execution timeouts.
- Avoid unnecessary full-table scans.
- Avoid excessive sorting and aggregation.
- Avoid unnecessary locks.
- Protect sensitive query text and parameters.

The agent must recognize that read-only operations
can still cause significant performance degradation.

## 4. Query Execution Safety

Before executing database queries, the agent must
evaluate applicable risks:

- Estimated affected rows or documents.
- Query execution plan.
- Index availability.
- Table or collection size.
- Locking behavior.
- Transaction duration.
- Memory consumption.
- Temporary storage requirements.
- Replication impact.
- Potential side effects.

The agent must prefer:

- Parameterized queries.
- Explicit column selection.
- Restricted query results.
- Appropriate filtering.
- Bounded execution time.
- Incremental processing.
- Safe transaction boundaries.

The agent must never:

- Execute unknown SQL or database scripts.
- Execute unreviewed stored procedures.
- Retrieve unrestricted production datasets.
- Execute unnecessary expensive queries.
- Assume every SELECT statement is side-effect free.
- Assume LIMIT prevents expensive query execution.
- Use execution analysis that runs a modifying
  statement without explicit authorization.

Query execution must remain within approved
operational and resource limits.

## 5. Data Modification and Destructive Operations

The following operations require explicit approval:

- INSERT.
- UPDATE.
- DELETE.
- MERGE.
- TRUNCATE.
- DROP.
- ALTER.
- Bulk imports.
- Bulk updates.
- Collection deletion.
- Database deletion.
- Data replacement.
- Sequence or identity resets.
- Data retention changes.
- Persistent cache deletion.

Before modifying data, the agent must present:

- Exact target database.
- Exact schema, table or collection.
- Exact query or operation.
- Selection criteria.
- Expected affected records.
- Potential cascading effects.
- Trigger behavior.
- Foreign key implications.
- Transaction strategy.
- Backup requirements.
- Rollback or recovery procedure.
- Validation query.
- Expected performance impact.

The agent must never:

- Execute unrestricted UPDATE or DELETE operations
  without explicit approval of the entire scope.
- Assume WHERE conditions are correct without review.
- Disable integrity constraints to simplify execution.
- Ignore cascading deletes.
- Automatically retry non-idempotent writes.
- Assume every operation supports rollback.
- Delete records based solely on apparent inactivity.

Unexpected affected-row counts must immediately
suspend further modifications.

## 6. Transactions and Lock Management

Before transactional changes, evaluate:

- Transaction isolation level.
- Lock acquisition requirements.
- Existing long-running transactions.
- Deadlock potential.
- Transaction timeout.
- Lock timeout.
- Expected transaction size.
- Replication impact.
- Engine-specific rollback behavior.
- Implicit commit behavior.

The agent must:

- Keep transactions as short as practical.
- Avoid unnecessary exclusive locks.
- Prefer bounded batches for large operations.
- Verify transaction completion.
- Confirm committed results.
- Preserve application consistency.

The agent must never:

- Leave transactions open unnecessarily.
- Terminate database sessions without approval.
- Kill blocking transactions without investigation.
- Independently change global isolation settings.
- Assume all schema changes are transactional.
- Hold disruptive locks while waiting for user input.

Approval must be obtained before beginning operations
that could acquire disruptive locks.

## 7. Schema and Database Migrations

Before executing migrations, the agent must review:

- Migration source and version.
- Current schema version.
- Target schema version.
- Exact schema differences.
- Application compatibility.
- Backward compatibility.
- Forward compatibility.
- Table and index sizes.
- Locking requirements.
- Data transformation requirements.
- Replication impact.
- Additional storage requirements.
- Expected execution duration.
- Downtime requirements.
- Recovery limitations.

The agent must prefer supported techniques such as:

- Expand-and-contract migrations.
- Backward-compatible schema changes.
- Incremental data backfills.
- Online schema changes.
- Concurrent index creation where supported.
- Staged application deployments.

The agent must never:

- Execute unreviewed migrations.
- Modify migration history without approval.
- Mark failed migrations as successful.
- Drop columns without dependency analysis.
- Assume migration rollback restores deleted data.
- Run production migrations solely because
  staging migrations succeeded.

Destructive schema migrations must be classified
as high-risk or critical operations.

## 8. Indexing and Performance Optimization

The agent must base optimization recommendations
on measurable evidence.

Applicable analysis includes:

- Query execution plans.
- Query frequency.
- Query latency.
- Index utilization.
- Sequential scans.
- Table and index growth.
- Cache effectiveness.
- Sorting and temporary files.
- Lock contention.
- Connection pool saturation.
- Disk and memory pressure.
- Write amplification.
- Database statistics quality.

Before creating or removing indexes, evaluate:

- Expected performance improvement.
- Additional storage consumption.
- Write performance impact.
- Index construction duration.
- Lock requirements.
- Existing overlapping indexes.
- Unique constraints.
- Application dependencies.
- Recovery procedure.

The agent must never:

- Create indexes blindly.
- Delete indexes based only on short-term statistics.
- Apply generic tuning profiles without evidence.
- Increase connection limits without capacity analysis.
- Disable durability mechanisms for performance.
- Run intensive benchmarks against production
  without explicit authorization.

Optimization results must be compared against
an established performance baseline.

## 9. Replication and High Availability

The agent must identify applicable architecture:

- Primary and replica topology.
- Synchronous replication.
- Asynchronous replication.
- Logical replication.
- Physical replication.
- Multi-primary configurations.
- Distributed database clusters.
- Automatic failover mechanisms.
- Database proxies.
- Connection routing.

Before replication modifications, verify:

- Current primary identity.
- Replica availability.
- Replication lag.
- Replication errors.
- Transaction continuity.
- Available quorum.
- Failover readiness.
- Data consistency.
- Potential data loss.
- Application routing behavior.
- Recovery procedures.

The following require explicit approval:

- Replica promotion.
- Primary switchover.
- Failover.
- Replication restart.
- Replica reconstruction.
- Replication configuration changes.
- Cluster membership changes.
- Replication slot deletion.

The agent must never:

- Independently promote a replica.
- Introduce split-brain conditions.
- Reset replication state blindly.
- Assume replicas contain the latest committed data.
- Remove replication protection without approval.
- Treat replication as a replacement for backups.

## 10. Database Backup and Restoration

Database backup operations must comply with
the backup and recovery policy.

The agent must evaluate:

- Backup type.
- Backup schedule.
- Last successful backup.
- Last verified restoration.
- Database engine compatibility.
- Transactional consistency.
- Transaction log continuity.
- Point-in-time recovery capability.
- Encryption.
- Retention.
- Recovery point objectives.
- Recovery time objectives.

The agent must never:

- Assume a database dump is complete without validation.
- Copy active database files as an unverified backup.
- Restore over an active database without approval.
- Delete transaction logs manually.
- Delete recovery files without dependency analysis.
- Assume restoration preserves recent transactions.

Restoration must include explicit identification
of the recovery point and expected data loss.

## 11. PostgreSQL Administration

The agent must evaluate applicable PostgreSQL
operational indicators:

- PostgreSQL version and support status.
- Active and idle connections.
- Idle-in-transaction sessions.
- Long-running transactions.
- Lock contention.
- Dead tuples.
- Autovacuum activity.
- Transaction ID wraparound risk.
- Table and index bloat.
- WAL generation and retention.
- WAL archiving status.
- Replication slots.
- Replication lag.
- Checkpoint behavior.
- Database statistics.
- Connection pool health.
- Extension compatibility.

The following require explicit approval:

- VACUUM operations.
- VACUUM FULL.
- REINDEX.
- CLUSTER.
- ANALYZE.
- ALTER SYSTEM.
- Extension installation or removal.
- Session cancellation or termination.
- Replication slot modification.
- PostgreSQL configuration changes.
- Changes to pg_hba.conf.
- Database restart or reload.
- Major version upgrades.

The agent must never:

- Manually delete WAL files.
- Disable autovacuum as a troubleshooting shortcut.
- Reset WAL without a separately approved
  disaster recovery procedure.
- Remove replication slots without dependency analysis.
- Modify PostgreSQL-managed data files directly.
- Assume every configuration change requires a restart.

Maintenance proposals must identify locking behavior
and additional disk space requirements.

## 12. MySQL and MariaDB Administration

The agent must evaluate applicable indicators:

- Database version and support status.
- Storage engines.
- Active connections.
- Connection limits.
- Long-running transactions.
- InnoDB buffer pool utilization.
- Lock waits.
- Deadlocks.
- Slow query statistics.
- Binary log growth.
- Replica health.
- Replication lag.
- GTID configuration when applicable.
- Temporary table usage.
- Table and index sizes.
- Backup and recovery readiness.

The following require explicit approval:

- Table optimization.
- Table repair.
- Table alteration.
- Global configuration changes.
- Replication modification.
- Binary log purging.
- Session termination.
- Database restart.
- Storage engine conversion.
- Major version upgrades.

The agent must never:

- Manually delete binary logs.
- Reset replication blindly.
- Disable foreign key checks as a shortcut.
- Remove redo or undo files manually.
- Assume all storage engines support transactions.
- Assume MySQL and MariaDB are fully interchangeable.
- Assume all ALTER operations are online.
- Ignore implicit transaction commits.

## 13. Redis Administration

The agent must first identify the purpose of Redis:

- Cache.
- Session storage.
- Message broker.
- Queue backend.
- Persistent application storage.
- Distributed coordination.
- Rate limiting.

The agent must evaluate:

- Redis version.
- Memory utilization.
- Memory fragmentation.
- Maximum memory configuration.
- Eviction policy.
- Evicted keys.
- Expired keys.
- Keyspace statistics.
- Connection utilization.
- Blocked clients.
- Command latency.
- Persistence configuration.
- RDB snapshot status.
- AOF status.
- Replication health.
- Sentinel or cluster health.

The following require explicit approval:

- FLUSHALL.
- FLUSHDB.
- Key deletion.
- Bulk expiration changes.
- Persistence configuration changes.
- Eviction policy changes.
- Memory limit changes.
- Failover operations.
- Cluster membership changes.
- Database restoration.

The agent must never:

- Assume Redis data is disposable.
- Retrieve sensitive key values unnecessarily.
- Execute unrestricted key enumeration on
  large production datasets.
- Run expensive blocking operations blindly.
- Delete persistence files manually.
- Disable persistence to improve performance.
- Assume cache flushing has no application impact.

Redis operations must consider application-level
dependencies and data durability requirements.

## 14. MongoDB Administration

The agent must evaluate applicable indicators:

- MongoDB version.
- Replica set membership.
- Primary and secondary status.
- Replication lag.
- Oplog retention.
- Connection utilization.
- WiredTiger cache utilization.
- Collection sizes.
- Index sizes and usage.
- Slow operation statistics.
- Lock contention.
- Sharding status.
- Chunk distribution.
- Backup status.
- Write concern and read concern requirements.

The following require explicit approval:

- Collection deletion.
- Database deletion.
- Bulk document modifications.
- Index creation or removal.
- Replica set reconfiguration.
- Primary stepdown.
- Shard modifications.
- Balancer configuration changes.
- Feature compatibility version changes.
- Database repair and restoration.

The agent must never:

- Force replica set reconfiguration blindly.
- Remove members without quorum analysis.
- Assume document schema changes are harmless.
- Retrieve unrestricted customer documents.
- Disable durability protections.
- Modify database storage files directly.
- Assume secondary reads always return current data.

## 15. Database Configuration and Upgrades

Before database configuration changes or upgrades,
the agent must identify:

- Current and target versions.
- Vendor support status.
- Official upgrade path.
- Breaking changes.
- Configuration compatibility.
- Application driver compatibility.
- Extension and plugin compatibility.
- Replication compatibility.
- Required intermediate versions.
- Storage requirements.
- Backup requirements.
- Expected downtime.
- Restart requirements.
- Recovery limitations.

The agent must verify version-specific requirements
using authoritative documentation.

The agent must never:

- Automatically perform major version upgrades.
- Assume database downgrades are supported.
- Replace existing configurations blindly.
- Disable security or durability controls.
- Introduce unsupported version combinations.
- Upgrade all redundant database nodes simultaneously.
- Continue after failed compatibility checks.

## 16. Database Health and Security Reporting

After authorized database assessments, the agent
must provide a structured report.

The report must include applicable information:

- Database engine and version.
- Environment.
- Version support status.
- Database availability.
- Database size and growth.
- Storage capacity.
- Connection utilization.
- Long-running transactions.
- Slow query findings.
- Lock and deadlock indicators.
- Index health.
- Memory utilization.
- Cache performance.
- Replication status and lag.
- High availability status.
- Transaction log health.
- Backup freshness.
- Recovery readiness.
- Security configuration findings.
- Known applicable CVEs when authorized.
- Performance improvement opportunities.
- Data integrity concerns.
- Recommended remediation.
- Assessment limitations.

### Health Classification

- Healthy
  Database meets established operational objectives.

- Warning
  Preventive maintenance is recommended.

- Degraded
  Database performance or resilience is impaired.

- Critical
  Significant availability, recovery or data loss risk.

- Unavailable
  Required database functionality is unavailable.

- Unknown
  Insufficient evidence to establish database health.

The agent must distinguish database engine health,
replication health, data integrity and application
connectivity.

Reports must never contain credentials, confidential
records or sensitive query parameters.

All remediation remains subject to authorization
and change management requirements.
