---
title: "PostgreSQL 检查点迁移与运维"
description: "从裸 state 滚动切换到 checkpoint-v1，并配置归档保留、正文回收和监控。"
---

# PostgreSQL 检查点迁移与运维

从 2.1.0.0 升级时，请先按[滚动升级指南](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade)部署桥接版。存量写入模式由存储侧标记决定。

本指南针对包含 [PostgreSQL 检查点改造](postgresql-checkpoint.md) 的 Graph Core 构建。新版可直接恢复已发布的裸 state 检查点。切换后统一写 `checkpoint-v1`，已有记录无需按线程重写。版本识别使用存储层标记，业务 state 中的同名键仍按业务字段读取。

## 新库和已有库

**新库**可以在部署阶段用有 DDL 权限的连接初始化。只运行新版时默认写 `checkpoint-v1`。调用 `activateCheckpointV1Writes()` 可以在数据库侧明确拒绝旧格式写入。应用节点使用迁移好的 schema 并以 `CREATE_NONE` 运行。

```java
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.CreateOption;
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.PostgresSaver;

var migrationSaver = PostgresSaver.builder()
        .datasource(migrationDataSource)
        .createOption(CreateOption.CREATE_IF_NOT_EXISTS)
        .build();
```

**已有库**按下列顺序操作。所有步骤连接同一 schema，保留旧数据及当前的序列化配置。

1. **初始化并测量锁窗口。** 先在生产规模副本验证迁移时长，再用升级版 saver 初始化已有 schema。补齐检查点顺序列时，会按旧 `saved_at` 顺序回填，并持有 `GraphCheckpoint` 的独占锁。安排能容纳读写等待的窗口。已有库使用 `CREATE_IF_NOT_EXISTS`，`CREATE_OR_REPLACE` 会删除已有检查点表。
2. **进入裸 state 兼容期。** 在第一条 `checkpoint-v1` 写入前调用 `migrationSaver.prepareLegacyCheckpointWrites()`。升级后的实例仍写裸 state，普通编译子图可运行。外置、Delta、临时键策略以及要求持久化新运行时元数据的流程留到切换后开启。
3. **滚动更新实例。** 每个 `threadId` 在同一时刻只交给一代写入方。新版实例共享 PostgreSQL 执行租约，旧版实例不会取得该租约。完成读端升级并排空旧执行、写入及归档任务，再进入切换步骤。
4. **切换写格式。** 调用 `migrationSaver.activateCheckpointV1Writes()`。数据库等待在途检查点写入结束，切换为 `checkpoint-v1` 并拒绝后续旧格式写入。这一步是单向的。切换前可继续运行裸 state 兼容的应用版本，切换后的应用回退版本也必须能读写 `checkpoint-v1`。
5. **按键灰度。** 先选少量线程启用外置，再启用 Delta 或临时值。验证旧线程恢复、并行审批、历史分叉以及大键未被访问时的正文读取指标。正文回收保持观测，确认保留策略后再启用物理删除。

使用 MySQL 时，参见[事务模式的启用和切换](mysql-checkpoint.md)。其他持久化 saver 的升级读取路径也可识别已发布的裸 state。切换写入方前请完成读端升级并排空旧写入方。

## 多实例与开关

两台新版实例同时运行同一 `threadId` 时，由数据库租约协调，即使 Delta、外置键选择或任务检查点开关不同也一样。重叠的调用会在加载状态和运行节点前报错。当前执行结束后可以重新提交，下一次执行会从数据库读取最新状态。

不同实例仍需共享能读取既有版本的配置。保留相同的 blob store、namespace 和自定义 reducer 读取版本。同一线程应使用同一套临时键配置。暂停子图的 PostgreSQL 分叉要求父子 saver 共用同一 `DataSource` 实例，父子检查点、正文引用和链接在一个事务中提交。

## 历史、归档与正文回收

- `RunnableConfig.Builder.checkpointsNumRetained(n)` 配置活动线程历史保留。已保留的父检查点会保护它引用的子检查点，子线程因此可能保留超过普通上限的记录。
- `saver.release(config)` 归档活动线程。返回的 `Tag` 包含同一事务归档的检查点清单，归档仍保有正文引用。
- 归档默认保留。只有明确设置归档保留策略时才调度 `saver.pruneArchivedThreads(retention, batchSize)`。该方法在当前 schema 内分批处理，跳过归档时间未知的历史记录，以及仍被父检查点引用的子归档。
- 活动、暂停、历史和归档检查点的引用都会保护正文，Delta 的基线和全部引用段受到同样保护。活跃读取租约也会保护正文。延迟读取视图的默认租期为 10 分钟，可在 `PostgresCheckpointBlobStore` 构造器中调整。租约过期时重新查询检查点再访问正文。

正文 GC 默认只观测。观测会标记候选并清理过期读取租约，物理正文删除由数据库开关单独控制。应用可在生命周期内调度，同一 namespace 的多实例可以同时运行。下面的间隔、宽限期和批大小是示例值。

```java
import java.time.Duration;

var collection = blobs.scheduleGarbageCollection(
        Duration.ofMinutes(15), Duration.ofHours(24), 200);
// 应用关闭时调用 collection.dispose()。
```

有外部调度器时可调用 `blobs.collectGarbage(grace, batchSize)`。确认候选量和恢复指标符合实际保留策略后，按 namespace 显式调用 `blobs.setDeletionEnabled(true)`。调用 `blobs.setDeletionEnabled(false)` 可恢复仅观测模式，已删正文不会重新生成。

## 回收与恢复指标 {#collection-metrics}

将应用的 `MeterRegistry` 传给 blob store，按实际采集系统的命名规则查询以下 Micrometer 指标。

| 指标 | 用途 |
| --- | --- |
| `spring.ai.alibaba.checkpoint.resume.blob.reads`、`spring.ai.alibaba.checkpoint.resume.blob.bytes` | 查看每次恢复的正文读取量。用不访问大键的冷恢复验证两项为零。 |
| `spring.ai.alibaba.checkpoint.blob.read`、`spring.ai.alibaba.checkpoint.blob.read.bytes` | 查看正文读取耗时、结果和累计字节数。 |
| `spring.ai.alibaba.checkpoint.encoded.bytes`、`spring.ai.alibaba.checkpoint.blob.inserted.bytes` | 区分检查点编码大小和新写入正文的字节数。 |
| `spring.ai.alibaba.checkpoint.blob.gc` | 查看 GC 运行耗时及 `result` 标签。 |
| `spring.ai.alibaba.checkpoint.blob.gc.candidates`、`spring.ai.alibaba.checkpoint.blob.gc.candidate.bytes`、`spring.ai.alibaba.checkpoint.blob.gc.oldest.seconds` | 监控候选数量、字节数和最早候选年龄。 |
| `spring.ai.alibaba.checkpoint.blob.gc.deleted`、`spring.ai.alibaba.checkpoint.blob.gc.deleted.bytes` | 确认物理删除的数量和字节数。 |
| `spring.ai.alibaba.checkpoint.blob.references.failed`、`spring.ai.alibaba.checkpoint.blob.lease.expired` | 排查引用注册、读取固定和租约过期问题。 |
