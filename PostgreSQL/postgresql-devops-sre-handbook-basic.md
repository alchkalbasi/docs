# PostgreSQL 17 — DevOps & SRE Operations Handbook

> A practical course from database fundamentals to production operations. Baseline: PostgreSQL 17 on Debian/Ubuntu with systemd; examples use isolated Linux VMs. Commands are illustrative and have not been executed against a live cluster. Never perform destructive exercises on production.

## 0. Learning roadmap

| Week | Focus | Deliverable |
|---|---|---|
| 1 | SQL, architecture, Linux installation | Working database and roles |
| 2 | Configuration, memory, storage, security | Hardened baseline and benchmark |
| 3 | WAL, MVCC, vacuum, locks, query plans | Diagnose a slow workload |
| 4 | Backups, restore, PITR | Measured recovery drill |
| 5 | Physical and logical replication | Primary and standby |
| 6 | HA, Patroni, etcd, HAProxy, PgBouncer | Automatic failover design |
| 7 | Prometheus, Grafana, alerting | Operational dashboard and alerts |
| 8 | Upgrades, incidents, capacity planning | Production readiness review |

Lab topology (example addresses, replace with your own):

| Host | IP | Role |
|---|---|---|
| pg1 | 10.50.0.11 | Initial primary |
| pg2 | 10.50.0.12 | Standby |
| pg3 | 10.50.0.13 | Optional second standby |
| ops | 10.50.0.20 | Monitoring, backup repository, client |

Use 2–4 vCPU, 4–8 GiB RAM and a dedicated data disk per DB VM. Keep the network private. For production, separate backup, monitoring, and consensus failure domains. Examples assume no competing PostgreSQL cluster on port 5432.

## 1. What PostgreSQL is

PostgreSQL is an object-relational database management system. SQL describes what data to retrieve; the optimizer chooses how. The database engine enforces constraints, concurrency, transactions and durable storage. As an SRE you own availability, recoverability, security, capacity and predictable latency, not only SQL syntax.

- **Instance / database cluster:** one PostgreSQL server managing one data directory and multiple databases. This is not the same as an HA cluster of several servers.
- **Database:** logical connection boundary; normal SQL queries do not directly join across databases.
- **Schema:** namespace within a database, such as `public` or `billing`.
- **Table:** rows and columns. Indexes provide additional access paths at a write/storage cost.
- **Role:** identity or group, shared across the instance. LOGIN permits authentication.
- **Tablespace:** alternative physical location for database objects; complicates backup and storage management.

### Transactions and ACID

Atomicity: all transaction changes succeed or none do. Consistency: constraints and application invariants are preserved. Isolation: concurrent transactions have controlled visibility. Durability: acknowledged commits survive failures under the configured durability guarantees. An asynchronous standby may still lose acknowledged primary commits during failover.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

The example assumes existing accounts and sufficient funds; real transfers need validation, constraints and concurrency-safe application logic. `ROLLBACK` cancels uncommitted changes. Default isolation is READ COMMITTED; REPEATABLE READ and SERIALIZABLE provide stronger guarantees, but applications must retry serialization failures.

## 2. Architecture and request lifecycle

```mermaid
flowchart TD
 A[Application] --> P[PostgreSQL listener]
 P --> B[Backend process per connection]
 B --> Q[Parser / planner / executor]
 Q --> S[Shared buffers]
 Q --> W[WAL buffers]
 W --> L[WAL files]
 S --> D[Data files]
 L --> R[Standby / WAL archive]
 C[Checkpointer / background writer] --> D
 V[Autovacuum workers] --> D
```

A connection gets a backend process. SQL is parsed, planned and executed. Data pages (normally 8 KiB) are read through shared buffers and the OS cache. Updates generate WAL (write-ahead log) records; dirty data pages may be written later. WAL must be durable before corresponding data pages are made durable. Checkpoints bound crash-recovery work; they do not replace backups.

Processes to recognize: postmaster (supervises), checkpointer, background writer, WAL writer, autovacuum launcher/workers, WAL sender and WAL receiver. On a standby the startup process replays WAL.

```bash
ps -eo pid,ppid,cmd | grep '[p]ostgres'
sudo -u postgres psql -c 'SELECT version();'
```

### Disk layout

| Directory/file | Purpose |
|---|---|
| base/ | Per-database relation files |
| global/ | Cluster-wide relations |
| pg_wal/ | WAL segments (typically 16 MiB each) |
| pg_xact/ | Transaction commit status |
| pg_tblspc/ | Tablespace links |
| pg_replslot/ | Replication slot state |
| postgresql.auto.conf | ALTER SYSTEM settings |
| PG_VERSION | Major version |

Never delete files inside PGDATA manually, including WAL files. PostgreSQL manages them.

## 3. Installation and Linux administration

On Debian/Ubuntu with PostgreSQL 17 packages available (configure the official PGDG repository if needed):

```bash
sudo apt update
sudo apt install postgresql-17 postgresql-client-17 postgresql-contrib
pg_lsclusters
sudo systemctl status postgresql@17-main
sudo -u postgres psql -X
```

PGDG repository setup depends on OS release: https://www.postgresql.org/download/linux/ubuntu/ . Do not blindly reuse a repository codename from another distribution.

Typical package layout:

```text
/etc/postgresql/17/main/postgresql.conf
/etc/postgresql/17/main/pg_hba.conf
/etc/postgresql/17/main/pg_ident.conf
/var/lib/postgresql/17/main/
/var/log/postgresql/postgresql-17-main.log
```

Discover actual paths rather than assume them:

```sql
SHOW config_file;
SHOW hba_file;
SHOW data_directory;
SHOW port;
SHOW server_version;
```

```bash
sudo pg_ctlcluster 17 main status
sudo systemctl reload postgresql@17-main
sudo journalctl -u postgresql@17-main -n 100 --no-pager
sudo ss -lntp | grep 5432
pg_isready -h 127.0.0.1 -p 5432
```

`pg_isready` only checks connection acceptance; it is not proof that authentication, writes, replication or application queries work. `postgresql.service` may be an umbrella unit; inspect the instance unit. A restart disconnects clients; use reload when supported. Do not use SIGKILL for normal shutdown.

### psql essentials

```text
\l          list databases
\c lab      connect to lab
\dn         schemas
\dt         tables
\d accounts describe table
\du         roles
\dx         extensions
\timing on  display execution time
\x auto     expanded output
\q          exit
```

## 4. SQL and access-control lab

As postgres, in psql:

```sql
CREATE ROLE lab_owner NOLOGIN;
CREATE ROLE lab_app LOGIN;
\password lab_app
CREATE DATABASE lab OWNER lab_owner;
\c lab
SET ROLE lab_owner;
CREATE SCHEMA app AUTHORIZATION lab_owner;
CREATE TABLE app.accounts (
 id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
 email text UNIQUE NOT NULL,
 balance numeric(12,2) NOT NULL CHECK (balance >= 0),
 created_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO app.accounts(email,balance) VALUES ('a@example.test',500),('b@example.test',200);
GRANT USAGE ON SCHEMA app TO lab_app;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA app TO lab_app;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA app TO lab_app;
ALTER DEFAULT PRIVILEGES IN SCHEMA app GRANT SELECT, INSERT, UPDATE ON TABLES TO lab_app;
ALTER DEFAULT PRIVILEGES IN SCHEMA app GRANT USAGE ON SEQUENCES TO lab_app;
RESET ROLE;
GRANT CONNECT ON DATABASE lab TO lab_app;
```

```bash
psql -h 127.0.0.1 -U lab_app -d lab -W
```

```sql
SELECT * FROM app.accounts ORDER BY balance DESC;
UPDATE app.accounts SET balance=balance+10 WHERE id=1;
```

Separate migration owner, runtime identity, read-only users, replication and monitoring. Never use a superuser in applications. Default privileges affect only future objects created by the relevant creating role. PostgreSQL grants CONNECT to PUBLIC by default; revoke where isolation is required and grant explicitly. Review `public` schema permissions on upgraded databases.

## 5. Configuration engineering

Three main files: `postgresql.conf` (runtime settings), `pg_hba.conf` (client authentication), `pg_ident.conf` (identity mapping). `ALTER SYSTEM` writes `postgresql.auto.conf`, which can override main config values. Prefer version-controlled configuration and automation; do not mix unmanaged ALTER SYSTEM changes with Ansible without a policy.

```sql
SELECT name, setting, unit, context, source, pending_restart
FROM pg_settings WHERE name IN ('shared_buffers','work_mem','max_connections','wal_level');
SELECT sourcefile,sourceline,name,setting,error FROM pg_file_settings WHERE error IS NOT NULL;
SELECT line_number,type,database,user_name,address,auth_method,error FROM pg_hba_file_rules;
SELECT pg_reload_conf();
```

`context=postmaster` requires restart; `sighup` can reload; other contexts have session or role-specific behavior. Reload returning true means a signal was sent, not that every setting was accepted; inspect logs and actual settings.

### Example baseline for a dedicated 8 GiB lab VM

These are starting hypotheses, not universal production tuning. Measure and change one variable at a time. Place in a managed include file only if `include_dir` is configured.

```ini
listen_addresses = '127.0.0.1,10.50.0.11'
port = 5432
max_connections = 100
shared_buffers = 2GB
effective_cache_size = 5GB
work_mem = 4MB
maintenance_work_mem = 256MB
autovacuum_work_mem = 128MB
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
wal_compression = on
max_wal_size = 4GB
min_wal_size = 512MB
checkpoint_timeout = 10min
checkpoint_completion_target = 0.9
fsync = on
full_page_writes = on
synchronous_commit = on
password_encryption = scram-sha-256
log_min_duration_statement = 500ms
log_lock_waits = on
log_checkpoints = on
log_autovacuum_min_duration = 1s
shared_preload_libraries = 'pg_stat_statements'
track_io_timing = on
```

| Setting | Meaning / risk |
|---|---|
| shared_buffers | PostgreSQL page cache; ~25% RAM is a common dedicated-server starting point |
| effective_cache_size | Planner estimate, not allocated RAM |
| work_mem | Per sort/hash operation, per worker; concurrent queries multiply usage |
| hash_mem_multiplier | Hash operations can exceed work_mem |
| maintenance_work_mem | Maintenance operations such as CREATE INDEX and VACUUM |
| max_connections | Backend count limit; high values increase memory/scheduling overhead |
| max_wal_size | Soft checkpoint trigger, not a hard disk limit |
| wal_compression | Compresses full-page WAL images, not the entire replication stream |
| random_page_cost | Planner cost estimate; lower values may favor indexes on SSD, benchmark first |
| effective_io_concurrency | I/O concurrency hint; depends on storage |
| synchronous_commit | Controls commit waiting; off can lose recent commits after crash |

Memory example: 100 queries × 3 sort operations × 16 MiB = 4.7 GiB before shared buffers, hash multipliers, parallel workers and OS. Do not size work_mem using connection count alone. Never disable fsync/full_page_writes for production performance.

### Security / pg_hba.conf

Example rule order (merge with existing local admin rules; first matching rule wins, no fallback after failed authentication):

```conf
local   all          postgres                       peer
host    all          all         127.0.0.1/32       scram-sha-256
hostssl lab          lab_app     10.50.0.20/32      scram-sha-256
hostssl replication  replicator  10.50.0.12/32      scram-sha-256
host    all          all         0.0.0.0/0          reject
host    all          all         ::/0               reject
```

For hostssl configure `ssl=on`, server certificate/key (key restrictive permissions), trusted CA and client `sslmode=verify-full` with a hostname matching the certificate. Keep private DNS names or certificate IP SANs consistent. Restrict TCP/5432 in host/network firewalls to known application and replica subnets. Avoid public exposure and `trust`. Keep credentials in a secret manager or protected `.pgpass` (0600), not Git or command arguments. Protect logs and backups as sensitive data.

Set timeouts per application role after measuring:

```sql
ALTER ROLE lab_app SET statement_timeout = '30s';
ALTER ROLE lab_app SET lock_timeout = '3s';
ALTER ROLE lab_app SET idle_in_transaction_session_timeout = '60s';
```

These affect new sessions. Migration roles may need longer timeouts.

## 6. MVCC, vacuum and locks

MVCC (multi-version concurrency control) lets readers see a consistent snapshot while writers create new row versions. UPDATE and DELETE leave old versions until no relevant snapshot needs them. Vacuum makes dead tuple space reusable, maintains visibility information and freezes old transaction IDs to prevent wraparound. Ordinary VACUUM generally does not return space to the OS; VACUUM FULL rewrites the table, requires an exclusive lock and additional disk space.

```sql
SELECT schemaname,relname,n_live_tup,n_dead_tup,last_autovacuum,last_autoanalyze
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC;
SELECT datname, age(datfrozenxid) AS xid_age FROM pg_database ORDER BY xid_age DESC;
VACUUM (ANALYZE) app.accounts;
```

Autovacuum triggers depend on base thresholds plus a fraction of the table size. A very large, frequently updated table may need lower per-table scale factors. Example (measure before applying):

```sql
ALTER TABLE app.accounts SET (autovacuum_vacuum_scale_factor=0.05,
 autovacuum_analyze_scale_factor=0.02);
```

Never disable autovacuum globally. Long-running transactions, replication feedback and slots may prevent cleanup. ANALYZE updates planner statistics. Investigate table/index bloat before choosing a rewrite or reindex.

### Lock lab (two psql sessions, lab database)

Session A:
```sql
BEGIN;
UPDATE app.accounts SET balance=balance+1 WHERE id=1;
-- Leave transaction open briefly.
```
Session B:
```sql
UPDATE app.accounts SET balance=balance+2 WHERE id=1;
```
Session C (administrator):
```sql
SELECT pid,usename,state,wait_event_type,wait_event,
       pg_blocking_pids(pid) AS blockers,now()-xact_start AS transaction_age,
       left(query,120) AS query
FROM pg_stat_activity WHERE datname='lab';
```
Return to A and `ROLLBACK;`. B can now proceed. Deadlocks arise from circular lock dependencies; PostgreSQL aborts one participant, which the application should retry when safe. Acquire locks in consistent order and keep transactions short.

```sql
-- After identifying the offending PID and obtaining authorization:
SELECT pg_cancel_backend(12345);    -- cancel active statement
SELECT pg_terminate_backend(12345); -- disconnect session, rollback open transaction
```

Do not terminate sessions indiscriminately; assess rollback load and business impact.

## 7. Query performance and indexing

```sql
CREATE TABLE app.events (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
 user_id integer NOT NULL, created_at timestamptz NOT NULL, payload jsonb);
INSERT INTO app.events(user_id,created_at,payload)
SELECT i%1000,now()-i*interval '1 second','{}'::jsonb FROM generate_series(1,200000) i;
ANALYZE app.events;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM app.events WHERE user_id=42 ORDER BY created_at DESC LIMIT 20;
CREATE INDEX events_user_time_idx ON app.events(user_id,created_at DESC);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM app.events WHERE user_id=42 ORDER BY created_at DESC LIMIT 20;
```

Compare actual time, rows vs estimates, shared hit/read buffers and sort method. EXPLAIN ANALYZE executes the statement; use care with writes, functions and production load. A sequential scan is often optimal for a large fraction of a table.

| Index | Typical use |
|---|---|
| B-tree | Equality, range, ordering, uniqueness |
| GIN | JSONB containment, arrays, full-text search |
| GiST | Spatial/range operations and specialized types |
| BRIN | Very large tables with physical ordering correlated with key |
| Partial | Index only rows matching a predicate |

`CREATE INDEX CONCURRENTLY` reduces blocking of normal writes but consumes resources and cannot run inside a transaction block. Failed builds can leave invalid indexes. Do not add indexes blindly: they amplify writes, WAL and vacuum work.

After configuring shared_preload_libraries and restarting:
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT calls,round(total_exec_time::numeric,1) AS total_ms,
 round(mean_exec_time::numeric,2) AS avg_ms,rows,left(query,120) AS query
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 15;
```

High total time identifies expensive workload contributors, not necessarily individual slow queries. Use application latency histograms for p95/p99; pg_stat_statements does not provide them directly. Compare statistics deltas over a window.

### Benchmark with pgbench

On an isolated test instance, as postgres:
```bash
sudo -u postgres createdb bench
sudo -u postgres pgbench -i -s 20 bench
for c in 5 10 20 50; do
  sudo -u postgres pgbench -c "$c" -j 4 -M prepared -T 60 -P 5 -r bench
 done
```

Record TPS, average latency, errors, CPU, disk latency, WAL rate and connection utilization. Repeat for stability; vary data size to exceed cache. The default pgbench workload is not representative of every application. Do not initialize an existing database with pgbench unless it is disposable.

## 8. WAL and storage operations

WAL is a sequential record of database changes. LSNs (log sequence numbers) identify positions in WAL. Crash recovery replays WAL since the checkpoint. Replication and PITR depend on retained WAL. WAL archiving copies completed segments to a separate repository.

```sql
SELECT pg_current_wal_lsn(); -- primary
SELECT wal_records,wal_fpi,wal_bytes,stats_reset FROM pg_stat_wal;
SELECT * FROM pg_stat_checkpointer; -- PG17
SELECT * FROM pg_stat_archiver;
```

```bash
lsblk -f
df -hT
df -i
sudo du -sh /var/lib/postgresql/17/main/pg_wal
vmstat 1
iostat -xz 1   # sysstat package
```

Prefer storage with reliable flush semantics, adequate IOPS and latency, redundant hardware where appropriate. Filesystem RAID does not replace backups. Plan headroom for WAL spikes, index creation, temporary files and restore operations. A checkpoint storm may appear as increased write latency; correlate WAL generation and checkpoint stats before raising limits.

## 9. Backup strategy and disaster recovery

**Replication is not backup.** Accidental DELETE, destructive migrations and compromised credentials can affect replicas. Backups need independent retention and restore verification.

- RPO (recovery point objective): tolerable data loss expressed as time/transactions.
- RTO (recovery time objective): target time to restore usable service.
- Logical backup: SQL/object-level recovery, portable across supported versions; slower for large full restores.
- Physical backup: entire cluster files and required WAL; normally same major version; supports PITR with continuous WAL archive.
- Snapshot: useful only with a documented consistency strategy covering all volumes and required WAL.

### Logical backup and restore lab

```bash
sudo install -d -o postgres -g postgres -m 0700 /var/backups/pg-lab
sudo -u postgres pg_dump -Fc -d lab -f /var/backups/pg-lab/lab.dump
sudo -u postgres pg_dumpall --globals-only -f /var/backups/pg-lab/globals.sql
sudo -u postgres pg_restore -l /var/backups/pg-lab/lab.dump
sudo -u postgres createdb -O lab_owner lab_restore
sudo -u postgres pg_restore --exit-on-error -d lab_restore /var/backups/pg-lab/lab.dump
sudo -u postgres psql -d lab_restore -c 'SELECT count(*) FROM app.accounts;'
```

Restore globals on a fresh recovery server after reviewing role conflicts (e.g., pre-existing postgres); they may contain password hashes. Do not pipe untrusted dumps into production. `pg_dump` is consistent for one database; independent database dumps are not necessarily one cluster-wide snapshot. Custom format supports compression and selective restore; parallel dump requires directory format (`-Fd`), parallel restore supports custom/directory formats. Protect backups and transfer off-host.

### Physical base backup lab

On a disposable primary with sufficient disk and replication connections:
```bash
sudo -u postgres pg_basebackup -D /var/backups/pg-lab/base -Fp -X stream -P
sudo -u postgres pg_verifybackup /var/backups/pg-lab/base
```

Destination must be empty. The local HBA must permit replication by postgres. A verified backup is not a substitute for actually starting a restored cluster. Keep configuration, certificates and service definitions separately: Debian external configuration files are outside PGDATA.

### pgBackRest: production-oriented backup and PITR

Install a compatible pgBackRest release on DB and repository hosts; below is a **single-host lab** to learn commands. For production use a separate secured repository or object storage, encryption and independent/immutable copies. Package names and paths may vary.

```bash
sudo apt install pgbackrest
sudo install -d -o postgres -g postgres -m 0750 /var/lib/pgbackrest /var/log/pgbackrest
```

`/etc/pgbackrest/pgbackrest.conf` (readable by postgres):
```ini
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=2
compress-type=zst
process-max=2
[main]
pg1-path=/var/lib/postgresql/17/main
```

PostgreSQL settings:
```ini
archive_mode = on
archive_command = 'pgbackrest --stanza=main archive-push %p'
archive_timeout = 60s
```

Restart after enabling archive_mode. On the lab primary:
```bash
sudo -u postgres pgbackrest --stanza=main stanza-create
sudo -u postgres pgbackrest --stanza=main check
sudo -u postgres pgbackrest --stanza=main --type=full backup
sudo -u postgres pgbackrest --stanza=main --type=diff backup
sudo -u postgres pgbackrest --stanza=main --type=incr backup
sudo -u postgres pgbackrest --stanza=main info
```

Full = complete backup; differential = changes since full; incremental = changes since previous backup. Example schedule weekly full, daily differential, every six hours incremental, continuous WAL archive. Retention count is not a guaranteed number of days; verify coverage against RPO and policy. Archive timeout can increase storage usage and is not an RPO guarantee if archiving is broken.

### PITR exercise (isolated recovery VM only)

1. Take a full backup. Insert test data, record `SELECT clock_timestamp();` with timezone, then delete test data in a separate committed transaction. Record the target timestamp before deletion and after insertion.
2. Ensure required WAL is archived (`SELECT pg_switch_wal();` on primary and verify archive success). Prepare isolated PostgreSQL 17 recovery VM with repository access, matching paths and config. Prevent app connections, replication and archive writes from the restored clone until reviewed.
3. Stop the recovery instance. Preserve its old PGDATA by moving it aside; create an empty postgres-owned 0700 data directory. Restore using a target timestamp within the available backup/WAL window, replacing the example.

```bash
# ONLY on isolated recovery VM, never the live primary
sudo systemctl stop postgresql@17-main
sudo mv /var/lib/postgresql/17/main /var/lib/postgresql/17/main.pre-restore
sudo install -d -o postgres -g postgres -m 0700 /var/lib/postgresql/17/main
sudo -u postgres pgbackrest --stanza=main --type=time \
  --target='2026-12-17 12:30:00+00' --target-action=pause restore
# Ensure external PostgreSQL config points at restored PGDATA; review recovery/archive settings.
sudo systemctl start postgresql@17-main
```

```sql
SELECT pg_is_in_recovery(),pg_last_xact_replay_timestamp(),pg_get_wal_replay_pause_state();
SELECT count(*) FROM app.accounts;
```

If paused at the correct target and approved to make the isolated server writable, run `SELECT pg_wal_replay_resume();` and verify recovery completes. If wrong, stop and restore again to a corrected target. Confirm application invariants, roles, extensions and database checks. Record elapsed restore time and last recovered business transaction. Never route production traffic until the recovery decision is authorized. See pgBackRest guide for repository setup and recovery options.

## 10. Physical streaming replication lab

Physical replication sends WAL records and reproduces the whole cluster, including DDL and roles. A hot standby serves read-only queries. Keep the same major PostgreSQL version and compatible platform; align minor releases and extension binaries. Async replication is the default. Synchronous replication trades write latency/availability for stronger commit guarantees.

```mermaid
flowchart LR
 A[Application writes] --> P[Primary pg1]
 P -->|WAL stream| S[Standby pg2]
 P -->|Archive| B[Backup repository]
 R[Read clients] --> S
```

### Primary setup

Use chapter 5 settings, TLS and replication HBA rule. On pg1:
```sql
CREATE ROLE replicator WITH LOGIN REPLICATION;
\password replicator
SELECT pg_create_physical_replication_slot('pg2_slot');
```

Optional slot cap: `max_slot_wal_keep_size = 10GB` (choose based on measured WAL generation and recovery window). A cap may invalidate a lagging slot, requiring reinitialization; without a cap, a stalled replica may fill disk. Monitor slots.

On pg2 configure a protected `/var/lib/postgresql/.pgpass` owned by postgres (0600):
```text
pg1.lab.example:5432:replication:replicator:REPLACE_WITH_SECRET
```
Use DNS or hosts resolution for pg1.lab.example and a matching TLS certificate. Make the CA accessible to postgres. On pg2 only:
```bash
sudo systemctl stop postgresql@17-main
# Preserve existing standby data; choose a unique backup path.
sudo mv /var/lib/postgresql/17/main /var/lib/postgresql/17/main.before-replication
sudo install -d -o postgres -g postgres -m 0700 /var/lib/postgresql/17/main
sudo -u postgres pg_basebackup \
 -d 'host=pg1.lab.example port=5432 user=replicator application_name=pg2 sslmode=verify-full sslrootcert=/var/lib/postgresql/root.crt passfile=/var/lib/postgresql/.pgpass' \
 -D /var/lib/postgresql/17/main -Fp -X stream -R -S pg2_slot -P
# Review pg2 external config, particularly listen_addresses, ports, SSL, archive settings.
sudo systemctl start postgresql@17-main
```

`-R` creates standby.signal and writes connection/slot settings in postgresql.auto.conf. Use pg2's own IP for listen_addresses. On pg1:
```sql
SELECT application_name,client_addr,state,sync_state,
 pg_wal_lsn_diff(pg_current_wal_lsn(),replay_lsn) AS replay_lag_bytes,
 write_lag,flush_lag,replay_lag FROM pg_stat_replication;
SELECT slot_name,active,restart_lsn,wal_status,safe_wal_size FROM pg_replication_slots;
```

On pg2:
```sql
SELECT pg_is_in_recovery(),pg_last_wal_receive_lsn(),pg_last_wal_replay_lsn();
SELECT status,sender_host,latest_end_lsn FROM pg_stat_wal_receiver;
SELECT * FROM pg_stat_database_conflicts;
```

Create a test row on pg1 and query on pg2. `pg_is_in_recovery()` must be true on pg2; writes there should fail. LSN byte gaps measure backlog; replay timestamp age can grow when primary is idle, so it is not a standalone lag alert.

### Synchronous replication

On primary (reload):
```ini
synchronous_standby_names = 'FIRST 1 (pg2)'
synchronous_commit = on
```

`on` waits for required synchronous standby WAL flush; `remote_apply` waits for replay; `remote_write` waits for remote OS write, weaker against OS failure. `ANY 1 (pg2, pg3)` is a quorum option. When no eligible synchronous standby remains, relevant commits can wait indefinitely. Test failure behavior and document policy. Synchronous replication reduces some loss scenarios, but cannot promise zero loss for all disasters.

### Compression choices

`wal_compression` reduces full-page image size in WAL; it is not generic streaming compression. `pg_basebackup -Ft --compress=server-gzip:3` can compress the base backup transfer (WAL streaming is separate); use an empty destination and extract tar archives appropriately before restoring. pgBackRest compresses backup/archive storage and can support compressed repository transfers. For continuous native streaming, benchmark before introducing transport compression; consider CPU, latency, TLS and network constraints.

### Manual failover drill

1. Simulate pg1 failure in an isolated lab. Fence old primary (prevent clients and it from accepting writes); verify fencing independently. A network partition is not proof it is down.
2. Assess candidate replay state and potential loss. Promote pg2 only after authorization:
```bash
sudo pg_ctlcluster 17 main promote
```
```sql
SELECT pg_is_in_recovery(); -- false on promoted pg2
```
3. Move the write endpoint, reconnect apps and verify a committed write. Measure RTO and data loss.
4. Never restart old pg1 as a writable primary. Rebuild it from a new base backup or use pg_rewind with appropriate prerequisites (data checksums or wal_log_hints enabled before divergence, required WAL, compatible cluster, stopped target). Reconfigure standby credentials and slots for new topology. Retain evidence and backups; rewind modifies the target data directory.

## 11. Logical replication

Logical replication publishes selected table changes rather than physical pages. Useful for selective data distribution and major-version migration; it does not automatically replicate all DDL, sequences or every object. Subscriber schema must be compatible. Conflicting local writes can stop apply.

Set `wal_level=logical` on publisher (restart), size slots/senders and logical workers, configure database-specific HBA for replication user (not the physical `replication` keyword). Grant LOGIN, REPLICATION and SELECT on published tables for initial copy.

Publisher:
```sql
CREATE PUBLICATION accounts_pub FOR TABLE app.accounts;
```
Subscriber: create matching schema/table and constraints first, with no conflicting data, then as appropriately privileged administrator:
```sql
CREATE SUBSCRIPTION accounts_sub CONNECTION
 'host=pg1.lab.example dbname=lab user=logical_rep sslmode=verify-full sslrootcert=/path/to/ca.crt passfile=/path/to/protected/pgpass'
 PUBLICATION accounts_pub;
SELECT * FROM pg_stat_subscription;
```

Ensure subscriber worker can read credential files and verify certificates. UPDATE/DELETE need a replica identity (usually primary key). Monitor retained WAL on publisher; plan subscriber sequence synchronization and write cutover. Do not treat logical replication as transparent multi-primary HA.

## 12. High availability and clustering

PostgreSQL provides replication and promotion, but not a complete automatic HA orchestrator. Patroni coordinates leader election and PostgreSQL lifecycle using a distributed configuration store (DCS), commonly etcd. HAProxy routes to the current primary; PgBouncer pools client connections. A Kubernetes operator such as CloudNativePG provides Kubernetes-native lifecycle management.

```mermaid
flowchart TD
 APP[Applications] --> LB[Redundant HAProxy / service endpoint]
 LB --> POOL[Optional PgBouncer]
 POOL --> P[Patroni + PostgreSQL primary]
 P --> S1[Patroni + standby 1]
 P --> S2[Patroni + standby 2]
 P -. leader lease .-> D[3-member etcd quorum]
 S1 -.-> D
 S2 -.-> D
 P --> B[Independent backup repository]
```

Three etcd members tolerate loss of one member; quorum is two. Place members in independent failure domains and secure peer/client communication with TLS. A single load balancer is a SPOF; use redundant endpoints appropriate to your network. Patroni's lease and optional watchdog/fencing reduce split-brain risk; test partitions and DCS outages explicitly.

### Patroni configuration anatomy (design example, not a complete deployment)

Install compatible Patroni, PostgreSQL, etcd and dependencies using their official guides. Each member has a unique name and IP; secure REST API, etcd, PostgreSQL and replication connections. Patroni must own lifecycle, not an independently enabled PostgreSQL systemd instance. Bootstrap only fresh data directories; migrating an existing cluster requires a separate procedure.

```yaml
scope: pg-ha
name: pg1
restapi:
  listen: 10.50.0.11:8008
  connect_address: 10.50.0.11:8008
etcd3:
  hosts: 10.50.0.11:2379,10.50.0.12:2379,10.50.0.13:2379
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        wal_log_hints: 'on'
        max_wal_senders: 10
        max_replication_slots: 10
  initdb:
    - encoding: UTF8
    - data-checksums
postgresql:
  listen: 10.50.0.11:5432
  connect_address: 10.50.0.11:5432
  data_dir: /var/lib/postgresql/patroni
  bin_dir: /usr/lib/postgresql/17/bin
  authentication:
    superuser:
      username: postgres
      password: REPLACE_USING_SECRET_MANAGEMENT
    replication:
      username: replicator
      password: REPLACE_USING_SECRET_MANAGEMENT
```

This excerpt omits required environment-specific TLS, HBA, DCS authentication, systemd, permissions and watchdog settings. Do not deploy as-is. Bootstrap DCS values apply at initialization; subsequent cluster-wide changes use `patronictl edit-config`. `maximum_lag_on_failover` is a candidate eligibility threshold, not a strict RPO guarantee.

```bash
patronictl -c /etc/patroni/config.yml list
patronictl -c /etc/patroni/config.yml show-config
patronictl -c /etc/patroni/config.yml switchover # planned, interactive
```

Switchover = planned leadership change; failover = unplanned recovery. Reinitialize a failed replica only after confirming target and backups; it replaces data.

### HAProxy routing excerpt

```haproxy
listen postgres_write
    bind 10.50.0.20:5432
    mode tcp
    option httpchk GET /primary
    http-check expect status 200
    default-server inter 2s fall 3 rise 2
    server pg1 10.50.0.11:5432 check port 8008
    server pg2 10.50.0.12:5432 check port 8008
    server pg3 10.50.0.13:5432 check port 8008
```

Place HAProxy on a dedicated node or redundant pair; protect health endpoints and validate `haproxy -c -f /etc/haproxy/haproxy.cfg`. This is a fragment requiring global/default timeout settings and appropriate TLS/network policy. Use Patroni replica health endpoints with lag thresholds for optional read routing. Reads may be stale; route read-after-write to primary unless application handles consistency.

### PgBouncer

PostgreSQL backend processes are expensive. PgBouncer multiplexes client connections onto fewer server connections.

| Mode | Server connection allocated until | Trade-off |
|---|---|---|
| Session | Client disconnect | Best compatibility, least multiplexing |
| Transaction | Transaction ends | Efficient, session state restrictions |
| Statement | Statement ends | Multi-statement transactions unsupported |

Example config fragment (assumes local proxy and correctly configured TLS/authentication):
```ini
[databases]
lab = host=10.50.0.20 port=5432 dbname=lab
[pgbouncer]
listen_addr = 127.0.0.1
listen_port = 6432
pool_mode = transaction
max_client_conn = 500
default_pool_size = 20
reserve_pool_size = 5
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
```

Configure protected SCRAM credentials and ensure backend authentication works; pool size is per database/user pool, not a global limit. Add TLS verification for remote backend connections and appropriate client TLS. Transaction pooling affects session SET, temp tables, advisory locks, LISTEN and prepared statement behavior; verify client/driver compatibility. Protocol-level prepared statement support depends on PgBouncer version/configuration. Monitor `SHOW POOLS`, `SHOW STATS`, client waiting and server connections through the administrative console.

## 13. Monitoring and observability

Monitor the service from the client perspective as well as database and Linux internals. A running process is not a healthy database. Use a synthetic read/write check against a dedicated health table, with a bounded timeout and cleanup, to verify the write endpoint. A replica check should verify recovery mode and data freshness.

### SQL diagnostics cheat sheet

```sql
-- Connections by state
SELECT state,count(*) FROM pg_stat_activity GROUP BY state;
-- Database workload counters
SELECT datname,numbackends,xact_commit,xact_rollback,blks_read,blks_hit,
 temp_files,temp_bytes,deadlocks FROM pg_stat_database;
-- Largest user tables, including indexes
SELECT schemaname,relname,pg_size_pretty(pg_total_relation_size(relid)) AS size
FROM pg_stat_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 20;
-- Long transactions (exclude monitoring session)
SELECT pid,usename,state,now()-xact_start AS age,wait_event,left(query,120)
FROM pg_stat_activity WHERE xact_start IS NOT NULL AND pid<>pg_backend_pid()
ORDER BY xact_start;
-- PostgreSQL 17 I/O statistics; interpret deltas by backend and context
SELECT * FROM pg_stat_io;
-- Vacuum progress
SELECT * FROM pg_stat_progress_vacuum;
-- Backup/archive status and WAL backlog
SELECT * FROM pg_stat_archiver;
SELECT slot_name,active,restart_lsn,wal_status FROM pg_replication_slots;
```

Cache hit ratio computed from blks_hit/(blks_hit+blks_read) measures PostgreSQL buffer hits, not total physical disk reads (the OS cache may satisfy reads). Do not optimize blindly for 99%. Statistics reset on some events and are cumulative; use rates/deltas.

### Prometheus exporter lab

Create a monitoring role on each independent instance (physical replication propagates roles):
```sql
CREATE ROLE postgres_exporter LOGIN;
\password postgres_exporter
GRANT pg_monitor TO postgres_exporter;
GRANT CONNECT ON DATABASE postgres TO postgres_exporter;
```

For a local exporter, ensure loopback authentication is allowed. Download a compatible pinned postgres_exporter release from the official project and install its binary in `/usr/local/bin/postgres_exporter`. Create a dedicated unprivileged Linux account and protected environment file (root-owned, 0600; systemd reads it):

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin postgres-exporter
sudo install -m 0600 /dev/null /etc/postgres-exporter.env
sudoedit /etc/postgres-exporter.env
```

Example environment file; URL-encode special password characters. For production prefer supported secret-file mechanisms and TLS where applicable.
```ini
DATA_SOURCE_NAME=postgresql://postgres_exporter:REPLACE_ME@127.0.0.1:5432/postgres?sslmode=disable
```

`sslmode=disable` is restricted here to a local loopback lab connection; remote exporter connections should verify TLS certificates. Example `/etc/systemd/system/postgres-exporter.service` on pg1:
```ini
[Unit]
Description=PostgreSQL Prometheus exporter
After=network-online.target postgresql@17-main.service
Wants=network-online.target
[Service]
User=postgres-exporter
EnvironmentFile=/etc/postgres-exporter.env
ExecStart=/usr/local/bin/postgres_exporter --web.listen-address=10.50.0.11:9187
Restart=on-failure
RestartSec=5s
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now postgres-exporter
curl -fsS http://10.50.0.11:9187/metrics | grep '^pg_up'
```

Restrict exporter access to Prometheus only. Repeat on pg2/pg3 with their own addresses. Install node_exporter on DB hosts and collect disk, CPU, memory and network metrics. Prometheus config fragment:
```yaml
scrape_configs:
  - job_name: postgres
    scrape_interval: 15s
    static_configs:
      - targets: ['10.50.0.11:9187','10.50.0.12:9187']
  - job_name: postgres-node
    static_configs:
      - targets: ['10.50.0.11:9100','10.50.0.12:9100']
```

Verify with `promtool check config /etc/prometheus/prometheus.yml` before reloading. Add Grafana panels for:

| Dashboard panel | What it reveals |
|---|---|
| Availability, synthetic query latency | Client-visible health |
| TPS, rollback rate, deadlocks | Workload and transaction problems |
| Active/idle connections, pool wait | Saturation and contention |
| Query p95/p99 from application | User-visible latency |
| WAL bytes/sec, checkpoint rate | Write pressure |
| Replication byte lag, streaming state | HA degradation |
| Oldest transaction, XID age, dead tuples | Vacuum risks |
| Disk free bytes, time to full, I/O latency | Storage exhaustion or saturation |
| Last successful backup, archive failures | Recoverability |

### PromQL and Alertmanager

Examples use commonly exposed metrics; inspect `/metrics` and your exporter version/labels before deploying. Counters need `rate()` or `increase()`, gauges generally do not.
```promql
up{job="postgres"}
pg_up{job="postgres"}
sum by(instance)(rate(pg_stat_database_xact_commit{job="postgres"}[5m]))
sum by(instance)(rate(pg_stat_database_deadlocks{job="postgres"}[5m]))
100 * node_filesystem_avail_bytes{job="postgres-node",fstype!~"tmpfs|overlay|squashfs"}
 / node_filesystem_size_bytes{job="postgres-node",fstype!~"tmpfs|overlay|squashfs"}
```

Example Prometheus rule file (merge with your rule_files and validate via promtool):
```yaml
groups:
  - name: postgres-availability
    rules:
      - alert: PostgreSQLExporterUnreachable
        expr: up{job="postgres"} == 0
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: 'PostgreSQL exporter unreachable on {{ $labels.instance }}'
      - alert: PostgreSQLDatabaseUnreachable
        expr: pg_up{job="postgres"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: 'Exporter cannot connect to PostgreSQL on {{ $labels.instance }}'
      - alert: PostgreSQLDiskLow
        expr: |
          100 * node_filesystem_avail_bytes{job="postgres-node",mountpoint="/var/lib/postgresql"}
          / node_filesystem_size_bytes{job="postgres-node",mountpoint="/var/lib/postgresql"} < 15
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: 'PostgreSQL data filesystem below 15% available'
```

The filesystem rule assumes a dedicated mount at `/var/lib/postgresql`; adjust to the actual data/WAL/backup mounts or it will silently match nothing. Use target inventory/absent checks to detect removed targets. Alert on missing replicas, stalled archive, slot retention, sustained connection saturation, XID age approaching configured freeze limits, and backups older than policy. Use explicit custom metrics for backup timestamp and expected replica count where necessary. Avoid alerting solely on historical counters or idle replay timestamp. Route urgent, actionable alerts to on-call via Alertmanager (e.g., Mattermost/Telegram); include affected instance, severity, dashboard and runbook links. Test notifications and resolution.

### SLO design

Example targets (choose with stakeholders): 99.9% successful eligible database operations over 30 days; p99 transaction latency under 100 ms for a defined workload; RPO <= 5 minutes and RTO <= 15 minutes for a specified failure class. Define which errors count, measurement point, and planned maintenance policy. Monitor error-budget burn across short and long windows. Measure recovery objectives with actual drills, not only replication status.

## 14. Operations runbooks

### A. Cannot connect

1. Confirm scope: one app, primary, replica, or all clients? Inspect DNS, route, firewall and load balancer.
2. `pg_isready -h HOST -p 5432` and `psql` using the same role/database/TLS mode as app (without exposing passwords).
3. `systemctl status postgresql@17-main`, `ss -lntp`, logs and disk usage.
4. Distinguish connection refused, timeout, authentication failure, no HBA entry, TLS mismatch and too many clients. Fix cause; do not weaken authentication as a shortcut.
5. Verify application transaction and monitor recovery.

### B. Slow database / high CPU / high I/O

1. Check recent releases, traffic, TPS, latency, CPU saturation, iowait and disk latency.
2. Inspect `pg_stat_activity`, wait events, `pg_blocking_pids`, top SQL from pg_stat_statements and connection pool wait.
3. Compare plans/statistics, check temporary file growth, checkpoints, vacuum and index changes. CPU-heavy queries often have no wait event; an I/O wait needs storage investigation, not always more RAM.
4. Apply reversible mitigation: throttle workload, cancel approved queries, fix specific plan/index, tune pool. Preserve evidence. Avoid blanket restart or global work_mem increase.

### C. WAL directory growing / disk full

```sql
SELECT slot_name,active,restart_lsn,wal_status,
 pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(),restart_lsn)::bigint) AS retained
FROM pg_replication_slots WHERE restart_lsn IS NOT NULL;
SELECT * FROM pg_stat_archiver;
SELECT application_name,state,replay_lsn FROM pg_stat_replication;
```

Run on primary. Check filesystem usage and archive destination. Common causes: inactive slots, archive command failing, heavy writes and checkpoint configuration. Restore archive/replication health; expand disk or reduce incoming writes as needed. Dropping a slot may force replica rebuild or lose logical consumer changes; only do it with documented approval. Never remove pg_wal files manually or casually run pg_resetwal.

### D. Replication lag

Differentiate WAL generation vs send, receive/flush, and replay positions. Network lag may be bandwidth or packet loss; replay lag may be disk/CPU or standby query conflicts. Check slot health, standby logs and `pg_stat_database_conflicts`. `hot_standby_feedback=on` can reduce canceled standby queries but increase primary bloat. Evaluate read consistency and remove stale replicas from read traffic when needed.

### E. Primary failure

Identify current leader and DCS quorum; fence former leader before unmanaged promotion. Check lag and RPO, promote via orchestration, verify endpoint routing and app retry behavior. Restore redundancy with rebuilt/rewound replica. Verify backup archiving on new primary and document timeline, loss, RTO and cause. Never manually promote a Patroni member behind the orchestrator's back.

### F. Accidental DELETE or corrupt migration

Stop further damaging writes when appropriate, preserve WAL/backup chain, determine incident timestamp, restore an isolated PITR clone. Verify missing rows and application invariants. Decide between selective data repair and full recovery (which may discard valid writes after the target). Obtain approval and reconcile changes. Do not restore directly over the sole production copy.

### G. Connection exhaustion

Inspect connection count by role/state and PgBouncer pool wait. Reduce unnecessary clients, detect connection leaks, enforce timeouts and sane pool sizes. Use reserved admin connectivity; in PostgreSQL 17 `reserved_connections` plus `pg_use_reserved_connections` can reserve access for designated roles, and superuser_reserved_connections covers superusers. Raising max_connections requires restart and increases resource pressure. Keep a protected emergency access path.

## 15. Upgrades and maintenance

Minor release (17.x -> newer 17.x): normally binary/package update with restart, same data format; follow release notes, extension compatibility and replication rollout plan. Major release (17 -> 18): requires data migration; cannot simply start a new major binary against old PGDATA.

| Method | Strength | Trade-off |
|---|---|---|
| pg_upgrade | Fast major upgrade | Downtime, binary/extension compatibility, rebuild/upgrade replicas |
| Logical dump/restore | Clean and straightforward | Time and storage for large DBs |
| Logical replication | Reduced cutover downtime | DDL, sequences, unsupported objects, dual topology complexity |

Before upgrade: inventory extensions, collations, database sizes and roles; run verified backup and restore rehearsal; read release notes; run `pg_upgrade --check` if using that method. Test application and drivers against new version. Prepare explicit rollback plan, especially for pg_upgrade link mode and writes after cutover. Never assume rollback is a simple package downgrade. Re-analyze, verify backups and monitoring, and test failover after upgrade.

Routine operations: daily backup freshness and replication checks; weekly capacity review and failed job checks; monthly restore rehearsal and security patch review; periodic failover and disaster-recovery exercises. Automate configuration, package inventory and checks with Ansible or your preferred tooling. Keep secrets external and changes auditable.

## 16. Containers and Kubernetes

PostgreSQL is stateful: a container image is disposable but PGDATA is not. Use persistent volumes with appropriate fsync semantics, access permissions and backup policies. Pin image versions; do not use `latest` for production. In the PostgreSQL 17 official Docker image, persist `/var/lib/postgresql/data` unless you intentionally override PGDATA. Initialization scripts and POSTGRES_* bootstrap variables only apply to a new empty data directory. Changing POSTGRES_PASSWORD does not rotate existing DB credentials.

A Kubernetes StatefulSet gives stable identity and PVCs, not database-aware replication, safe failover or backup. Prefer a well-understood operator for HA, for example CloudNativePG. Learn these concepts:
- Separate read/write and read-only Services, operator-managed failover, anti-affinity and topology spread.
- StorageClass latency/IOPS, PVC lifecycle, volume expansion, zone constraints, node eviction and attach/detach delays.
- Pod resource requests/limits; avoid OOM, excessive CPU throttling and memory settings larger than container limits.
- Backup to independent object storage, WAL archiving, restore into a new cluster, certificate rotation.
- Operator status and events, database monitoring, upgrade procedures, and disruption policy. A PodDisruptionBudget does not prevent every outage.

Use kind for learning operator resources and lifecycle only; a single-node kind cluster cannot demonstrate real independent failure domains or storage durability. Do not delete PVCs to troubleshoot a database. Follow operator documentation for version-specific resource manifests and backup plugins.

## 17. Capacity planning and production readiness

Measure data growth, index growth, peak WAL generation, concurrent active sessions, CPU utilization, memory and I/O latency. Size for peak workload plus failover, maintenance and restore overhead. Example: 20 GiB WAL/day means 140 GiB for seven days before compression, retention variations and base backups; provision headroom and monitor actual growth. A 500 GiB physical restore at sustained 100 MiB/s takes roughly 85 minutes just to transfer bytes; recovery replay and validation add time. RTO must be physically plausible.

Checklist:
- [ ] Supported PostgreSQL major version and current approved minor version; extension inventory.
- [ ] Private network, TLS, least privilege, protected credentials and configuration history.
- [ ] Measured memory and connection sizing, documented storage and WAL headroom.
- [ ] Tested independent backups and point-in-time recovery; documented RPO/RTO.
- [ ] HA failure domains, quorum, fencing, stable endpoint and failover rehearsal.
- [ ] Application retry/idempotency behavior after connection interruption or unknown commit outcome.
- [ ] Monitoring, actionable alerts, logs and on-call runbooks.
- [ ] Patch, schema migration, restore and upgrade procedures with rollback plans.
- [ ] Capacity and disaster exercises documented with evidence.

## 18. Capstone: build an operational PostgreSQL platform

Use the lab VMs, then rebuild using automation. Do not start with HA tooling until you can explain and operate standalone PostgreSQL and manual replication.

| Milestone | Acceptance test |
|---|---|
| Standalone | Create lab DB and role; app connects with restricted grants and TLS |
| Tuning | Run pgbench baseline, compare plans before/after index, document one measured config change |
| Backup | Restore logical dump to new DB and verify row counts/invariants |
| PITR | Recover a deleted row on isolated VM to pre-delete timestamp |
| Replication | Prove changes reach standby, observe backlog while disconnected, recover streaming |
| Failover | Fence old primary, promote standby, write via updated endpoint, rebuild old primary |
| HA | Deploy Patroni with three DCS members using official setup guide; test primary loss and DCS member loss |
| Observability | Prometheus/Grafana; intentionally break exporter and test notification; alert on lag and stale backups |
| Pooling | Compare client concurrency with and without PgBouncer; verify transaction compatibility |
| Automation | Ansible roles for packages, config, credentials integration, exporters and backups; idempotency test |

Failure injection only in disposable labs: stop a standby, block its replication traffic temporarily, stop an exporter, create a blocked transaction, simulate archive failure with a reversible configuration change, run failover drill. Monitor disk headroom throughout; do not intentionally fill production disks. Record observed metrics, timestamps, mitigations and recovery results.

### Knowledge check

1. Why can an asynchronous standby lose an acknowledged commit? (WAL may not reach durable standby storage.)
2. Why is replication not a backup? (Changes and accidental deletions replicate.)
3. Why does work_mem multiply memory use? (Per operation/worker, across sessions.)
4. Why can pg_wal exceed max_wal_size? (Archive/slot retention and checkpoint behavior; soft limit.)
5. Why can a long transaction cause bloat? (Old snapshots prevent tuple cleanup.)
6. What is split brain? (More than one server accepts writes as leader; fencing/quorum are needed.)
7. What is the distinction between RPO and RTO? (Loss tolerance versus time to recover service.)
8. Does a successful backup job establish recoverability? (No; verify actual restore and data.)
9. Does Kubernetes StatefulSet provide PostgreSQL HA? (No; database-aware replication and coordination are separate.)
10. Why can a read replica return stale results? (WAL may not yet be replayed.)

## 19. Reference documentation

Use version-specific documentation, not arbitrary configuration copied from the internet. The PostgreSQL examples target major version 17; third-party tools have independent release cycles. Consult their release-specific guides before deployment.

- [PostgreSQL 17 documentation](https://www.postgresql.org/docs/17/)
- [Server configuration](https://www.postgresql.org/docs/17/runtime-config.html)
- [WAL configuration](https://www.postgresql.org/docs/17/runtime-config-wal.html)
- [Client authentication](https://www.postgresql.org/docs/17/client-authentication.html)
- [Routine vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- [Backup and restore](https://www.postgresql.org/docs/17/backup.html)
- [High availability and replication](https://www.postgresql.org/docs/17/high-availability.html)
- [pg_basebackup](https://www.postgresql.org/docs/17/app-pgbasebackup.html)
- [Replication settings](https://www.postgresql.org/docs/17/runtime-config-replication.html)
- [Monitoring statistics](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [pg_rewind](https://www.postgresql.org/docs/17/app-pgrewind.html)
- [pgBackRest](https://pgbackrest.org/user-guide.html)
- [Patroni](https://patroni.readthedocs.io/)
- [PgBouncer](https://www.pgbouncer.org/config.html)
- [postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
- [CloudNativePG](https://cloudnative-pg.io/documentation/)

**Scope and limitations:** This is a learning handbook, not a validated deployment bundle. PostgreSQL 17, Debian/Ubuntu, illustrative private addresses and an 8 GiB example were selected as teaching defaults. HA configuration snippets omit environment-specific provisioning and security. No commands were run on your hosts; validate version compatibility, paths, permissions, TLS, backup repository access and monitoring metric names in a disposable lab before adapting them to production.
