---
title: "PostgreSQL checkpoints"
description: "Offload state by key, save reducer deltas, and resume or fork paused graphs."
---

# PostgreSQL checkpoints

Graph Core lets you choose how to persist each top-level state key. Nodes continue to read through `state.value(...)` and return updates to their existing `KeyStrategy`. Offloading, delta writes, and runtime-only values each require an explicit key selection.

Use a Graph Core build that includes these APIs. The published `2.1.0.0` artifact predates them. For an existing database, follow [PostgreSQL checkpoint migration and operations](postgresql-checkpoint-migration.md) before enabling these options.

| Configuration | Use | Checkpoint contents |
| --- | --- | --- |
| Default | Ordinary durable state | Inline values |
| `externalizeCheckpointKeys(...)` | Documents and other large values | Versioned references, loaded on access |
| `checkpointDeltaKeys(...)` | Message histories and other replayable updates | A base reference and ordered update references |
| `untrackedCheckpointKeys(...)` | Process-local handles, runtime context, or rebuildable caches | The key is available during the run and must be resupplied or rebuilt on resume |

## Configure the saver and external keys

Supply the same `DataSource` instance to `PostgresSaver` and `PostgresCheckpointBlobStore`. Keep the database schema, serializer, and blob namespace consistent across instances that share threads. In the following example, the application supplies `dataSource` and `meterRegistry`. Provision the schema before starting application instances with `CREATE_NONE`.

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
// Add your nodes and edges, then call definition.compile(checkpointConfig).
```

Reading the checkpoint ID, enumerating state keys, and resuming while accessing only other keys leave an external value unread. Reading its value, serializing the entire state, or merging updates with a reducer that needs the old value can load it. Use the [Micrometer metrics](postgresql-checkpoint-migration.md#collection-metrics) to measure body reads during resume.

Removing a key from external writes keeps its unchanged saved references lazy. New values for that key follow ordinary checkpoint storage. Keep the blob store and namespace available for as long as retained checkpoints use them.

## Update and remove messages by ID

Use a stable `MessageIdStrategy.MESSAGE_ID` for each message. These two updates can be returned separately by nodes.

```java
import java.util.Map;
import com.alibaba.cloud.ai.graph.state.RemoveMessage;
import com.alibaba.cloud.ai.graph.state.strategy.MessageIdStrategy;
import org.springframework.ai.chat.messages.UserMessage;

var updated = UserMessage.builder()
        .text("Revised message")
        .metadata(Map.of(MessageIdStrategy.MESSAGE_ID, "message-42"))
        .build();
Map<String, Object> replaceUpdate = Map.of("messages", updated);
Map<String, Object> deleteUpdate = Map.of("messages", new RemoveMessage("message-42"));
```

Delta writes support `MessageIdStrategy`, `AppendStrategy`, and custom `CheckpointDeltaReducer` implementations. A custom reducer must replay inputs in order deterministically and produce equivalent results after its state and inputs round-trip through serialization. Keep reducer identifiers and versions stable. Use `registerCheckpointDeltaReader(...)` to keep an older reducer version readable.

The writer compacts after eight reducer delta segments or 1 MiB of delta data. Whole-value replacement or a mutation that cannot be replayed safely creates a new base. Turning off delta writes preserves reads of stored deltas as long as their bodies and reducers remain available. `checkpointAppendDeltaKeys(...)` is a separate option for append-only string lists with `AppendStrategy`. Choose one delta option per external key.

## Resume and fork

- Read the head's pending approval with `graph.getPendingInterruption(thread)`. For parallel approvals, select the request from `pendingInterruptions()` and provide the feedback with `RunnableConfig.Builder.addHumanFeedback(...)`. The application authorizes access to the thread.
- A multi-node branch saves recovery state when it pauses, even with the default `taskCheckpoints(false)`. Resume and fork reuse completed tasks' durable writes. Turn on `taskCheckpoints(true)` to save dispatch and completed-task progress for recovery from ordinary task failures.
- Call `graph.forkState(snapshot.config(), edits, null)` and resume with the returned configuration. Forks use the exact child checkpoint recorded by that parent, including archived children retained for history. PostgreSQL parent and child savers need the same `DataSource` for the atomic fork.

Use `lastStateOf(config)` for the head. For history, start with `getStateHistoryPage(config, null, pageSize)` and pass its `nextBeforeSequence()` with the same thread until the cursor is `null`.

## Resupply runtime-only values

`untrackedCheckpointKeys(...)` configures runtime-only values (UntrackedValue). The run keeps them by reference, including values that cannot be serialized. Checkpoint state, task recovery records, and interruption snapshots omit these keys. The option also works with `MemorySaver`.

```java
var resume = thread.withResume();
graph.invoke(Map.of("requestHandle", recreatedHandle), resume);
```

Pass the value the same way when supplying approval feedback. Resuming branches can receive current parent values. A mapped subgraph uses its own configured key names. A completed task's runtime-only output is absent on cold resume, so supply it again or let a pending node rebuild it. A persisted `Send` rejects runtime-only keys in its inputs. Use a durable reference for those inputs.

A key cannot be both external and runtime-only. Enabling the runtime-only policy hides the key from history and resume views. Existing records remain subject to their retention policies. Keep the key policy consistent across instances serving the same thread and manage visibility in application logs and event output separately.
