---
title: "MySQL 检查点"
description: "启用 MySQL 事务检查点，按键外置正文和增量，并安全处理恢复、分叉与回收。"
---

# MySQL 检查点

从 2.1.0.0 升级时，请先按[滚动升级指南](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade)部署桥接版。存量写入模式由存储侧标记决定。

包含本功能的 Graph Core 构建可以让 `MysqlSaver` 在 MySQL 8.0 InnoDB 上原子保存 `checkpoint-v1`、正文和引用。升级后的 saver 可直接读取已发布的裸 state，已有检查点无需重写。已有表在兼容期继续写裸 state；新表默认托管。

## 配置事务模式

让 saver 和 blob store 使用同一个写端 `DataSource` 实例。暂停后可能一起分叉的父图和子图也要共用该实例。部署到多个应用实例时，让它们连接同一个数据库并使用相同的序列化器、稳定的 blob namespace 和兼容的 Delta reducer。数据库与 Connector/J 的 `max_allowed_packet` 都要容纳最大的单个正文及编码开销。参见 [MySQL 数据包文档](https://dev.mysql.com/doc/refman/8.0/en/packet-too-large.html)。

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

业务节点继续使用 `state.value(...)` 和原有的 `KeyStrategy`。`MessageIdStrategy` 支持按 ID 更新和删除。切换键选择时保留原 blob store、namespace 和历史 reducer，已有的增量仍然可以恢复。只读其他键时，冷恢复不会加载外置正文。临时键由恢复输入重新提供，持久化 `Send` 不能携带它们。

## 升级和切换

1. **初始化 schema。** 使用迁移账号初始化。新库使用 `CREATE_IF_NOT_EXISTS`，存量 schema 通过 `managedCheckpoints(true)` 和 `CREATE_IF_NOT_EXISTS` 安装写入保护，再单独执行切换。已有库必须使用 InnoDB。初始化会添加列、引用表和触发器，请为 DDL 留出窗口。触发器的创建权限受数据库的二进制日志配置影响，应用运行账号可使用已迁移的 schema 和 `CREATE_NONE`。参见 [MySQL 触发器二进制日志规则](https://dev.mysql.com/doc/refman/8.0/en/stored-programs-logging.html)。
2. **升级读写方。** 先确认读端均可读取 `checkpoint-v1`，再切换同一线程的写方。把持久化执行升级到事务模式，并排空旧版写入和归档任务。中断恢复和历史保留期间继续使用原有序列化器。
3. **激活事务写入。** 在同一 schema 上调用 `saver.activateManagedCheckpointWrites()`。这是单向切换，数据库会等待在途检查点写入并拒绝后续未使用事务模式的检查点写入。已有裸 state 继续可读。切换后按键灰度启用外置和 Delta，应用回退版本也必须支持事务写入。

## 并发恢复、归档和回收

- 同一个 `threadId` 由数据库执行租约协调。同一线程的重叠恢复会被拒绝，前一次执行结束后可重新提交。历史分叉绑定父检查点当时的子检查点，父子写入和正文引用在同一个事务中提交。
- `saver.release(config)` 返回被归档的检查点清单。归档仍引用正文。激活事务写入后，只有明确设定保留策略时才调用 `saver.pruneArchivedThreads(retention, batchSize)`。该方法跳过归档时间未知的记录和仍有保留父检查点引用的子归档。
- 正文 GC 默认只观测。活动、暂停、历史、归档检查点和有效读取租约都保护正文。确认候选和保留策略后，可在激活事务写入的 schema 内按 namespace 调用 `blobs.setDeletionEnabled(true)`。物理删除需先标记候选，再经过宽限期复查。调用 `setDeletionEnabled(false)` 恢复仅观测模式。

使用 `collectGarbage(grace, batchSize)` 手动运行，或用 `scheduleGarbageCollection(interval, grace, batchSize)` 调度并在应用关闭时释放调度对象。延迟读取视图的默认租期为 15 分钟，可用 blob store 的构造参数调整。视图过期后重新查询检查点。观察 `spring.ai.alibaba.checkpoint.resume.blob.reads`、`spring.ai.alibaba.checkpoint.resume.blob.bytes` 及 `spring.ai.alibaba.checkpoint.blob.gc.*`，验证冷恢复和回收行为。
