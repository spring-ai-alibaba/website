---
title: "Oracle 检查点"
description: "启用 Oracle 事务检查点，恢复已有状态并管理外置正文、分叉和回收。"
---

# Oracle 检查点

从 2.1.0.0 升级时，请先按[滚动升级指南](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade)部署桥接版。存量写入模式由存储侧标记决定。

Graph Core 在 Oracle Database 23ai 上支持事务检查点，已用 Oracle Database Free 23.7 验证。开启事务模式后，同一个数据库事务保存 `checkpoint-v1`、外置正文、Delta 引用和父子检查点链接。已有内联配置可继续使用。新版 saver 可直接读取已发布的裸 state，并保留原有的序列化器校验。

## 启用事务检查点

父图、可能一起分叉的子图和 blob store 要使用同一个写端 `DataSource` 实例。不同应用实例连接同一 schema，并使用兼容的序列化器、稳定的 blob namespace 和历史 Delta reducer。完成下文的 schema 初始化后，应用使用 `CREATE_NONE` 启动。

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

节点继续使用 `state.value(...)` 和原有 `KeyStrategy`。停用某个键的 Delta 写入后，保留 blob store 和历史 reducer，以便恢复已有增量。冷恢复只访问其他键时不会加载外置正文。恢复时可通过输入重新提供临时值，持久化 `Send` 不携带临时键。

## 迁移和切换

1. **初始化 schema。** 由一个迁移实例使用 `CREATE_IF_NOT_EXISTS`。在存量 schema 上同时使用 `managedCheckpoints(true)` 安装写入保护。账号需能在目标 schema 建表、索引、序列和触发器。初始化按原 `saved_at` 回填检查点顺序，时间相同的旧行用检查点 ID 确定顺序。迁移保留已有状态及归档。安排 DDL 窗口，并检查是否存在重复的活动线程名。
2. **升级读写方。** 确认读端支持 `checkpoint-v1`，再把每个线程的写入方切换到事务模式。保持原序列化器，排空旧实例的执行、写入和归档任务。
3. **激活事务写入。** 调用 `saver.activateManagedCheckpointWrites()`。切换会等待在途检查点写入，之后触发器拒绝旧版检查点写入。这是单向切换，回退的应用也必须支持事务写入。切换后可按键灰度开启外置和 Delta。

## 恢复、分叉和回收

- 同一线程的重叠恢复由数据库执行租约协调。重试会读取当前检查点。历史分叉使用父检查点选定的确切子检查点，父子检查点、正文和引用一起提交。
- `saver.release(config)` 返回同一事务中归档的检查点清单。归档仍保留正文引用。激活事务写入后，只在设有归档保留策略时调用 `pruneArchivedThreads(retention, batchSize)`。该操作跳过归档时间未知的旧记录，以及仍有父检查点引用的子归档。
- GC 默认只观测。Oracle 事务锁协调正文回收、提交和读取保护。确认候选和保留策略后，可在已激活的 schema 内按 namespace 调用 `blobs.setDeletionEnabled(true)`。候选经过宽限期后，删除前会重新核对引用和读取租约。设为 `false` 可回到观测模式。参见 [Oracle 事务锁](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/transaction-processing-and-control.html)。

可以直接调用 `collectGarbage(grace, batchSize)`，也可以通过 `scheduleGarbageCollection(interval, grace, batchSize)` 调度，应用关闭时释放调度对象。延迟读取视图默认保留 15 分钟，可在 blob store 构造器中调整；租约过期后重新查询检查点。使用 `spring.ai.alibaba.checkpoint.resume.blob.reads`、`spring.ai.alibaba.checkpoint.resume.blob.bytes` 和 `spring.ai.alibaba.checkpoint.blob.gc.*` 核对恢复与回收行为。
