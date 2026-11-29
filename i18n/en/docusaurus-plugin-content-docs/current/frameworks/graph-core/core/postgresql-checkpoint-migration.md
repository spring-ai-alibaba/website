---
title: "PostgreSQL checkpoint migration and operations"
description: "Roll out checkpoint-v1 and operate history retention, archive pruning, and blob collection."
---

# PostgreSQL checkpoint migration and operations

When upgrading from 2.1.0.0, follow the [rolling upgrade guide](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade) first. The storage marker selects the write mode for existing data.

This guide applies to Graph Core builds with [PostgreSQL checkpoint support](postgresql-checkpoint.md). Upgraded readers resume previously published bare-state checkpoints directly. After cutover, writes use `checkpoint-v1`. Existing checkpoint payloads can stay in place. The reader uses a storage marker to distinguish formats, so application keys with matching names remain ordinary state fields.

## New and existing PostgreSQL schemas

For a **new database**, initialize the schema with a role that can run DDL. Upgraded writers emit `checkpoint-v1` by default on a new schema. Call `activateCheckpointV1Writes()` to fence legacy-format writes. Use `CREATE_NONE` for application instances after provisioning.

```java
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.CreateOption;
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.PostgresSaver;

var migrationSaver = PostgresSaver.builder()
        .datasource(migrationDataSource)
        .createOption(CreateOption.CREATE_IF_NOT_EXISTS)
        .build();
```

For an **existing database**, use the same schema and serialization settings throughout the rollout.

1. **Provision and measure the lock window.** Test the upgrade on production-scale data first. Provision with `CREATE_IF_NOT_EXISTS`. The sequence backfill follows the old `saved_at` order and holds an exclusive lock on `GraphCheckpoint`. Allow for blocked reads and writes during this step. `CREATE_OR_REPLACE` drops existing checkpoint tables.
2. **Keep writing bare state.** Call `migrationSaver.prepareLegacyCheckpointWrites()` before any versioned checkpoints have been written. Upgraded writers retain the published bare format and ordinary compiled subgraphs can run. Enable offloading, deltas, runtime-only keys, and flows requiring new durable task metadata after cutover.
3. **Roll out upgraded instances.** Route each thread to a single writer generation at a time. Upgraded PostgreSQL executions share a lease, while published older binaries run outside it. Upgrade all readers and drain old executions, writes, and archival work before activation.
4. **Switch to checkpoint-v1.** Call `migrationSaver.activateCheckpointV1Writes()`. PostgreSQL drains in-flight checkpoint writes, switches the schema's write format, and rejects later legacy-format writes. This transition is one-way. Application rollback after activation requires a build that can read and write `checkpoint-v1`.
5. **Enable features by key.** Start with offloading for a small set of threads. Validate old-thread recovery, parallel approvals, historical forks, and cold resumes that leave large values unread. Keep blob GC in observation mode until the retention policy has been verified.

For MySQL, see [activating transactional checkpoint writes](mysql-checkpoint.md). Upgraded readers for other persistent savers also recognize published bare state. Upgrade all readers and drain old writers before starting versioned writers.

## Concurrent instances and feature flags

Upgraded instances share a PostgreSQL execution lease per `threadId` even when offload, delta, or task checkpoint flags differ. An overlapping execution is rejected before it reads state or runs a node. Retry it after the active execution finishes to build on the new head.

Keep the blob namespace and serializer compatible and keep older custom reducer readers registered while their checkpoints are retained. Apply the same runtime-only key policy to a thread on every instance. PostgreSQL forks that copy paused children require the same `DataSource` for all participating savers. Checkpoints and references commit together.

## History retention and blob GC

- Set active history retention with `RunnableConfig.Builder.checkpointsNumRetained(n)`. A retained parent protects its exact child checkpoint, so referenced child records can remain beyond a child's ordinary history limit.
- `saver.release(config)` archives the active thread. Its `Tag` lists the checkpoints archived in that same transaction. Archived checkpoints retain their blob references.
- Archives are kept by default. With an explicit archive policy, schedule `saver.pruneArchivedThreads(retention, batchSize)` against the schema. Pruning keeps older archives with an unknown archive time and child archives still referenced by retained parents.
- Blob collection respects active, historical, archived, and paused checkpoint references. It protects delta bases and all referenced segments, as well as bodies covered by an active read lease. Lazy snapshot leases default to 10 minutes and are configurable. Query a fresh snapshot before accessing its body if the lease has expired.

GC starts in observation mode. It marks candidates and cleans up expired read leases. Physical deletion uses a separate database switch per namespace. Schedule collection within the application's lifecycle. The interval, grace period, and batch size below are examples.

```java
import java.time.Duration;

var collection = blobs.scheduleGarbageCollection(
        Duration.ofMinutes(15), Duration.ofHours(24), 200);
// Call collection.dispose() when the application shuts down.
```

External schedulers can call `blobs.collectGarbage(grace, batchSize)`. Multiple instances can collect in the same namespace. After checking the candidate metrics against the retention policy, enable physical deletion with `blobs.setDeletionEnabled(true)`. Calling `blobs.setDeletionEnabled(false)` returns to observation mode.

## Collection and resume metrics {#collection-metrics}

Pass your `MeterRegistry` to the blob store. The table uses Micrometer meter names.

| Meter | Use |
| --- | --- |
| `spring.ai.alibaba.checkpoint.resume.blob.reads`, `spring.ai.alibaba.checkpoint.resume.blob.bytes` | Check per-resume reads and bytes. Both should be zero when a cold resume leaves the large key unread. |
| `spring.ai.alibaba.checkpoint.blob.read`, `spring.ai.alibaba.checkpoint.blob.read.bytes` | Track body read latency, outcomes, and bytes. |
| `spring.ai.alibaba.checkpoint.encoded.bytes`, `spring.ai.alibaba.checkpoint.blob.inserted.bytes` | Measure encoded checkpoint size and newly stored body bytes. |
| `spring.ai.alibaba.checkpoint.blob.gc` | Monitor collection duration and the `result` tag. |
| `spring.ai.alibaba.checkpoint.blob.gc.candidates`, `spring.ai.alibaba.checkpoint.blob.gc.candidate.bytes`, `spring.ai.alibaba.checkpoint.blob.gc.oldest.seconds` | Measure candidate count, bytes, and age. |
| `spring.ai.alibaba.checkpoint.blob.gc.deleted`, `spring.ai.alibaba.checkpoint.blob.gc.deleted.bytes` | Count physical deletions and deleted bytes. |
| `spring.ai.alibaba.checkpoint.blob.references.failed`, `spring.ai.alibaba.checkpoint.blob.lease.expired` | Investigate reference and lease failures. |
