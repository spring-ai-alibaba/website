---
title: "Oracle checkpoints"
description: "Enable transactional Oracle checkpoints, recover existing state, and manage offloaded bodies, forks, and collection."
---

# Oracle checkpoints

When upgrading from 2.1.0.0, follow the [rolling upgrade guide](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade) first. The storage marker selects the write mode for existing data.

Graph Core supports transactional checkpoints on Oracle Database 23ai, verified with Oracle Database Free 23.7. With transactional mode enabled, one transaction publishes `checkpoint-v1`, offloaded bodies, delta references, and parent-to-child checkpoint links. Existing inline configurations remain available. Upgraded savers read published bare-state checkpoints with the existing serializer compatibility checks.

## Configure transactional checkpoints

Use the same writer `DataSource` instance for the parent saver, child savers that may fork with it, and the blob store. Across application instances, use the same schema, compatible serializers and historical delta reducers, and a stable blob namespace. Start the application with `CREATE_NONE` after provisioning the schema.

```java
import com.alibaba.cloud.ai.graph.CompileConfig;
import com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig;
import com.alibaba.cloud.ai.graph.checkpoint.savers.oracle.CreateOption;
import com.alibaba.cloud.ai.graph.checkpoint.savers.oracle.OracleCheckpointBlobStore;
import com.alibaba.cloud.ai.graph.checkpoint.savers.oracle.OracleSaver;

var saver = OracleSaver.builder()
        .dataSource(dataSource)
                .createOption(CreateOption.CREATE_NONE)
        .build();
var blobs = new OracleCheckpointBlobStore(dataSource, "support-workflow");
var config = CompileConfig.builder()
        .saverConfig(SaverConfig.builder().register(saver).build())
        .checkpointBlobStore(blobs)
        .externalizeCheckpointKeys("documents", "messages")
        .checkpointDeltaKeys("messages")
        .untrackedCheckpointKeys("requestHandle")
        .build();
```

Nodes keep using `state.value(...)` and the existing `KeyStrategy`. Keep the blob store and historical reducers when disabling delta writes for a key. A cold resume that reads only other keys leaves offloaded bodies unread. Supply untracked values again on resume and omit them from persisted `Send` inputs.

## Migrate and activate

1. **Provision the schema.** Run one migration instance with `CREATE_IF_NOT_EXISTS`. For an existing schema, add `managedCheckpoints(true)` to install the write guard before cutover. The account needs permission to create tables, indexes, a sequence, and a trigger in the target schema. The migration backfills checkpoint order using `saved_at` and breaks ties with the checkpoint ID. Existing state and archives are retained. Allow a DDL maintenance window and check for duplicate active thread names.
2. **Upgrade readers and writers.** Ensure readers support `checkpoint-v1` before switching each thread's writer generation. Keep serializers compatible, enable transactional mode for writers, and drain earlier executions, saves, and archival jobs.
3. **Activate transactional writes.** Call `saver.activateManagedCheckpointWrites()`. The operation waits for in-flight writes and then rejects checkpoint writes from earlier savers. This transition is one way. A rolled-back application must continue using a build that supports transactional writes. After activation, roll out offloading and deltas by key.

## Recovery, forks, and collection

- A database execution lease coordinates overlapping restores for each thread. A retry reads the current checkpoint. Historical forks use the exact child selected by the parent, and fork checkpoints, bodies, and references commit together.
- `saver.release(config)` returns the checkpoint list archived in that transaction. Archives continue to protect bodies. Once managed writes are active, call `pruneArchivedThreads(retention, batchSize)` under an explicit retention policy. It skips records with unknown archive times and child archives referenced by retained parents.
- Body GC observes by default. Oracle transaction locks coordinate collection with publication and read protection. Enable physical deletion for a namespace with `blobs.setDeletionEnabled(true)` in an activated schema. GC applies a grace period and rechecks references and read leases before deletion. Call `setDeletionEnabled(false)` to return to observation. See [Oracle transaction locking](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/transaction-processing-and-control.html).

Run `collectGarbage(grace, batchSize)` directly or use `scheduleGarbageCollection(interval, grace, batchSize)` and dispose of it when the application stops. Lazy reads use a configurable 15-minute snapshot lease by default. Reload a checkpoint after its lease expires. Monitor `spring.ai.alibaba.checkpoint.resume.blob.reads`, `spring.ai.alibaba.checkpoint.resume.blob.bytes`, and `spring.ai.alibaba.checkpoint.blob.gc.*`.
