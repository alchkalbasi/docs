# PostgreSQL 16 administration, volume 2

**Inside a busy database · A concept-first handbook for DBAs and SREs**

A customer buys the last item in stock. The checkout succeeds. The order history looks empty. Meanwhile, the DBA sees rising disk use and a green replication dashboard.

Could the order be safe? Yes. Could the checkout be wrong? Also yes. To find out, you need to know **which machine answered, which version of the row it could see, and what the successful commit promised**.

This is the next step after the introductory handbook. You can work through the entire book without a terminal. All measurements are invented teaching examples. Configuration values belong to the examples. They are not a production template.

## Reading map

| Lesson | Question to be able to answer |
|---|---|
| [1. The checkout](#1-the-checkout) | Where does one request spend its time? |
| [2. Physical storage](#2-physical-storage) | Why can one small change touch so many pages? |
| [3. Visibility](#3-visibility) | Which version can each reader see? |
| [4. Concurrency](#4-concurrency) | How can two successful transactions break a rule? |
| [5. Cleanup](#5-cleanup) | Is vacuum late, slow, or unable to remove rows? |
| [6. Durability](#6-durability) | What exactly survives a crash? |
| [7. Configuration](#7-configuration) | Which setting is actually in force? |
| [8. Capacity](#8-capacity) | Where did the memory and connections go? |
| [9. Planning](#9-planning) | How does an innocent estimate become a slow query? |
| [10. Index design](#10-index-design) | Which work can an index eliminate? |
| [11. Replication](#11-replication) | Where is the missing order? |
| [12. Recovery](#12-recovery) | Can we recover the right data in time? |
| [13. Access and change](#13-access-and-change) | How do we keep routine changes from interrupting service? |
| [14. Diagnosis](#14-diagnosis) | What evidence would change our minds? |
| [15. Final exercise](#15-final-exercise) | Can you defend a decision under pressure? |
| [Reference](#reference) | Where can I check a term or setting? |

Read one chapter at a time. Stop at each **Predict** question and answer before reading on. If you can explain what evidence would prove you wrong, move ahead.

## 1. The checkout

### Follow the request across boundaries

Our shop has one primary server on VM A and one physical standby on VM B. The application uses a connection pool. A pool lets many requests take turns using fewer database connections. The primary accepts changes. The standby replays them and can serve reads during recovery if hot standby is enabled.

A **PostgreSQL cluster** here means the databases managed by one running PostgreSQL installation with one data directory. One VM can host several such clusters. A primary and its physical standby each run their own server processes.

1. The application asks the pool for a connection. If every connection is busy, the request waits. PostgreSQL may have no record of this delay.
2. A PostgreSQL **backend** is the server process handling a database connection. It already exists if the pool reuses a connection. One ordinary backend handles one statement at a time. Some statements recruit parallel workers.
3. The parser recognizes the SQL structure. Analysis resolves names and types. The rewriter can expand a view into its underlying query. The planner compares ways to do the work.
4. The executor follows the chosen plan. It requests pages, checks row visibility, evaluates conditions and acquires locks. It may spend most of its time waiting.
5. The transaction commits. Depending on configuration, the backend may wait for local storage and a standby. The application receives a result and releases the connection.
6. A separate request loads order history. It can reach a different backend, a different snapshot or a different machine.

A **transaction** groups operations into one decision to commit or roll back. Checkout should reserve stock and create the order together. If order creation fails, the transaction must undo the reservation too. A payment API outside PostgreSQL does not automatically roll back. Applications must handle that boundary separately.

### Who owns each job?

| Process | Job | What you might notice |
|---|---|---|
| Main server process, often called postmaster | Accepts connections and supervises child processes | A connection storm creates process startup work |
| Client backend | Runs SQL, changes pages, produces WAL and can flush it | One session waits on another or on storage |
| Background writer | Writes selected dirty buffers so reusable buffers are available | Backends may do more writes themselves if clean buffers run short |
| Checkpointer | Coordinates a durable recovery point | Write traffic may rise around checkpoints |
| WAL writer | Periodically writes and flushes log data | Ordinary synchronous commits can also flush WAL themselves |
| Autovacuum launcher and workers | Schedule and perform cleanup and statistics maintenance | A busy table accumulates old versions or has stale estimates |
| Archiver | Copies completed WAL segments to the archive when configured | Failed archiving can fill local storage |
| WAL sender and receiver | Transport WAL between servers | Receive position falls behind |
| Startup process on a recovering server | Applies WAL during recovery | Received changes can remain invisible while replay falls behind |

**Predict.** The API takes 910 ms. The pool records 780 ms waiting for a connection. The database work takes 95 ms. How much could a perfect query optimization save on this one request if all other timings stayed fixed?

**Answer.** At most 95 ms. Another 35 ms lies outside those two measurements. Across many requests a faster query might also free connections earlier, so the queue could shrink. Measure both effects separately.

## 2. Physical storage

### From a business object to bytes

An order is a business concept. Its physical representation may involve a row in `orders`, several rows in `order_items`, entries in multiple indexes and a large JSON document stored separately.

Inside one database, a **schema** is a namespace. A **relation** is a PostgreSQL object such as a table or index. Ordinary tables store rows in a **heap**, a collection of pages with no guaranteed business ordering. An index is a separate structure. A tablespace chooses a storage location for supported objects. Tablespaces still share the cluster's transaction and recovery machinery.

A page is normally 8 KiB. Reading one tiny row may require bringing the entire page into memory. Reading 100 adjacent rows can be cheaper than reading 20 scattered ones.

| Within a heap page | Why it exists |
|---|---|
| Header | Tracks page state, including the WAL position of relevant changes |
| Item pointers | Small numbered slots that locate individual row versions |
| Free space | Room for inserts and new versions |
| Tuple data | Row versions with headers, null information when needed, and column values |

A **tuple** here means one stored row version. A physical address such as `(42,7)` means page 42, slot 7. PostgreSQL exposes it as `ctid`. The slot can keep pointing to a tuple when PostgreSQL rearranges bytes within the page. A new version can have a different address, and addresses can be reused. Use the order ID as the lasting identity.

### Three helpers that explain surprising behavior

- **Free space map, FSM.** Where might a new tuple fit? This approximate map saves a search through the entire table. It says nothing about who can see existing rows.
- **Visibility map, VM.** Can PostgreSQL trust that every tuple on a page is visible to all relevant transactions? A separate bit records whether the page is fully frozen. Updates can clear these bits. Vacuum can set them after verifying the page.
- **TOAST.** A row cannot simply extend across ordinary heap pages. PostgreSQL can compress large variable-length values or move them to a related table in chunks. The main row then holds a pointer for an external value. Reading the order number may avoid fetching a large receipt. Returning the full receipt can require extra reads and decompression.

### Why changing one field can amplify writes

Imagine that order 71 is on page 42. We change `status` from pending to paid. PostgreSQL makes a new row version. Normally that can require new entries in multiple indexes because the physical address changes, even when some indexed keys stay the same.

A **heap-only tuple update**, or **HOT update**, can avoid that index work. In PostgreSQL 16, the new version must fit on the same heap page and the update must avoid changing columns used by ordinary non-summarizing indexes. This includes columns used in expressions, predicates and included payloads. Summarizing indexes such as BRIN are a special case and may still need maintenance.

An existing index entry can lead to the old slot and then along a short chain to the version the reader needs. Page pruning can shorten that chain when older versions become unnecessary.

**Predict.** HOT updates are rare. Would a table `fillfactor` of 80 fix it?

**Answer.** It depends on why they are rare.

| Evidence | Reasoning |
|---|---|
| Status changes constantly and a B-tree indexes status | Extra space cannot remove that index dependency |
| Only an unindexed field changes, and pages are full | Leaving roughly 20% space on newly packed pages may help |
| The table is almost entirely append-only | The extra pages may mainly increase scan and cache costs |

Changing fillfactor does not repack existing full pages. Compare the change in `n_tup_hot_upd` divided by the change in `n_tup_upd` during similar workloads. If there were no updates, the ratio has no meaning. Measure table size and read latency too.

## 3. Visibility

### Two readers, one order, two correct answers

**Multi-version concurrency control**, or MVCC, lets PostgreSQL keep more than one version so readers can see a consistent view while writers work. A **snapshot** describes which transaction effects a reader may see. PostgreSQL does not copy the whole database for each reader.

Suppose the original order is pending. Writer 520 marks it paid. In this simplified example the transaction IDs, or XIDs, look like this.

| Version | `xmin`, creator | `xmax`, here the updater | Value |
|---|---|---|---|
| Old | 480 | 520 | pending |
| New | 520 | unset | paid |

The old version records who tried to replace it. The new one records who created it. Real `xmax` can also describe row locks or a group of lockers. A nonzero value by itself does not prove a row is dead.

A snapshot knows a boundary for future transactions and which relevant transactions were still running. PostgreSQL also checks transaction outcomes. It can cache some outcomes in tuple headers as **hint bits**. A lower XID alone does not establish that a transaction committed first.

| Time | Writer | Reader with a stable earlier snapshot | Fresh ordinary read |
|---|---|---|---|
| 1 | No change yet | Sees pending | Sees pending |
| 2 | Has changed the row and can see its own change | Sees pending | Sees pending |
| 3 | Commits | Still sees pending | Sees paid |
| 4 | No further changes | Ends the transaction and sees paid in a fresh read | Sees paid |

If 520 aborts, its new version cannot become a committed order. The old version survives. PostgreSQL can leave the failed version for later cleanup. Rolling back a large write can therefore leave substantial maintenance work.

### When does the snapshot change?

| Isolation level | Ordinary read behavior | What still requires care |
|---|---|---|
| Read Committed, the default | Each statement takes a fresh snapshot | Two statements in one transaction can disagree |
| Repeatable Read | The first snapshot-taking statement establishes the transaction view | Different writers can violate a rule spanning multiple rows |
| Serializable | A successful set of transactions using this level must be explainable by a serial order | Applications must retry serialization failures |

PostgreSQL treats Read Uncommitted like Read Committed. Repeatable Read also prevents phantom reads in PostgreSQL. Repeating a search does not suddenly reveal newly committed matches from another session in that same snapshot.

**Predict.** At 10:00 a session begins Repeatable Read. At 10:01 the writer commits. At 10:02 the session performs its first query, with no earlier statement that acquired a snapshot. What does it see?

**Answer.** Paid, assuming the same primary and no later changes. Starting the transaction alone did not establish the snapshot. If it had already read another table at 10:00, it could still see pending.

### Why this matters to the DBA

A reader can cost almost no CPU while keeping old versions necessary. A long Repeatable Read transaction can hold a snapshot between statements. An idle Read Committed transaction may hold locks or an assigned XID even when it has no active snapshot. Check transaction age, `backend_xmin`, `backend_xid` and locks together. Session age alone is weak evidence.

## 4. Concurrency

### The last item in stock

Two checkouts read a quantity of one. Both decide they can buy. Both later write the literal value zero. If each also creates an order, the final quantity looks valid and two customers have bought one item.

A better design makes the decision inside the write. Here is the entire idea in one short statement.

```sql
UPDATE inventory
SET available = available - 1
WHERE product_id = 71 AND available > 0
RETURNING available;
```

Assume one row per product. At Read Committed the second writer waits if the first is still changing that row. If the first commits, PostgreSQL rechecks the condition against the updated version. Zero no longer qualifies. The second statement returns no row. The application must treat that as a failed reservation and avoid creating the order. Under stronger isolation the transaction might instead need a retry.

A check constraint requiring a nonnegative quantity is useful defense. It would not catch both customers writing zero. A unique request ID can prevent a network retry from creating a second order for the same request. Each mechanism protects a different rule.

### A harder case where different rows conflict logically

A support team needs at least one person on call. Ali and Sara both see two people on duty. Each transaction updates only its own row to leave. Under Repeatable Read both can commit because the writers changed different rows. Now nobody is on duty. This is **write skew**.

One solution is to lock a shared schedule row before checking the roster in a fresh Read Committed statement. All writers must follow the same rule. Another is to use Serializable for the participating transactions and retry a failed transaction from the beginning. PostgreSQL tracks read/write dependencies so it can reject a dangerous combination. Its predicate locks used for this tracking do not block writers like ordinary row locks.

### Waiting, deadlocks and queues

A row lock coordinates competing writers. Ordinary reads usually see the prior committed version. A table lock coordinates operations on the relation itself. Even a plain read takes an Access Share lock, which conflicts with Access Exclusive.

| Time | Session | What happens |
|---|---|---|
| 09:00 | A | Reads orders and leaves its transaction open |
| 09:01 | B | Requests Access Exclusive for a schema change and waits for A |
| 09:02 | C | Requests a plain read and queues behind B's conflicting request |
| 09:03 | Pool | More readers queue until the pool runs out of free connections |

A and C are compatible. B's place in the queue explains the outage. With the migration owner's agreement, canceling the waiting change and ensuring its transaction rolls back can let reads proceed while A is investigated. Canceling a statement in an already idle session will not end its transaction.

A **deadlock** is a cycle. A holds product 1 and wants product 2. B holds product 2 and wants product 1. PostgreSQL detects the cycle and aborts a participant. Acquiring resources in a consistent order makes this less likely.

**Predict.** Will lowering `deadlock_timeout` make an ordinary five-minute lock wait end sooner?

**Answer.** No. It changes when PostgreSQL checks for a cycle and also influences lock-wait logging. `lock_timeout` limits each lock acquisition wait. `statement_timeout` limits the statement as a whole. `idle_in_transaction_session_timeout` can terminate a session left inactive inside a transaction. Choose them for the workload and test how the client handles errors and reconnects. A client timeout can expire while the server is still working.

## 5. Cleanup

### When is a row really dead?

An old row can be invisible to you and still be required by another reader. Once it is safe to remove, PostgreSQL can reclaim its space. Page pruning can do some work locally. Vacuum coordinates wider cleanup, including index references, and maintains visibility information.

Think of a busy table as having three separate problems.

1. **Eligibility.** Are the old versions safe to remove yet?
2. **Scheduling.** Has the table qualified for attention, and is a worker free?
3. **Throughput.** Can maintenance finish enough work per hour to keep up?

Changing a setting for the wrong problem wastes time. Ten workers cannot remove a version that an old snapshot still needs.

### How often is often enough?

For ordinary update and delete activity in PostgreSQL 16, estimate the trigger as follows. The row count comes from an estimate, and activity counters are approximate.

**Vacuum threshold = base threshold + scale factor × estimated rows**

At the usual defaults, a 50 million row table needs more than 50 + 0.20 × 50,000,000 = **10,000,050** obsolete tuples to pass this trigger. At 2,000 new obsolete versions per second that is about **83 minutes** from zero. The same calculation with a table-specific factor of 0.02 gives 1,000,050 and about **8 minutes 20 seconds**.

That is eligibility time. The actual start also depends on scheduling and workers. A separate insert trigger can vacuum append-heavy tables. Freeze protection can force a run independently.

| PG16 control | What it changes | Common misunderstanding |
|---|---|---|
| `autovacuum_vacuum_threshold` and `autovacuum_vacuum_scale_factor` | Base and proportional trigger for obsolete versions | A smaller factor does not make an active scan faster |
| `autovacuum_vacuum_insert_threshold` and `autovacuum_vacuum_insert_scale_factor` | Insert-driven vacuum eligibility | Insert-only tables still need visibility and freeze work |
| `autovacuum_analyze_threshold` and `autovacuum_analyze_scale_factor` | Changed-row trigger for planner statistics | Analyze does not reclaim dead tuples |
| `autovacuum_naptime` | Scheduling interval for revisiting a database | It gives no completion deadline for a table |
| `autovacuum_max_workers` | Concurrent worker capacity across the cluster | More workers normally help different tables, and can compete for storage |
| `autovacuum_vacuum_cost_limit` and `autovacuum_vacuum_cost_delay` | How much estimated work workers perform before pausing and how long they pause | The shared cost budget can be divided among workers. Doubling workers may barely change total throughput |
| `autovacuum_work_mem` | Memory per worker, with −1 inheriting `maintenance_work_mem` | In PG16 the dead tuple ID collection is capped at 1 GiB even if the setting is larger |

A worker assigns estimated costs to page operations. After using its allowance, it can pause to leave capacity for foreground work. A higher limit or shorter delay can speed cleanup while increasing customer I/O latency. Test against both outcomes. Use table-specific storage parameters where supported for unusual tables.

### What gets smaller?

Normal vacuum makes space reusable inside a relation. It can sometimes release empty pages at the end. Empty pockets in the middle remain available for future writes. **Bloat** is excess space relative to what the workload reasonably needs. A table with reusable space that stays at a stable size may be perfectly healthy.

`VACUUM FULL` rewrites a table and requires an Access Exclusive lock and additional disk space. It can create substantial WAL. If next week's load will refill the space, the rewrite may buy very little. Measure heap, indexes and TOAST separately before choosing a remedy.

### Freezing and two aging clocks

Ordinary transaction IDs are 32-bit and eventually repeat. PostgreSQL uses circular ordering with a limited safe comparison range. **Freezing** marks sufficiently old committed creators so future readers can treat them as permanently old. It does not make a row immutable.

- `vacuum_freeze_min_age` controls how young a tuple can be for ordinary freezing. Earlier freezing can waste work on short-lived rows.
- `vacuum_freeze_table_age` helps decide when vacuum should scan more aggressively, including pages that are all-visible but still need freezing.
- `autovacuum_freeze_max_age` forces anti-wraparound maintenance even when normal autovacuum is disabled. PG16 normally starts this protection at 200 million XIDs. That is a maintenance threshold, not the wraparound point.
- `vacuum_failsafe_age` is a later emergency safeguard. Vacuum can skip nonessential work and stop cost delays to prioritize freezing. Investigate well before this stage.

Track `age(relfrozenxid)` per table and `age(datfrozenxid)` per database. Age counts consumed transaction IDs across the cluster, not elapsed days. At 1,000 XIDs per second, another 50 million XIDs take about 13.9 hours. Read-only transactions may consume no permanent XID. Use observed age growth.

Multiple transactions can share row locks. PostgreSQL can represent such groups with **MultiXact IDs**. They have their own age and storage pressure. Inspect `mxid_age(relminmxid)` too, especially on workloads with many concurrent foreign-key checks.

**Predict.** Vacuum finishes every ten minutes. Logs report millions of versions still needed. What comes first?

**Answer.** Inspect old snapshots, long transactions, prepared transactions, replication slot horizons and standby feedback. Check which horizon actually applies. A slot retaining WAL through `restart_lsn` is not automatically holding heap tuples. Look separately at `xmin` and `catalog_xmin`. After the obstruction clears, verify that subsequent vacuum removes versions and growth stabilizes.

## 6. Durability

### A page and a log have different schedules

A backend modifies a page in shared memory. The modified copy is **dirty**, meaning the persisted copy may be older. For a normal logged change it also makes a write-ahead log record. WAL describes physical changes and transaction events. It is not a list of the original SQL commands.

A **log sequence number**, or LSN, is a byte position in the WAL stream. Suppose the page change ends at position 120 and the commit record ends at 150. These are simplified positions.

| Event | What must be true |
|---|---|
| PostgreSQL wants to write the changed permanent page to disk | WAL through the page's required position 120 must first be durable |
| A normal local synchronous commit returns success | WAL through the commit at 150 has been flushed locally |
| The data page is still dirty at commit | This is allowed because recovery can replay WAL |
| The page reached disk but the transaction never committed | Recovery and visibility rules keep the uncommitted version from becoming a committed result |

A **write** can leave data in the operating system cache. A **flush** asks storage to make it durable. This assumes the storage stack honors flush requests. A virtual machine depends on its host and storage controller too.

Several commits can share one flush, called **group commit**. A small WAL volume with many tiny commits can still be slow if flush latency is high. A batch that produces more bytes may finish faster with fewer waits. Huge batches also hold locks longer and are costlier to retry.

### Why checkpoints create waves

A checkpoint establishes a recovery point. During a normal online checkpoint PostgreSQL spreads required writes over time. Changes continue while this happens. Once complete, recovery can begin from the checkpoint's redo location. A page changed again can still be dirty.

If power fails halfway through an 8 KiB page write, part of the page may be old and part new. With `full_page_writes` enabled, the first qualifying change to a page after a checkpoint generally logs a full-page image. Recovery can reconstruct the page. A checksum can detect many forms of corruption, but detection alone does not repair the page.

This explains a feedback loop. Frequent checkpoints can produce more first changes and more full-page images. More WAL can cause the next size-driven checkpoint sooner. A workload touching many different pages is particularly sensitive.

| Setting | Mechanism | Evidence and consequence |
|---|---|---|
| `checkpoint_timeout` | Time trigger for automatic checkpoints when there is work | A longer interval may increase crash replay work |
| `max_wal_size` | Soft target used to trigger checkpoints under WAL pressure | Increasing it may reduce requested checkpoints. It cannot cap disk usage |
| `min_wal_size` | Keeps a reserve of segments for recycling | Reduces repeated allocation during bursts. It does not reserve history for a replica |
| `checkpoint_completion_target` | Spreads checkpoint writes over a fraction of the expected interval | At 0.9 and ten minutes, aim for roughly nine minutes if time drives checkpoints |
| `wal_compression` | Compresses full-page images | Saves WAL when images dominate, at CPU cost during generation and replay |
| `wal_buffers` | Shared staging space for WAL records | Check `wal_buffers_full` growth before blaming this buffer for slow durable flushes |
| `wal_level` | Determines which recovery and decoding information is recorded | `replica` supports physical replication and archiving. `logical` adds decoding information and can increase volume |
| `fsync` and `full_page_writes` | Protect write ordering and page recovery | Keep enabled for durable production data. Disabling them can cause corruption |
| `synchronous_commit` | Chooses how far commit waits | `off` can lose recently acknowledged work after a crash while retaining crash consistency with normal safety settings |

**Predict.** WAL generation averages 20 MiB/s for ten minutes. The system has a 4 GiB `max_wal_size` and a ten-minute timeout. Why might checkpoints occur much earlier?

**Answer.** The workload generates about 11.7 GiB over that interval. Size pressure is plausible. This calculation cannot predict an exact checkpoint time. Compare increases in `checkpoints_req` and `checkpoints_timed` in PostgreSQL 16's `pg_stat_bgwriter`, then check checkpoint logs for causes. Compare `wal_fpi` and `wal_bytes` in `pg_stat_wal`. A requested checkpoint can have another cause.

### Three different reasons for local WAL to grow

1. **Production** rose. Compare the rate of change of `wal_bytes` to normal.
2. **Retention** increased. An archive failure or inactive replication slot can require old segments to remain.
3. **Recycling** keeps allocated segments ready for reuse. Directory size can stay high after pressure passes.

Never manually delete files from `pg_wal`. Establish how much time remains, identify what needs the files, and preserve the recovery path. Chapter 11 calculates that time.

## 7. Configuration

### A value has a source, a scope and a lifetime

Imagine a DBA edits `work_mem` to 16 MB. A report still sees 4 MB, a new maintenance connection sees 16 MB and a developer sees 64 MB. All three observations can be correct.

For an ordinary session-tunable parameter, think through these layers from earlier defaults to later overrides.

1. Built-in defaults and server configuration files. Includes are read in place. Within the file sequence the last applicable entry wins.
2. `postgresql.auto.conf` is read after `postgresql.conf`. `ALTER SYSTEM` writes to this file. Server startup command-line settings can override both.
3. Database defaults, then role defaults, then a role-in-database default where present. These are applied at connection start. Client startup options can override eligible settings.
4. A session can change an allowed setting. A transaction-local override ends with that transaction. A rollback can also undo a session change made inside the rolled-back transaction.

Use the same database, login and connection path as the application. A pooled server connection may predate a role change. Switching role with `SET ROLE` does not reapply login-time defaults.

### Read the label before changing anything

| `pg_settings.context` | Meaning | Examples in PG16 |
|---|---|---|
| `postmaster` | Requires server startup | `shared_buffers`, `max_connections`, `wal_level`, `autovacuum_max_workers` |
| `sighup` | Reload a valid configuration | `max_wal_size`, `checkpoint_timeout`, `autovacuum_naptime` |
| `backend` or `superuser-backend` | Fixed when a connection starts | Reconnect after relevant default changes |
| `user` or `superuser` | Can change in a session with appropriate permission | `work_mem` is user-settable. Some logging settings require extra rights |
| `internal` | Determined by PostgreSQL | `block_size` |

A reload asks processes to reread configuration. It does not restart the server, clear overrides or guarantee that every change succeeded. Inspect server logs. `pg_file_settings` describes the current contents of files, including parse problems and superseded entries. `pg_settings` describes the current session's effective state.

This is the most useful configuration query to understand in this book.

```sql
SELECT name, setting, unit, context, source, sourcefile,
       reset_val, pending_restart
FROM pg_settings
WHERE name IN ('shared_buffers', 'work_mem', 'max_wal_size');
```

Read `setting` with `unit`. A value of 262144 in units of 8 KiB means 2 GiB. `sourcefile` can be empty because of permissions or because a value came from elsewhere. `reset_val` is the value a session reset would restore. `pending_restart` flags a detected change requiring restart. A false flag does not prove that the right file was edited.

**Predict.** A reload succeeds. A new login sees the intended value. The application still sees the old one. Should you restart the cluster?

**Answer.** First compare the source and user on the application's actual connection. Check pool connection age, login defaults and session initialization. A controlled pool recycle may be sufficient for login defaults. A client that sets the old value at every connection will repeat the problem after a restart.

### Make a reversible decision

Record the current effective value **and which layer supplied it**. Write down the observed problem, expected improvement, risk, observation window and rollback condition. A good rollback removes an override if none existed before. Explicitly pinning yesterday's inherited value can prevent tomorrow's defaults from reaching that workload.

## 8. Capacity

### The server has several memory budgets

| Memory | Who uses it? | Where a wrong assumption hurts |
|---|---|---|
| `shared_buffers` | One shared cache of PostgreSQL pages | Adding up every process's resident memory can count the same shared pages many times |
| Operating system cache | Linux caches file contents using available memory | Low free memory alone does not mean distress. Look at available memory, reclaim and swap activity |
| `effective_cache_size` | A planner estimate of cache likely available to a query | Raising this number allocates zero bytes. It can make index plans look cheaper |
| `work_mem` | Individual operations such as sorts | One query can have several live operations, sometimes in several processes |
| `hash_mem_multiplier` | Multiplies the base budget for hash operations | A hash can use more than a sort |
| `maintenance_work_mem` | Maintenance such as building an index | Multiple concurrent maintenance commands still add up |
| `autovacuum_work_mem` | Each autovacuum worker | Inherited maintenance settings can surprise you |
| `temp_buffers` | Session-local buffers for temporary tables, used as needed | Increasing it does not solve a disk-based query sort |

On a dedicated server, one quarter of RAM is a common initial hypothesis for `shared_buffers`. Validate it under your workload. Inside a container start with the actual memory limit and account for other processes and charged file cache. A cache miss in PostgreSQL can still be an operating system cache hit.

### A memory incident on an 8 GiB VM

Assume 2 GiB shared buffers, 24 active reporting sessions and three autovacuum workers budgeted at 128 MiB each. Each report has two live sorts and one private hash operation. Use a hash multiplier of 2. Assume no parallel workers for now.

| Scenario | Per report | 24 reports | Reports + shared buffers + workers |
|---|---:|---:|---:|
| `work_mem` 16 MiB | 16 + 16 + 32 = 64 MiB | 1,536 MiB | 3,968 MiB |
| `work_mem` 64 MiB | 64 + 64 + 128 = 256 MiB | 6,144 MiB | 8,576 MiB |
| 64 MiB, only four active reports | 256 MiB | 1,024 MiB | 3,456 MiB |

The middle case already exceeds 8,192 MiB before backend overhead, other shared memory, the kernel and useful file cache. These are illustrative simultaneous budgets, neither guaranteed allocations nor a hard upper bound. Nodes may run at different times. Some memory sits outside these budgets.

Parallel query adds another dimension. A leader and two workers can each perform a private sort. Some parallel operations instead share a structure. Read the actual plan. `max_worker_processes` supplies a broader worker pool, `max_parallel_workers` limits parallel workers across the system and `max_parallel_workers_per_gather` limits workers for a Gather or Gather Merge node. A plan may launch fewer workers than it requested.

### Why disk spills can be reasonable

A sort too large for memory can write sorted runs and merge them. A hash join can split data into batches. This consumes temporary storage and time. A nightly report spilling once may be preferable to exposing every checkout to high memory use.

Compare `temp_bytes` deltas, per-query temporary blocks, sort method, hash batches and disk latency. `log_temp_files` helps identify large files when they are removed. `temp_file_limit` can constrain counted temporary files per process. It is not a cluster-wide quota and excludes explicit temporary table storage.

**Predict.** One daily report spills 600 MiB. Should its `work_mem` become 600 MiB?

**Answer.** File size does not directly measure the in-memory representation. First check whether the query can process fewer rows or obtain ordered rows from an index. Then test a scoped increase, measure runtime and peak memory, and cap report concurrency. Stop when extra memory ceases to buy a useful improvement.

### Pool size is a concurrency decision

At a steady 300 requests per second, each holding a database connection for 40 ms on average, the average number held is 300 × 0.040 = **12**. If lock waits increase hold time to 400 ms, the same arrival rate would demand **120** on average. A pool of 30 now queues requests. The queue is a symptom of longer holds.

This average cannot size a pool by itself. Test bursts, tail latency and throughput. Count pools across application replicas, background jobs and user/database combinations. Eight application instances with 20 direct database connections each can demand 160 server connections. Preserve administrative access using the appropriate reserved slots.

PgBouncer session pooling assigns a server connection for a client session. Transaction pooling returns it at transaction end. With transaction pooling, a later transaction may reach another backend. Do not rely on arbitrary session state, session advisory locks or persistent temporary tables across transactions. Check application and pooler compatibility before switching.

## 9. Planning

### A fast lookup repeated 40,000 times

A dashboard asks for pending orders belonging to one shop and then loads the matching customer for each order. The planner needs to estimate **cardinality**, the number of rows flowing from each step. That estimate determines which strategy appears cheapest.

Consider this simplified plan. Actual rows and times in repeated nodes are averages per loop.

```text
Nested Loop  (rows=40) (actual rows=40000 loops=1)
  -> Bitmap Heap Scan on orders
       (rows=40) (actual rows=40000 loops=1)
  -> Index Scan on customers
       (rows=1) (actual time=0.010..0.015 rows=1 loops=40000)
```

Read from the inputs up. The orders scan returned 1,000 times as many rows as expected. The customer lookup estimated one and returned one each time. That second node looks accurate, yet its repeated work takes roughly 0.015 ms × 40,000 = 600 ms. Parent timing includes child work, so adding every line together double counts time.

**The first large estimation error is often more useful than the most expensive-looking line.** The planner chose a strategy for 40 lookups. Investigate why it saw 40.

### How statistics miss the shape of the data

Assume ten million orders. One shop accounts for 1% of all rows. Pending orders are 0.04% overall. If independent, the pair should yield 10,000,000 × 0.01 × 0.0004 = 40 rows.

Now suppose a campaign started. There are 40,000 pending orders, all in this shop. The old statistics underestimate the global pending count by ten times. Even after a fresh sample sees 0.4% pending, independence predicts just 400 rows. The remaining 100-fold error comes from correlation.

| Information | What it tells the planner | When to investigate |
|---|---|---|
| Most common values and frequencies | Some values occur unusually often | One customer or state dominates |
| Histogram | Distribution of remaining values across ranges | A date range is misestimated |
| Distinct count | Approximate number of different values | Group counts or equality estimates are wrong |
| Physical correlation | How closely column order follows heap location | An index range scan touches many scattered pages |
| Extended statistics | Relationships within a table, such as common combinations, dependencies or joint distinct counts | Fresh single-column statistics still miss combinations |

Physical correlation and correlation between two columns answer different questions. For the campaign, a multicolumn most-common-values statistic on shop and status may help if the combination makes the sample. Gather statistics after creating it. PostgreSQL 16 does not generally use extended statistics for join selectivity across tables.

`default_statistics_target` affects sample detail and analysis cost. Prefer a higher target on a troublesome column when appropriate. Autoanalyze uses changes across the table. A small active subset can change drastically before the whole table qualifies. Partitioned parents also need deliberate statistics maintenance because child changes alone do not trigger autoanalyze of the parent.

### Compare the work each plan performs

| Strategy | What happens | Good case | Failure mode |
|---|---|---|---|
| Sequential scan | Visits table pages and filters rows | Much of the table is needed | Reads many pages for a tiny result |
| Index scan | Follows ordered keys to tuples | A narrow lookup or early stop | Many scattered heap visits |
| Bitmap heap scan | Collects matching locations and visits heap pages in page order | Many matches on a manageable set of pages | Limited memory can require lossy page matches and rechecks |
| Nested loop | Runs an inner operation for each outer row, sometimes with cached results | Few outer rows and cheap lookups | Unexpected repetition |
| Hash join | Builds a hash table from one input and probes it with the other | Many equality matches | Multiple batches and temporary I/O |
| Merge join | Advances through two ordered inputs | Inputs already sorted suitably | Expensive preliminary sorts |

Planner costs are relative units. `seq_page_cost` and `random_page_cost` price page access. `cpu_tuple_cost` prices per-row processing. `effective_cache_size` influences expected caching. Correct obvious row-count errors before changing global cost assumptions. Lowering random access cost to force one index can harm many unrelated queries.

**Predict.** The same SQL is fast for most tenants and slow for one. The distribution is skewed. Why might preparing the query matter?

**Answer.** A custom plan can consider the actual parameter. A generic plan is reused across values and may suit neither extreme. Compare plans for common and rare values with the application's preparation behavior. `plan_cache_mode` can help isolate this effect in a test session. A forced custom plan incurs repeated planning cost.

### Reading evidence safely

Plain `EXPLAIN` shows estimates. `EXPLAIN ANALYZE` executes the statement. A write really writes, can block others and can have effects that rollback cannot reverse, such as sequence advancement or external calls. Use a disposable environment for experiments.

With buffer details, a shared hit means PostgreSQL found a block in shared buffers. A shared read means it requested a block from below that cache. The operating system might have served it. Counts include repeated accesses. A fast cache hit repeated millions of times can still burn CPU.

## 10. Index design

### Design from the question the customer asks

A customer wants the latest 20 orders, newest first. Assume every order has a unique ID and a non-null creation time. An appropriate B-tree key might be `(customer_id, created_at DESC, id DESC)`.

1. Equality on customer locates a continuous region of the tree.
2. Within that region, entries are already in the requested time order.
3. ID breaks ties when two orders share a timestamp.
4. The executor can stop after finding 20 visible qualifying entries.

A B-tree has a root, internal pages that guide the search, and ordered leaf pages. Inserting into a full leaf can split it. Each extra index adds storage, cache demand, WAL and future maintenance. An index that eliminates one expensive sort can still be a poor trade on a heavily updated table.

For PostgreSQL 16, equality on leading keys followed by a range on the next key usually narrows the scanned interval most effectively. A filter on a later column may still be checked in the index without shortening the interval much. The customer-first index is a poor match for the newest orders across **all** customers.

### Three variations and their price

| Design | Benefit | Hidden condition |
|---|---|---|
| Include `status` as a payload column | The index contains the status for display | Updates to that payload prevent HOT for those changes and make the index wider |
| Partial index containing only pending orders | Small search structure for a small queue | The planner must prove the query implies the predicate. A generic status parameter can defeat that proof |
| Expression index on `lower(email)` | Supports matching by that expression | The query needs a compatible expression and writes must maintain it |

An **index-only scan** still has to establish visibility. PostgreSQL checks the heap page's all-visible bit. If clear, it may visit the heap even when the index holds every requested column. The plan's `Heap Fetches` tells you how often this happened.

**Predict.** The same covering index works beautifully on last year's orders and poorly on today's. Why?

**Answer.** The old pages may be all-visible after vacuum. New changes repeatedly clear visibility information on active pages. Compare heap fetches, update rates and vacuum history. Adding another included column cannot make a page all-visible.

### Choose the physical structure

- **B-tree** supports ordered comparisons, equality, ranges and ordered output. Start here for ordinary IDs and timestamps.
- **BRIN** summarizes groups of heap pages. A time range can skip whole groups if rows arrived mostly in time order. Randomly scattered timestamps make the summaries overlap. Smaller `pages_per_range` buys more precise summaries at a larger index cost.
- **GIN** maps elements such as JSON keys or text search terms to matching rows. One document can generate many entries. With fast updates, a pending list postpones some work and can cause uneven cleanup latency.
- **GiST** is a framework for searches such as overlapping ranges or spatial proximity with the appropriate operator class. An operator class defines the operations that the index understands.

### Partitioning solves a different problem

Suppose retention is 12 months. A monthly partition for each date range lets a date filter eliminate whole partitions through **partition pruning**. Removing an expired partition can avoid deleting millions of rows one by one. Plan locking, backups and any archival requirements before removal.

A customer lookup without a date may still touch every partition. Each partition has its own indexes and maintenance needs. Too many partitions increase planning and management work. In PG16 a unique or primary key on a partitioned table must include all partition key columns, with restrictions on expression partition keys. A unique pair of order ID and month does not enforce global uniqueness of the order ID alone.

## 11. Replication

### The order is safe on A. Can B show it?

Physical replication sends WAL for the cluster. B reconstructs page changes in order. Separate four stages on B. Receiving brings bytes over the network, writing hands them to the operating system, flushing makes them durable and replaying applies them to database pages.

Suppose A is at position 1,000 MiB in a simplified stream and the order committed at 970. These numbers represent byte positions on the same history.

| Position | MiB | Gap from preceding stage | Where to investigate |
|---|---:|---:|---|
| Primary current WAL | 1,000 | — | Generation rate |
| Sent | 995 | 5 | Sender scheduling and primary load |
| Written on B | 985 | 10 | Transport, receiver and writing |
| Flushed on B | 980 | 5 | Standby storage flush |
| Replayed on B | 920 | 60 | Replay capacity, recovery conflicts or paused replay |

The order's commit is durable on B but a new read there cannot see it yet. The largest gap is after flush. More network bandwidth is unlikely to solve that backlog. Confirm with repeated samples because feedback to A can be delayed.

If B replays 30 MiB/s while A generates 20 MiB/s, the total 80 MiB gap closes at 10 MiB/s, roughly eight seconds under stable conditions. If both run at 20 MiB/s, the gap stays. A timestamp since last replay can grow on an idle primary even when B is fully caught up. Byte gaps, recent rates and elapsed time measure different things.

### What does a successful commit promise?

The remote columns below assume configured qualifying synchronous standbys through `synchronous_standby_names`, with normal durability protections. Without that configuration, remote wait modes do not by themselves require a second machine.

| `synchronous_commit` | Local durable WAL before success | Remote requirement |
|---|---|---|
| `off` | No guarantee yet | None |
| `local` | Yes | None |
| `remote_write` | Yes | Required standby wrote to its operating system. An OS crash there can still lose the write |
| `on` | Yes | Required standby flushed WAL durably |
| `remote_apply` | Yes | Required standby replayed the change |

`FIRST 1 (b,c)` selects one qualifying standby by priority. `ANY 1 (b,c)` accepts one qualifying response from either. With only A and B, requiring B means affected commits can wait when B disappears. A synchronous wait can occur after local commit. A canceled wait or lost client response is not proof of rollback. Reconcile using a unique request ID before retrying.

**Predict.** Would `remote_apply` guarantee every user immediately sees the order?

**Answer.** A fresh snapshot on the acknowledging standby can see the replayed commit. Another standby may be behind. An earlier Repeatable Read snapshot still sees its old view. A stale application cache can also hide the order. For immediate confirmation, routing that customer's next read to the primary with a fresh snapshot is often simpler.

### Retention is a disk budget

| Control | Purpose | Risk to understand |
|---|---|---|
| `max_wal_senders` | Capacity for concurrent WAL sending connections, including replication and streaming backups | Allow room for backup connections and reconnects |
| `max_replication_slots` | Number of slots the server supports | Counts slots, not how much storage they can retain |
| `wal_keep_size` | Minimum recent history held for streaming | A long outage can exceed it |
| Physical replication slot | Remembers the oldest WAL the consumer may still need | An inactive consumer can hold old WAL indefinitely by default |
| `max_slot_wal_keep_size` | Limits slot-based retention at checkpoint time | A lagging consumer can lose required WAL. It may need an archive or a rebuild |
| `archive_mode` and `archive_command` or `archive_library` | Preserve completed segments outside the active directory | False success can create an archive gap. Persistent failure can fill the primary |

Suppose B is offline, its slot is retaining WAL, A produces 12 MiB/s and the filesystem has 180 GiB free. Reserve 30 GiB for other growth and emergency work. The crude runway is **150 × 1,024 ÷ 12 = 12,800 seconds**, about **3 hours 33 minutes**. Actual free-space slope is a better check because recycling and other activity affect it. Multiple slots can need overlapping WAL. Do not sum their individual byte gaps as if each had a separate copy.

### Why a report on B can bloat A

A long report on B may need a version A is ready to remove. Replaying a cleanup record could break the report's snapshot. Recovery may wait or cancel conflicting queries. `max_standby_streaming_delay` limits the allowed delay for applying streamed WAL in this situation. It is not a fresh time allowance for every query.

`hot_standby_feedback` can tell A to preserve versions B needs. This reduces some cleanup conflicts and can increase bloat on A. It cannot remove every kind of conflict. Compare `pg_stat_database_conflicts` on B with cleanup horizons and table growth on A. A reporting replica and a low-lag failover target can have conflicting objectives.

### Physical, logical and automated failover

Physical replication is appropriate for a whole-cluster standby with compatible systems and matching major versions. Logical replication decodes changes for published tables and applies them to subscribers. It can select data and support some cross-version migrations. Updates and deletes need a suitable replica identity, usually a primary key. Schema changes and sequence state need separate coordination in PG16. A subscriber can stop on constraint conflicts. A logical slot can retain WAL and old catalog versions.

Patroni coordinates leadership and PostgreSQL state using a distributed configuration store such as etcd. A leader lock coordinates who should write. **Fencing** prevents an old primary from continuing to accept writes. Client routing must also follow leadership. Two database VMs alone cannot reliably distinguish a failed peer from an isolated peer. A two-member etcd group needs both votes. A third independent voting member improves quorum availability, but supplies no extra copy of PostgreSQL data.

## 12. Recovery

### Start with the failure

| Failure | Useful mechanism | What it cannot solve alone |
|---|---|---|
| PostgreSQL crashes with intact durable storage | Local WAL crash recovery | Lost storage |
| VM A is lost | Promote a suitable standby after isolating A | A bad deletion already replayed on B |
| A table was deleted | Restore an earlier state separately and extract the missing data | Deciding how to merge legitimate later changes |
| Entire site is lost | Independent backups and archived WAL in another failure domain | Missing credentials, keys or untested dependencies |
| One database must move to another major version | Logical export and restore, or a planned upgrade path | Automatically including every cluster-wide role in a single database dump |

A **logical backup** describes objects and data that can be recreated. A **physical base backup** saves a recoverable copy of cluster files using a supported backup procedure. A plain file copy of a running data directory can combine incompatible moments. A physical backup also needs the WAL required to bring it to consistency.

### Walk through a point-in-time recovery

A base backup starts at 00:00 and finishes at 00:20. Continuous archived WAL is available. A mistaken delete commits at 14:03:12. Valid orders keep arriving until the incident is noticed at 14:20.

1. Preserve the current system and relevant WAL. Identify the bad transaction as precisely as possible. A log statement's start time can differ from its commit time.
2. Choose a usable base backup that can reach consistency before the target. This backup cannot recover to 00:10 during its own creation.
3. In an isolated environment, restore the base and replay an unbroken WAL sequence along the correct timeline. `restore_command` retrieves archived files. `recovery.signal` requests targeted recovery in PG16.
4. Choose a target such as a known restore point, transaction, LSN or timestamp with explicit time zone. Understand `recovery_target_inclusive` for applicable targets. An arbitrary second before the mistake might omit unrelated work.
5. Pause at the target, inspect the data and confirm recovery actually reached it. Verify the missing orders, related items, payments and totals.
6. If only a subset is missing, reconcile it back into the live database under a reviewed plan. Replacing the whole live cluster with the earlier copy would discard valid later transactions.

A **timeline** is a branch of WAL history. After promotion or completed targeted recovery, new changes can follow a different branch. Keep timeline history files. The same numerical LSN on divergent histories is insufficient to identify the right state.

### Translate backup success into a service promise

**RPO**, recovery point objective, is the acceptable amount of lost history. **RTO**, recovery time objective, is how long the service may be unavailable. Define both per failure. Losing one VM and losing both VMs are different scenarios.

A 600 GiB backup restored at 200 MiB/s takes about 51.2 minutes. Replaying 90 GiB at 60 MiB/s takes another 25.6 minutes. Add 15 minutes for provisioning, validation and routing. A sequential recovery takes about **92 minutes**. A 60-minute target fails even though every backup job succeeded.

For archive-only recovery, a quiet server can leave recent commits in an unfinished segment. `archive_timeout` can encourage earlier segment switches when there is activity. It increases archive overhead and cannot guarantee delivery during a broken transfer. Monitor the newest **contiguous, retrievable** history and test restores.

**Predict.** A backup manifest verifies successfully. Have we met the RTO?

**Answer.** Verification is useful evidence of file integrity. Only a timed recovery drill tests archive retrieval, replay, startup, application access and business validation together. Keep a record of the achieved recovery point, total time and bottleneck. Include external configuration, tablespaces, extension binaries, certificates and access to encryption keys in the drill.

### Promotion is only one part of failover

Confirm the old writer cannot accept traffic. Assess candidate history and durable WAL against the loss budget. Promote one candidate, route writes, verify clients and protect the new timeline. Before returning the old server, reconcile any divergent data and rebuild it or use `pg_rewind` when prerequisites are met. Rewind requires data checksums or previously enabled `wal_log_hints`, with `full_page_writes` enabled and suitable WAL available. It does not merge conflicting business transactions.

## 13. Access and change

### A connection passes several independent checks

A developer says, “I logged in yesterday, so permissions must be fine.” Today the application can connect but cannot write a new table. Work through the boundaries in order.

| Question | Component | What the answer establishes |
|---|---|---|
| Can the client reach a listening server? | Routing, firewall, `listen_addresses` and `port` | A reachable endpoint |
| Is the server's identity verified? | TLS and client trust settings | In libpq, `sslmode=verify-full` checks both the certificate chain and hostname with the appropriate trust configuration |
| Which login rule applies? | `pg_hba.conf` | The first matching connection type, database, role and address chooses the authentication method. Failure does not fall through |
| Can this role log in and enter this database? | Role `LOGIN` and database `CONNECT` | A database session |
| Can it resolve and use the object? | Schema `USAGE`, names and object grants | Permission to perform a particular operation |
| Which rows can it act on? | Row-level security policies when applicable | Additional row restrictions, subject to ownership and bypass rules |

`password_encryption` controls how newly set passwords are stored. Selecting `scram-sha-256` does not convert an old stored verifier automatically. Plan client compatibility and password rotation before enforcing a new login method. TLS protects transport. It cannot grant table privileges.

### Why only the new table failed

Imagine a non-login role called `shop_owner` owns tables. Migrations normally create objects as that role. The runtime role has only required access. An analyst receives read privileges through a group role.

Default privileges are applied when objects are created and depend on the creating role. Yesterday a migration ran under a different owner. Old grants remain correct. The new table never received the expected grants. Fix the specific existing object's grants and the future creation path. Check sequences separately when inserts call `nextval`.

`search_path` controls how unqualified names are resolved. A schema in that path is a trust decision if others can create objects there. Protect creation rights and qualify important names in privileged code. Test access as the actual application role. Owners normally bypass row-level security unless forced, and superusers bypass it, so an administrator's test can be misleading.

### Managing a large change

Suppose every order must eventually have a valid shipping region. The disruptive part may be acquiring a lock, scanning old rows, rewriting a table or generating enough WAL to overwhelm B. These are separate costs.

1. Add a compatible field and deploy writers that populate it. Confirm how old application versions behave.
2. Fill missing values in small committed batches. Watch WAL rate, dead versions, lock waits and replica lag. Pause when a limit is crossed.
3. For an eligible check or foreign key, a `NOT VALID` constraint can start enforcing new changes before historical rows have been validated. Even updates to old rows can now fail if they violate the new rule.
4. Validate after repairing old rows. Validation still scans data and takes locks. It can allow ordinary writes while it runs.
5. Remove obsolete application behavior only after readers and writers are compatible.

A concurrent index build allows ordinary writes but performs extra work and can wait for old transactions. It cannot run inside a transaction block. A failure can leave an invalid index that still costs writes. Inspect its state before retrying. A short lock timeout scoped to migration work can limit the queue from Chapter 4.

## 14. Diagnosis

### Build a picture from three kinds of evidence

**Current state** tells you what is happening at this instant. **Cumulative counters** tell you how much happened over an interval. **Logs** preserve individual events you missed. A good diagnosis usually combines at least two.

| Question | PG16 evidence | Interpretation trap |
|---|---|---|
| What are sessions doing? | `pg_stat_activity`, transaction start, state and wait event | An active backend may be waiting. An idle session's displayed SQL may be its previous query |
| Who blocks whom? | `pg_blocking_pids` and `pg_locks` | A queued waiter can block later requests. A row conflict often appears as a transaction ID wait |
| Which SQL consumes total time? | `pg_stat_statements` calls, total execution time, rows and block counters | Normalized statements group parameter values. A mean can hide extreme cases |
| Which work hits storage? | `pg_stat_io` by backend type, object and context, plus host metrics | PG16 coverage is not all device I/O. Use `pg_stat_wal` separately for WAL |
| Is maintenance progressing? | `pg_stat_progress_vacuum`, `pg_stat_user_tables`, vacuum logs | Estimated dead tuples alone do not measure removable space |
| Is WAL being archived? | `pg_stat_archiver`, archive logs, recovery tests | A recent success alone cannot prove the whole chain is usable |
| Is the standby healthy? | `pg_stat_replication` on A, `pg_stat_wal_receiver` on B, replay position and slot state | A connected receiver can coexist with paused replay |

### Read a wait as a question

- **Lock** means a heavyweight lock wait. Find the blocking chain before sizing hardware.
- **LWLock** is internal coordination over shared structures. Identify the specific event and concurrent activity. It may have no ordinary SQL blocker.
- **IO** means an I/O operation is in progress. Distinguish data reads from WAL synchronization and temporary file work.
- **ClientRead** means the server is waiting for input. Often normal for an idle pooled connection. More concerning inside an old open transaction.
- **ClientWrite** means the server is waiting to send data. Consider large results and a slow consumer.
- **SyncRep** means a backend waits for synchronous replication. Check which standby is required and where its progress stopped.

An active backend without a reported wait may be running on CPU or waiting for CPU scheduling. One sample cannot reveal the dominant cause. Take repeated observations and compare them with host CPU, memory pressure and storage latency.

### Measure the interval you care about

Suppose a normalized query has 10,000 calls and 100,000 ms total execution at noon. Five minutes later it has 10,100 calls and 120,000 ms. The interval mean is **20,000 ÷ 100 = 200 ms**. Its lifetime mean is only about 11.9 ms. Neither number gives the 99th percentile. Collect request traces or latency histograms for that.

Use matching entries and check for counter resets, eviction and restarts. A cumulative statistics snapshot can be cached inside your monitoring transaction. Sample in separate short transactions. In Grafana, display rates for counters and current values for gauges such as available disk. Pair a user-facing metric with a likely cause.

| User symptom | Compare on the same timeline |
|---|---|
| Checkout p99 rises | Pool wait, lock waits, WAL sync latency, synchronous standby progress |
| Order history is stale | Routing destination, fresh snapshot, replay gap, cache age |
| Reports slow after imports | Row estimate errors, last analyze, temporary bytes and read latency |
| Disk space falls | Heap, indexes, TOAST, temporary files, WAL retention and archive health |

### What to collect deliberately

`shared_preload_libraries` loads modules at startup. Adding `pg_stat_statements` requires preloading it and creating the extension in the database where you use its views. Preserve existing preload entries. `track_io_timing` adds timing for supported I/O and `track_wal_io_timing` covers WAL timing. Check measurement overhead on the host.

`log_min_duration_statement` captures individually slow statements. It can miss a cheap query called millions of times. `log_lock_waits` helps identify sustained blocking. `log_checkpoints` and `log_autovacuum_min_duration` connect periodic work to customer symptoms. Protect logs from unnecessary exposure of query text and parameter values. Budget space and retention.

**Predict.** A statement takes 2 ms and runs 100,000 times in five minutes. A second takes 2 seconds and runs ten times. Which consumed more total execution time?

**Answer.** The short statement consumed 200 seconds versus 20 seconds. Total execution time can overlap across sessions and includes waits. It is not the same as CPU consumption. For total load investigate the first. For a strict individual latency objective the second may still matter more.

## 15. Final exercise

### One incident, three symptoms

Read the evidence before the solution. A is the primary. B serves order history and is asynchronous. All measurements refer to the same ten-minute interval unless noted.

| Evidence | Observation |
|---|---|
| Checkout latency | p99 rose from 180 ms to 4 seconds |
| Pool | All 30 connections occupied, most requests queue |
| Server | CPU 28%, 23 backends waiting on locks |
| Lock graph | A report transaction on A holds Access Share. A migration behind it requests Access Exclusive. Later readers queue behind the migration |
| Replication | A generates 18 MiB/s. B receives and flushes about 18 MiB/s but replays 10 MiB/s |
| Storage | 96 GiB free on A. The archive has failed for 40 minutes. Available space falls by 16 MiB/s |
| Business event | A customer received confirmation and immediately saw an empty history on B |

Write down your answers before continuing.

1. What explains the pool queue? What action could relieve it without ending the report?
2. Approximately how much additional replay backlog accumulated?
3. With a 24 GiB emergency reserve, how long until that reserve is reached?
4. Which observation would distinguish a stale read from a failed order?
5. Would raising `max_connections`, `max_wal_size` or `work_mem` address the demonstrated causes?
6. What must be true before declaring the incident resolved?

### Worked response

**Protect availability and recovery in parallel.** Confirm the lock graph and coordinate cancellation of the waiting migration, ensuring its transaction is closed. Later reads can then acquire compatible locks. Investigate the long report and schedule a safer migration. Check that pool wait and checkout latency actually fall.

**Treat archive failure as urgent.** The usable margin is 72 GiB. At 16 MiB/s it lasts 72 × 1,024 ÷ 16 = 4,608 seconds, about **77 minutes**. That is a projection from now. The previous 40 minutes are already reflected in free space. Restore archive delivery and add safe capacity or slow nonessential writes if necessary. Verify the backlog drains and the archive chain is recoverable.

**Investigate B independently.** The gap grew by (18 − 10) × 600 = **4,800 MiB**, about 4.7 GiB. Check replay conflicts, paused recovery, CPU and storage on B. A report holding a lock on A does not by itself explain slow replay on B. Check the order ID with a fresh primary read and compare B after replay catches up. Avoid submitting another charge while the outcome is uncertain.

**Reject unsupported changes.** More connections would admit more waiters. More checkpoint headroom would not fix archive delivery. More query memory has no demonstrated link to the lock graph. Revisit sizing after measuring normal service.

**Close the incident with evidence.** Verify that the queue cleared, the migration is in a known state, archive delivery and free-space margin recovered, B is catching up faster than new WAL arrives, and the customer's order is accounted for. Keep monitoring until lag returns to the agreed range.

### Five short oral exam questions

| Explain this to a teammate | A strong answer includes |
|---|---|
| Why can reads get slower after adding a covering index? | Write overhead, lost HOT opportunities, visibility map and actual heap visits |
| Why can a snapshot hurt a different machine? | Standby feedback, a retained cleanup horizon and primary bloat |
| How can a committed row disappear from one screen? | Routing, snapshot age, replay position and application cache |
| How can a DBA change a value correctly and see no effect? | Source precedence, parameter context, pooled sessions and the wrong bottleneck |
| How can a green backup dashboard coexist with an impossible recovery target? | Missing WAL, dependencies, measured restore throughput and validation time |

### A four-week study plan

| Week | Reading | Produce without copying the chapter |
|---|---|---|
| 1 | 1–4 | Draw two versions of an order and explain three transaction schedules, including an abort |
| 2 | 5–8 | Estimate vacuum eligibility, memory exposure and WAL growth for your own workload. Name one way each estimate could be wrong |
| 3 | 9–12 | Explain a bad plan, design one index, then calculate standby catch-up time and a restore budget |
| 4 | 13–15 | Write a migration plan and an incident report. For every proposed change, state the evidence, risk, verification and rollback |

On your two lab VMs, start by observing a normal workload. Record which server answers each read. Compare two snapshots, watch how WAL positions move and time a recovery into an isolated destination. Use disposable data for failure exercises. A useful milestone is being able to predict the result **before** looking at a dashboard.

## Reference

### Terms worth keeping separate

| Pair | Difference |
|---|---|
| Backend and worker | A backend serves a client connection. A worker performs a background or delegated job |
| Tuple and row | A row is the logical entity. A tuple is one physical version |
| Snapshot and backup | A snapshot here governs transaction visibility. A backup supplies material for restoration |
| Dirty and dead | A dirty page has changes to persist. A dead tuple is a version no longer needed by relevant readers |
| Vacuum and analyze | Vacuum manages old versions and freezing. Analyze estimates data distribution |
| WAL flush and checkpoint | Flush makes log records durable. A checkpoint establishes a recovery starting point |
| WAL archive and slot | An archive stores history elsewhere. A slot can keep required history on the source |
| Write lag and replay lag | Writing stages incoming bytes. Replay makes changes available to new snapshots |
| RPO and RTO | How much history can be lost versus how long service can be unavailable |
| Latency and throughput | Time for one operation versus operations completed per unit of time |

### PostgreSQL 16 reading by topic

The links below point to the PostgreSQL 16 manual. Read the matching section when you want precise conditions, privilege requirements or setting ranges. For a different major release, check that version's manual before copying configuration or monitoring queries.


- **Storage** — [Page layout](https://www.postgresql.org/docs/16/storage-page-layout.html) · [HOT](https://www.postgresql.org/docs/16/storage-hot.html) · [TOAST](https://www.postgresql.org/docs/16/storage-toast.html) · [Visibility map](https://www.postgresql.org/docs/16/storage-vm.html)
- **Transactions** — [Isolation](https://www.postgresql.org/docs/16/transaction-iso.html) · [Locking](https://www.postgresql.org/docs/16/explicit-locking.html) · [Vacuum and freezing](https://www.postgresql.org/docs/16/routine-vacuuming.html) · [Autovacuum settings](https://www.postgresql.org/docs/16/runtime-config-autovacuum.html)
- **Configuration** — [Setting sources](https://www.postgresql.org/docs/16/config-setting.html) · [Effective values](https://www.postgresql.org/docs/16/view-pg-settings.html) · [Memory and workers](https://www.postgresql.org/docs/16/runtime-config-resource.html) · [Client defaults](https://www.postgresql.org/docs/16/runtime-config-client.html)
- **Durability** — [WAL behavior](https://www.postgresql.org/docs/16/wal-configuration.html) · [WAL settings](https://www.postgresql.org/docs/16/runtime-config-wal.html) · [Replication settings](https://www.postgresql.org/docs/16/runtime-config-replication.html)
- **Planning** — [Reading plans](https://www.postgresql.org/docs/16/using-explain.html) · [Statistics](https://www.postgresql.org/docs/16/planner-stats.html) · [Costs](https://www.postgresql.org/docs/16/runtime-config-query.html) · [Index-only scans](https://www.postgresql.org/docs/16/indexes-index-only-scans.html) · [Partitioning](https://www.postgresql.org/docs/16/ddl-partitioning.html)
- **Continuity** — [Standby operation](https://www.postgresql.org/docs/16/warm-standby.html) · [Logical limitations](https://www.postgresql.org/docs/16/logical-replication-restrictions.html) · [Point-in-time recovery](https://www.postgresql.org/docs/16/continuous-archiving.html) · [Rewind](https://www.postgresql.org/docs/16/app-pgrewind.html)
- **Access and changes** — [Authentication](https://www.postgresql.org/docs/16/auth-pg-hba.html) · [TLS verification](https://www.postgresql.org/docs/16/libpq-ssl.html) · [Schemas](https://www.postgresql.org/docs/16/ddl-schemas.html) · [Default privileges](https://www.postgresql.org/docs/16/sql-alterdefaultprivileges.html) · [Index builds](https://www.postgresql.org/docs/16/sql-createindex.html)
- **Monitoring** — [Statistics views](https://www.postgresql.org/docs/16/monitoring-stats.html) · [Statement statistics](https://www.postgresql.org/docs/16/pgstatstatements.html) · [Logging](https://www.postgresql.org/docs/16/runtime-config-logging.html)

