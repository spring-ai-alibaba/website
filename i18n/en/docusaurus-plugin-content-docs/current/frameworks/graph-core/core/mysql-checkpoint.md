---
title: "MySQL checkpoints"
description: "Enable transactional MySQL checkpoints, offload state by key, and manage recovery, forks, and body collection."
---

# MySQL checkpoints

When upgrading from 2.1.0.0, follow the [rolling upgrade guide](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade) first. The storage marker selects the write mode for existing data.

Graph Core builds with this feature can use `MysqlSaver` to commit `checkpoint-v1`, bodies, and references together on MySQL 8.0 InnoDB. Upgraded savers can read previously published bare-state checkpoints in place. Existing MySQL configurations keep using inline storage. Enable the transactional mode with `managedCheckpoints(true)`.

## Configure transactional checkpoints

Use the same writer `DataSource` instance for the saver, the blob store, and any parent and child savers that may fork together. Across application instances, use the same database, compatible serializers and delta readers, and a stable blob namespace. Set the MySQL and Connector/J `max_allowed_packet` limits to accommodate the largest individual body and its encoding overhead. See [MySQL packet limits](https://dev.mysql.com/doc/refman/8.0/en/packet-too-large.html).

```java
import com.alibaba.cloud.ai.graph.CompileConfig;
import com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig;
import com.alibaba.cloud.ai.graph.checkpoint.savers.mysql.CreateOption;
import com.alibaba.cloud.ai.graph.checkpoint.savers.mysql.MysqlCheckpointBlobStore;
import com.alibaba.cloud.ai.graph.checkpoint.savers.mysql.MysqlSaver;

var saver = MysqlSaver.builder()
        .dataSource(dataSource)
                .createOption(CreateOption.CREATE_NONE)
        .build();
var blobs = new MysqlCheckpointBlobStore(dataSource, "support-workflow");
var config = CompileConfig.builder()
        .saverConfig(SaverConfig.builder().register(saver).build())
        .checkpointBlobStore(blobs)
        .externalizeCheckpointKeys("documents", "messages")
        .checkpointDeltaKeys("messages")
        .untrackedCheckpointKeys("requestHandle")
        .build();
```

Nodes keep using `state.value(...)` and their existing `KeyStrategy`. `MessageIdStrategy` supports updates and deletions by ID. Retain the blob store, namespace, and historical delta readers when changing the key selection. A cold resume that does not access an offloaded value leaves its body unread. Supply untracked keys again on resume and omit them from durable `Send` inputs.

## Upgrade and activate

1. **Provision the schema.** Use a migration account with `CREATE_IF_NOT_EXISTS`. For an existing schema, add `managedCheckpoints(true)` to install the write guard before cutover. Existing tables must use InnoDB. The migration adds columns, reference tables, and triggers. Check the binary-log rules for trigger creation and allow a maintenance window for DDL. Start application instances with `CREATE_NONE` after provisioning. See [MySQL stored program binary logging](https://dev.mysql.com/doc/refman/8.0/en/stored-programs-logging.html).
2. **Upgrade readers and writers.** Ensure readers support `checkpoint-v1` before switching the writer generation for each thread. Roll out the transactional saver configuration and drain earlier writes, executions, and archival jobs. Keep the serializer compatible with existing checkpoints.
3. **Activate transactional writes.** Call `saver.activateManagedCheckpointWrites()` on the schema. This one-way operation drains in-flight checkpoint writes and rejects subsequent writes from savers without transactional mode. Bare-state records remain readable. Roll out offloading and delta writes by key after activation. Any application rollback must continue using a build that supports transactional writes.

## Concurrent recovery, archives, and collection

- A database execution lease coordinates each `threadId`. An overlapping recovery is rejected and can be retried after the active run finishes. Forks use the exact child checkpoint selected by the parent checkpoint. Fork checkpoints, bodies, and reference changes commit in one transaction.
- `saver.release(config)` returns the checkpoints archived by that operation. Their body references remain live. After activating transactional writes, call `saver.pruneArchivedThreads(retention, batchSize)` only under an explicit retention policy. It skips archives with unknown archive times and child archives referenced by retained parents.
- Body GC observes by default. Active, paused, historical, and archived checkpoints and valid read leases protect bodies. After reviewing candidates and retention, call `blobs.setDeletionEnabled(true)` for the namespace. Deletion requires an orphan mark and a second check after the grace period. Call `setDeletionEnabled(false)` to return to observation.

Run `collectGarbage(grace, batchSize)` directly or use `scheduleGarbageCollection(interval, grace, batchSize)` and dispose of the schedule when the application stops. Lazy snapshots have a configurable read lease that defaults to 15 minutes. Reload a checkpoint after its snapshot lease expires. Use `spring.ai.alibaba.checkpoint.resume.blob.reads`, `spring.ai.alibaba.checkpoint.resume.blob.bytes`, and `spring.ai.alibaba.checkpoint.blob.gc.*` to check cold recovery and collection.
