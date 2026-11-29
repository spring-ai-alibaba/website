---
title: "本地文件与内存检查点"
description: "在本地文件系统保存托管检查点，或用内存 Saver 测试相同的恢复协议。"
---

# 本地文件与内存检查点

从 2.1.0.0 升级时，请先按[滚动升级指南](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade)部署桥接版。存量写入模式由存储侧标记决定。

全新的目录和内存 Saver 默认使用托管模式。已有文件目录按滚动升级指南切换。检查点使用 `checkpoint-v1`，支持按顶层 Key 外置正文、记录 Delta，以及用 `untrackedCheckpointKeys` 声明运行时临时值。节点仍通过普通 state API 读写。恢复图时，只有访问外置 Key 才会读取它的正文。

| Saver | 适用范围 | 共享范围 |
| --- | --- | --- |
| `FileSystemSaver` | 单台机器上的本地持久化 | 同一真实目录的 JVM 通过文件锁协调 |
| `MemorySaver` | 协议测试、开发和单进程试验 | 共用同一个 Saver 对象。进程退出后数据消失 |

## 配置

```java
var saver = FileSystemSaver.builder()
    .targetFolder(Path.of("/var/lib/my-app/graph"))
    .build();

var blobs = saver.checkpointBlobStore("my-graph");
var config = CompileConfig.builder()
    .saverConfig(SaverConfig.builder().register(saver).build())
    .checkpointBlobStore(blobs)
    .externalizeCheckpointKeys("document", "messages")
    .checkpointDeltaKeys("messages")
    .untrackedCheckpointKeys("requestContext")
    .build();
```

`messages` 需要使用对应的 Delta 兼容策略。例如，按消息 ID 更新和删除使用 `MessageIdStrategy`。需要在测试中复用相同配置时，把 Saver 构造行换成 `MemorySaver.builder().build()`，并在恢复用的图中复用该实例。仅需托管的内联检查点时，可以省略正文存储和外置 Key 配置。历史若已有外置版本，读取相应字段仍需原正文存储和命名空间。

文件模式在 `targetFolder/.managed-checkpoints` 下写正文、checkpoint 状态和清单。各 JVM 必须用同一真实目录、兼容的 serializer 和相同的正文命名空间。文件系统需支持跨进程文件锁、同目录原子替换和目录同步。使用本机文件系统，保留整个目录及锁文件。共享网络文件系统和跨主机部署请选用具备事务支持的数据库 Saver。清单随历史元数据增长，每次发布重写清单，适合本地工作负载。执行进程异常退出时，同一 thread 的后续执行可能需要等待执行租约过期。

## 从已有文件迁移

1. 停止对目录写入的旧实例并备份整个目录。调用 `activateManagedCheckpointWrites()` 冻结旧文件，然后重新构建 Saver。
2. 已有活动 `thread-<id>.saver` 可以直接恢复，包括发布版的裸 state。第一次托管写入会在同一事务内导入该 thread 的活动历史。
3. 原 `.saver` 文件及 `-vN.saver` 历史备份原样保留。旧归档没有可靠的机器可读归属，因而需要从备份显式恢复。需要导入某个旧归档时，先确认对应的 thread，再将选定的归档复制到独立目录，命名为活动 `thread-<id>.saver`，用该目录恢复。
4. 写入托管 checkpoint 后，以托管目录为准。回退到旧 Saver 时只能从旧格式备份恢复，迁移后的更新仍保留在托管目录。

全新托管归档可通过指定历史 checkpoint 分叉。父 checkpoint 仍引用精确子 checkpoint 时，归档裁剪会保留该子版本。

## 归档与正文回收

使用 `saver.pruneArchivedThreads(retention, batchSize)` 显式裁剪已到期且未被父 checkpoint 引用的托管归档。托管模式使用该接口管理历史。`deleteFile(...)` 仅适用于旧文件模式。

初始状态下，`blobs.collectGarbage(grace, batchSize)` 记录候选与大小，正文继续可读。运营确认后可调用 `blobs.setDeletionEnabled(true)` 按命名空间开启删除。GC 在事务内再次检查 checkpoint 引用、有效快照读租约、宽限期及删除开关。指标与其他托管后端共用命名，例如 `spring.ai.alibaba.checkpoint.resume.blob.reads` 和 `spring.ai.alibaba.checkpoint.blob.gc.deleted.bytes`。迁移前遗留的 `.saver` 文件独立保留。
