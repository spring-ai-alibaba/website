---
title: "MongoDB replica set checkpoints"
description: "Offload state by key, recover legacy checkpoints, and manage concurrent restores, forks, and body collection."
---

# MongoDB replica set checkpoints

When upgrading from 2.1.0.0, follow the [rolling upgrade guide](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade) first. The storage marker selects the write mode for existing data.

Transactional checkpoints were verified on MongoDB 7.0 replica sets. When enabled, the saver stores one `checkpoint-v1` record per checkpoint and publishes inline state, offloaded bodies, delta references, and parent-to-child links in one transaction. Transactions use `snapshot` reads and `majority` commits. Nodes keep using `state.value(...)` and their existing `KeyStrategy`. [MongoDB transactions](https://www.mongodb.com/docs/manual/core/transactions/)

## Configure the saver

Bind the saver, the blob store, and any parent and child savers that may fork together to the same `MongoClient` instance and database. Application instances may use separate clients to the same replica set and database. Keep serializers and historical delta reducers compatible and use a stable blob namespace. In highly available deployments, include the replica set name and multiple member addresses in the connection string.

```java
import com.alibaba.cloud.ai.graph.CompileConfig;
import com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig;
import com.alibaba.cloud.ai.graph.checkpoint.savers.mongo.MongoCheckpointBlobStore;
import com.alibaba.cloud.ai.graph.checkpoint.savers.mongo.MongoSaver;

var saver = MongoSaver.builder()
        .client(mongoClient)
        .databaseName("check_point_db")
        .build();
var blobs = new MongoCheckpointBlobStore(mongoClient, "check_point_db", "support-workflow");
var config = CompileConfig.builder()
        .saverConfig(SaverConfig.builder().register(saver).build())
        .checkpointBlobStore(blobs)
        .externalizeCheckpointKeys("documents", "messages")
        .checkpointDeltaKeys("messages")
        .untrackedCheckpointKeys("requestHandle")
        .build();
```

A cold resume that reads only other keys leaves offloaded bodies unread. Bodies are stored in 4 MiB chunks. The metadata and inline state in each checkpoint remain subject to the BSON document size limit. Keep the blob store and historical reducers when disabling delta writes for a key. Supply untracked values again on resume and omit them from durable `Send` inputs. [BSON document size limit](https://www.mongodb.com/docs/manual/reference/limits/#bson-document-size)

## Migrate existing checkpoints

1. Back up the checkpoint database. Use the same database and serializer, with permissions to create collections and indexes and to read and write checkpoint data. Managed mode uses separate collections.
2. Drain old MongoSaver runs, writes, and archival jobs before switching to `managedCheckpoints(true)`. Earlier savers write to the legacy collections. After switching a set of threads, use managed writers for those threads.
3. The new saver reads published bare-state checkpoints. A thread's first managed mutation copies identifiable legacy history in the same transaction, preserving order and IDs. Legacy collections remain intact. Older archive generations whose mapping was lost in the legacy saver require a separate migration before they can join managed history. Legacy checkpoints with references to a custom blob store also need a separate migration of bodies and references.
4. Verify cold recovery, parallel pauses, forks, and primary failover before rolling out offloading and deltas by key. Any application rollback should retain managed mode and the same database.

## Forks, archives, and body collection

A database execution lease coordinates overlapping restores for each thread. An expired execution cannot commit. Retrying loads the current checkpoint. Historical forks bind the exact child checkpoints. Parent and child records, bodies, and references commit or roll back together.

`saver.release(config)` returns the checkpoint list archived in that transaction. Archives continue to protect body references. Under an explicit retention policy, use `saver.pruneArchivedThreads(retention, batchSize)`. It skips archives with unknown archive times and child archives still referenced by retained parents.

GC observes by default. It marks candidates and cleans up expired read leases. With physical deletion enabled for a namespace, GC waits for the grace period and rechecks references and leases before removing a version. GC handles bodies written in managed mode. Publication, read protection, and deletion update the same version metadata, so conflicting transactions cannot silently race. [MongoDB transaction write conflicts](https://www.mongodb.com/docs/manual/core/transactions-production-consideration/#in-progress-transactions-and-write-conflicts)

Run `collectGarbage(grace, batchSize)` directly or schedule it with `scheduleGarbageCollection(interval, grace, batchSize)`. After reviewing candidates and retention, call `blobs.setDeletionEnabled(true)` for the namespace. Set it to `false` to return to observation. Lazy views have a 15-minute read lease by default. Reload a checkpoint after its lease expires.

Monitor `spring.ai.alibaba.checkpoint.resume.blob.reads` and `spring.ai.alibaba.checkpoint.resume.blob.bytes` for recovery and `spring.ai.alibaba.checkpoint.blob.gc.*` for collection.
