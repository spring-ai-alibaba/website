---
title: "PostgreSQL 检查点"
description: "按键外置状态、记录增量、配置运行时临时值，并恢复历史和并行分支。"
---

# PostgreSQL 检查点

Graph Core 可以按顶层 state 键选择检查点的存储方式。节点仍用 `state.value(...)` 读取状态，通过返回更新交给原有 `KeyStrategy` 合并。外置、增量和临时值均按键显式开启。

本页需要包含对应 API 的 Graph Core 构建。已发布的 `2.1.0.0` 依赖不包含本页新增的检查点 API。已有数据库请先完成 [PostgreSQL 检查点迁移与运维](postgresql-checkpoint-migration.md) 中的切换步骤。

| 配置 | 使用场景 | 检查点记录 |
| --- | --- | --- |
| 默认 | 需要持久化的普通状态 | 内联状态 |
| `externalizeCheckpointKeys(...)` | 文档、检索结果等大对象 | 正文版本引用，访问值时读取 |
| `checkpointDeltaKeys(...)` | 消息历史或其他可重放的更新 | 基线及有序增量的版本引用 |
| `untrackedCheckpointKeys(...)` | 连接句柄、运行上下文、可重建缓存 | 仅在当前运行中可用，恢复时重新提供或重建 |

## 配置保存器和外置键

让 `PostgresSaver` 和 `PostgresCheckpointBlobStore` 使用同一个 `DataSource` 实例。同一批持久化线程的所有读写方需要使用一致的序列化器、数据库 schema 和稳定的 blob namespace。下面的 `dataSource` 和 `meterRegistry` 由应用提供。生产环境完成 schema 初始化后，应用使用 `CREATE_NONE` 启动。

```java
import java.time.Duration;
import java.util.Map;
import com.alibaba.cloud.ai.graph.CompileConfig;
import com.alibaba.cloud.ai.graph.StateGraph;
import com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig;
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.CreateOption;
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.PostgresCheckpointBlobStore;
import com.alibaba.cloud.ai.graph.checkpoint.savers.postgresql.PostgresSaver;
import com.alibaba.cloud.ai.graph.state.strategy.MessageIdStrategy;
import com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy;

var saver = PostgresSaver.builder()
        .datasource(dataSource)
        .createOption(CreateOption.CREATE_NONE)
        .build();
var blobs = new PostgresCheckpointBlobStore(
        dataSource, "support-workflow", meterRegistry, Duration.ofMinutes(10));
var checkpointConfig = CompileConfig.builder()
        .saverConfig(SaverConfig.builder().register(saver).build())
        .checkpointBlobStore(blobs)
        .externalizeCheckpointKeys("documents", "messages")
        .checkpointDeltaKeys("messages")
        .untrackedCheckpointKeys("requestHandle")
        .build();

var definition = new StateGraph(() -> Map.of(
        "documents", new ReplaceStrategy(),
        "messages", new MessageIdStrategy()));
// 按现有方式添加节点和边后调用 definition.compile(checkpointConfig)。
```

读取检查点 ID、枚举状态键或恢复后只访问其他键时，外置正文保持未读取。调用 `state.value("documents")`、迭代值、序列化整个 state 或执行需要旧值的合并会读取正文。恢复的正文读取次数和字节数可用 [Micrometer 指标](postgresql-checkpoint-migration.md#collection-metrics) 核对。

从外置配置中移除某个键后，未改变的历史正文引用仍然保留，并继续按需读取。该键的新值按普通键写入。保留原 blob store 和 namespace，直到需要恢复的检查点都不再引用它们。

## 按消息 ID 更新和删除

为同一条消息使用稳定的 `MessageIdStrategy.MESSAGE_ID`。下面两段是分别交给节点返回的更新。

```java
import java.util.Map;
import com.alibaba.cloud.ai.graph.state.RemoveMessage;
import com.alibaba.cloud.ai.graph.state.strategy.MessageIdStrategy;
import org.springframework.ai.chat.messages.UserMessage;

var updated = UserMessage.builder()
        .text("修改后的内容")
        .metadata(Map.of(MessageIdStrategy.MESSAGE_ID, "message-42"))
        .build();
Map<String, Object> replaceUpdate = Map.of("messages", updated);
Map<String, Object> deleteUpdate = Map.of("messages", new RemoveMessage("message-42"));
```

`MessageIdStrategy` 会在原位置更新已有 ID，或删除该 ID 对应的消息。增量支持 `MessageIdStrategy`、`AppendStrategy` 和实现 `CheckpointDeltaReducer` 的自定义策略。自定义策略必须能够按原始顺序确定性重放，状态和输入经过序列化往返后仍应产生等价结果。保留 reducer 的 ID 和版本，在替换策略时通过 `registerCheckpointDeltaReader(...)` 注册仍有历史引用的旧版本。

当前实现最多保留 8 段 reducer 增量，总计最多 1 MiB。超过上限、整值替换或无法安全重放的原地修改会生成新基线。关闭某个键的增量写入后，历史增量仍可按需恢复，前提是保留 blob store 和所需 reducer。只追加字符串列表时，`checkpointAppendDeltaKeys(...)` 可对 `AppendStrategy` 的外置键存储追加尾段，每个键只能选择一种增量方式。

## 暂停、恢复和分叉

- 使用 `graph.getPendingInterruption(thread)` 查询线程头的待处理审批。并行有多个暂停时，根据 `pendingInterruptions()` 选中对应项，并用 `RunnableConfig.Builder.addHumanFeedback(...)` 提交该中断的反馈。查询接口的线程访问权限由应用校验。
- 多节点并行分支在实际暂停时保存恢复所需的状态。即使保持 `taskCheckpoints(false)`，也能恢复或分叉这类暂停。已有记录的已完成任务会复用其持久化更新。需要在普通并行任务失败后复用已完成任务和派发计划时，显式开启 `taskCheckpoints(true)`。
- 使用 `graph.forkState(snapshot.config(), edits, null)` 基于指定历史检查点创建新分支，再用返回的配置继续。分叉使用父检查点绑定的子检查点。子检查点已归档时，仍可在保留策略允许的情况下用于分叉。PostgreSQL 父子 saver 必须共用 `DataSource`，父子写入在一个事务中完成。参见[时光旅行与检查点分支](../examples/time-travel.md)。

查询活动线程头可用 `lastStateOf(config)`。查询 PostgreSQL 历史可调用 `getStateHistoryPage(config, null, pageSize)`，后续在同一线程传入上页的 `nextBeforeSequence()`，直到返回 `null`。

## 重新提供运行时临时值

通过 `untrackedCheckpointKeys(...)` 配置的运行时临时值（UntrackedValue）可以持有不可序列化的进程内对象。运行态保留对象引用，检查点、任务恢复日志和中断快照会省略该键。该能力也适用于使用 `MemorySaver` 的图。

```java
var resume = thread.withResume();
graph.invoke(Map.of("requestHandle", recreatedHandle), resume);
```

审批恢复可使用携带反馈的配置，并用同样的输入方式提供临时值。暂停子分支可从当前父状态接收临时值，映射子图使用子图自己配置的键名。已完成任务的临时输出不会因恢复而重新生成，所需资源应由恢复输入或待执行节点提供。持久化 `Send` 的输入不能包含临时键，请传入可持久化的引用。

同一顶层键不能同时配置为临时值和外置值。启用临时策略会从历史和恢复视图中隐藏该键，既有记录仍按保留和回收策略处理。多实例切换此策略前应统一同一线程的键配置。业务日志和事件输出应单独管理临时值的可见性。
