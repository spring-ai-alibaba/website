---
title: "MongoDB 副本集检查点"
description: "按键外置正文和增量，恢复旧检查点并安全处理并发、分叉及正文回收。"
---

# MongoDB 副本集检查点

从 2.1.0.0 升级时，请先按[滚动升级指南](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade)部署桥接版。存量写入模式由存储侧标记决定。

MongoDB 事务检查点已用 MongoDB 7.0 副本集验证。进入托管模式后，saver 按检查点保存 `checkpoint-v1`，同一事务提交内联状态、外置正文、Delta 引用和父子检查点链接。读取使用 `snapshot`，提交使用 `majority`。业务节点继续用 `state.value(...)` 和原有 `KeyStrategy`。 [MongoDB 事务](https://www.mongodb.com/docs/manual/core/transactions/)

## 配置

将 saver 和 blob store 绑定到同一个 `MongoClient` 实例和数据库。可能一起分叉的父图和子图也需要使用同一个实例。多个应用实例可以各自持有客户端，连接同一副本集和数据库，并使用一致的序列化器、稳定的 blob namespace 和兼容的历史 Delta reducer。高可用部署使用带副本集名称和多个成员地址的连接串。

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

冷恢复只访问其他键时，不查询外置正文。正文按 4 MiB 分块保存，单个检查点的元数据和内联状态仍受 BSON 文档大小限制。保留历史 reducer 和 blob store，停用某个键的增量写入后仍可读取已有增量。恢复时通过输入重新提供临时值，持久化 `Send` 的输入不携带临时键。 [BSON 文档大小限制](https://www.mongodb.com/docs/manual/reference/limits/#bson-document-size)

## 迁移已有检查点

1. 启用前备份检查点数据库。使用同一个数据库和序列化器，并准备有权创建集合、索引及读写检查点数据的账号。托管模式使用独立集合。
2. 排空旧版 MongoSaver 的执行、写入和归档。调用 `activateManagedCheckpointWrites()`，再重新构建 Saver。应用将从冻结的旧集合快照导入。
3. 新版可直接读取已发布的裸 state。线程首次发生托管写入时，会在同一事务内复制可识别的旧检查点历史，保留顺序和 ID。旧集合保留原样。旧 saver 已丢失映射的更早归档仍留在旧集合，通过另行迁移才能纳入托管历史。已经使用自定义正文存储的旧历史需要单独迁移正文和引用。
4. 先验证冷恢复、并行暂停、分叉和主节点切换，再逐键开启外置和 Delta。切换后的应用回退版本也应继续使用托管模式和原数据库。

## 分叉、归档与正文回收

同一线程的重叠恢复由数据库执行租约协调。过期执行无法提交，重试会读取当前检查点。历史分叉绑定确切的子检查点，父子写入、正文和引用要么全部提交，要么全部回滚。

`saver.release(config)` 返回同一事务中归档的检查点清单。归档继续保留正文引用。设定保留策略后，可用 `saver.pruneArchivedThreads(retention, batchSize)` 分批裁剪。它会跳过归档时间未知的记录和仍被保留父检查点引用的子归档。

GC 默认只观测。它会记录候选并清理过期的读取租约。明确开启某个 namespace 的物理删除后，候选经过宽限期，并在删除前复查检查点引用和读取租约。GC 只管理此模式写入的正文。发布、加读取保护和删除会更新同一版本的元数据，以检测并发冲突。 [MongoDB 事务写冲突](https://www.mongodb.com/docs/manual/core/transactions-production-consideration/#in-progress-transactions-and-write-conflicts)

通过 `collectGarbage(grace, batchSize)` 手动运行，或通过 `scheduleGarbageCollection(interval, grace, batchSize)` 调度。确认候选和保留策略后，可调用 `blobs.setDeletionEnabled(true)` 开启删除，设为 `false` 恢复观测。延迟读取视图默认租期为 15 分钟。租约过期后重新查询检查点。

恢复可查看 `spring.ai.alibaba.checkpoint.resume.blob.reads` 和 `spring.ai.alibaba.checkpoint.resume.blob.bytes`，回收可查看 `spring.ai.alibaba.checkpoint.blob.gc.*`。
