---
title: "Redis single-primary checkpoints"
description: "Enable transactional Redis checkpoints with body offloading, safe concurrent recovery, forks, and collection."
---

# Redis single-primary checkpoints

When upgrading from 2.1.0.0, follow the [rolling upgrade guide](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade) first. The storage marker selects the write mode for existing data.

Managed checkpoints were verified on a single Redis 7.4 primary. Checkpoints use `checkpoint-v1`. Nodes keep using `state.value(...)` and their existing `KeyStrategy`. The saver publishes checkpoint records, body versions, child links, and reference counts in one atomic write after checking the dependencies inside Redis. [Redis transactions and scripting](https://redis.io/docs/latest/develop/using-commands/transactions/)

## Configure the saver

Connect to the primary with Redisson's `useSingleServer()`. Bind the saver, the blob store, and any parent and child savers that may fork together to the same `RedissonClient` instance. Workers may have separate clients to the same primary and logical database. Use compatible serializers and historical delta reducers and keep the blob namespace stable.

Set `maxmemory-policy noeviction` and allow the startup `INFO` checks. Recovery after a process restart depends on Redis persistence settings. Enable AOF when restart recovery is required and choose a sync policy that meets the acceptable loss window. Redis Cluster is outside this stage. [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [Redis eviction policies](https://redis.io/docs/latest/develop/reference/eviction/)

```java
import com.alibaba.cloud.ai.graph.CompileConfig;
import com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig;
import com.alibaba.cloud.ai.graph.checkpoint.savers.redis.RedisCheckpointBlobStore;
import com.alibaba.cloud.ai.graph.checkpoint.savers.redis.RedisSaver;

var saver = RedisSaver.builder()
        .redisson(redissonClient)
        .build();
var blobs = new RedisCheckpointBlobStore(redissonClient, "support-workflow");
var config = CompileConfig.builder()
        .saverConfig(SaverConfig.builder().register(saver).build())
        .checkpointBlobStore(blobs)
        .externalizeCheckpointKeys("documents", "messages")
        .checkpointDeltaKeys("messages")
        .untrackedCheckpointKeys("requestHandle")
        .build();
```

In managed mode, the saver stores one record per checkpoint. A cold resume that accesses only other keys leaves offloaded bodies unread. Keep the blob store and historical reducers when disabling delta writes for a key. Supply untracked values again on resume and omit them from persisted `Send` inputs.

## Migrate and configure retention

1. Back up Redis. Keep the logical database, key mapping, and serializer compatible. Drain old saver runs, writes, and archival jobs before switching those threads to managed writers.
2. Managed readers can restore published bare state. On a thread's first managed mutation, the saver copies identifiable history, preserving order and checkpoint IDs in one atomic publication. Legacy keys remain intact. Older archives with missing mappings and histories using a custom blob store require a separate migration.
3. Managed mode uses history retention and explicit archive pruning. Positive `ttl(...)` settings apply to the existing inline mode. Managed mode uses the default `-1`. Each atomic publication can modify up to 3,000 Redis keys. A migration, fork, or archive prune larger than this is rejected as a unit.

## Concurrent recovery, forks, and GC

- An execution lease coordinates overlapping restores for each thread and rejects stale commits. A historical fork uses the exact child checkpoints selected by its parent. All fork records, bodies, and references publish together.
- `saver.release(config)` returns the archive's checkpoint list. Archives continue to protect bodies. Call `saver.pruneArchivedThreads(retention, batchSize)` under an explicit policy. It skips archives with unknown timestamps and child archives referenced by retained parents.
- GC observes and marks candidates by default. After physical deletion is enabled for the namespace, collection rechecks references and active read leases after the grace period. Publication, read protection, and deletion coordinate through the same version record. Call `blobs.setDeletionEnabled(false)` to return to observation.

Run `collectGarbage(grace, batchSize)` directly or use `scheduleGarbageCollection(interval, grace, batchSize)`. After reviewing candidates and retention, enable deletion with `blobs.setDeletionEnabled(true)`. Lazy snapshots have a configurable 15-minute read lease by default. Reload a checkpoint after its lease expires.

Monitor `spring.ai.alibaba.checkpoint.resume.blob.reads` and `spring.ai.alibaba.checkpoint.resume.blob.bytes` for recovery, and `spring.ai.alibaba.checkpoint.blob.gc.*` for collection.
