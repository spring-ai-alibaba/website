---
title: "Redis 单主检查点"
description: "启用 Redis 单主事务检查点，按键外置正文并安全处理并发恢复、分叉和回收。"
---

# Redis 单主检查点

从 2.1.0.0 升级时，请先按[滚动升级指南](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade)部署桥接版。存量写入模式由存储侧标记决定。

托管模式已用 Redis 7.4 单主验证。检查点继续使用 `checkpoint-v1`，业务节点沿用 `state.value(...)` 和原有 `KeyStrategy`。检查点、正文版本、父子关系和引用计数通过一次原子发布提交。应用先读取并准备修改，由 Redis 校验所有依赖后再执行写入。 [Redis 事务与脚本](https://redis.io/docs/latest/develop/using-commands/transactions/)

## 配置

使用 Redisson 的 `useSingleServer()` 连接主节点。让 saver、blob store 和需要一起分叉的父子 saver 使用同一个 `RedissonClient` 实例。多实例应用可各自使用客户端，连接同一主节点和逻辑数据库，并使用一致的序列化器、稳定的 blob namespace 和兼容的历史 Delta reducer。

服务器须使用 `maxmemory-policy noeviction`，并允许初始化查询 `INFO`。检查点在进程重启后的持久性取决于 Redis 的持久化配置；需要重启恢复时启用 AOF，并按可接受的数据丢失范围配置同步策略。Redis Cluster 留到后续。 [Redis 持久化](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [Redis 淘汰策略](https://redis.io/docs/latest/develop/reference/eviction/)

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

启用后，检查点按记录存储。冷恢复只访问其他键时，不读取外置正文。停用某个键的增量写入后，保留 blob store 和历史 reducer，以便恢复已有增量。恢复时可通过输入重新提供临时值，持久化 `Send` 的输入不携带临时键。

## 迁移与保留

1. 备份 Redis，继续使用原逻辑数据库、键映射和序列化器。先排空旧 Saver 的执行、写入和归档，调用 `activateManagedCheckpointWrites()`，再重新构建 Saver。
2. 托管模式直接读取已发布的裸 state。线程首次发生托管写入时，在一次原子发布中复制可识别的历史并保留顺序和 ID。旧键保持原样。已经缺少映射的旧归档，以及使用自定义正文存储的旧历史，需要另外迁移。
3. 托管模式使用活动历史保留和显式归档裁剪。`ttl(...)` 的正值仍适用于旧的内联模式，托管模式使用默认的 `-1`。每次原子发布最多修改 3,000 个 Redis 键。单个线程的历史迁移、分叉或归档裁剪超出该上限时，该次操作会整体拒绝。

## 并发恢复、分叉和 GC

- 同一线程的恢复通过执行租约串行化，过期执行的提交会被拒绝。历史分叉使用父检查点绑定的确切子检查点。父子记录、正文和引用要么全部发布，要么整批失败。
- `saver.release(config)` 返回该次归档的清单。归档继续保留正文引用。设置保留策略后，可以调用 `saver.pruneArchivedThreads(retention, batchSize)`。归档时间未知或仍被父检查点引用的记录会继续保留。
- GC 默认只观测并标记候选。启用某个 namespace 的物理删除后，GC 会在宽限期后重新校验引用与有效读取租约。发布、读保护和删除通过同一个版本记录协调。调用 `blobs.setDeletionEnabled(false)` 可回到仅观测模式。

调用 `collectGarbage(grace, batchSize)` 可手动执行，也可以通过 `scheduleGarbageCollection(interval, grace, batchSize)` 调度。确认候选和保留策略后，可调用 `blobs.setDeletionEnabled(true)`。延迟读取视图默认租期为 15 分钟，过期后需重新查询检查点。

用 `spring.ai.alibaba.checkpoint.resume.blob.reads` 和 `spring.ai.alibaba.checkpoint.resume.blob.bytes` 核对冷恢复，用 `spring.ai.alibaba.checkpoint.blob.gc.*` 监控回收。
