---
title: "检查点升级与迁移"
description: "保留 2.1.0.0 的检查点，按步骤升级应用、切换写入并验证恢复。"
---

# 检查点升级与迁移

文档、检索结果和完整的对话历史会让每次保存的检查点越来越大，拖慢写入与恢复。要在已有应用中启用[大检查点优化](persistence.md#large-state)，可以按本页步骤升级，同时保留已保存的会话和待审批的流程。先将应用滚动升级到包含检查点桥接的构建，继续使用原来的数据和写入方式。所有实例升级后，再安排一次存储切换。同一个新版应用可以完成这两个阶段。

从 `2.1.0.0` 升级到 `2.1.0.1` 时，Graph Core 已包含检查点桥接。**全新部署**按[对应 Saver 的指南](persistence.md#choose-a-saver)配置，受支持的新存储默认写新版检查点（`checkpoint-v1`）。已有数据的部署在切换之前继续写旧格式。

## 先滚动升级，后切换

1. **备份并准备。** 备份检查点和归档，保留现有的数据库、目录、序列化器和 `threadId`。先在测试环境选一个等待审批的流程和一条历史较长的会话演练。PostgreSQL、MySQL 和 Oracle 的准备工作见下表，已有库用 `CREATE_IF_NOT_EXISTS`。
2. **升级所有读写实例。** 将应用的 Spring AI Alibaba BOM 或 Graph Core 依赖更新到 `2.1.0.1`。兼容期继续写旧格式（裸 state）。兼容期先保留现有的图配置，等切换后再启用新的持久化选项。用新版恢复一个旧流程，再用 `2.1.0.0` 检查该线程能读到桥接版保存的最新进度。让同一个 `threadId` 只交给一个执行方。旧 JDBC 或文件 Saver 如在跨实例查询中读到缓存的旧进度，可设置 `maxCachedThreads(0)`。
3. **暂停写入并切换。** 等待所有旧执行、桥接版兼容写入、归档和裁剪任务结束。阻止旧实例再执行写入，尤其是仍可直接操作 JDBC 表的旧账号。由一个迁移任务对该存储调用下表的方法。切换成功后开始写 `checkpoint-v1`。MySQL、Oracle、MongoDB、Redis、文件 Saver 的应用需重启，或重建 Saver 并重新编译图，然后恢复流量。
4. **验证，再开启按键功能。** 用新版恢复切换前暂停的流程，检查历史和新进度均可读取。业务上会从历史分叉的流程，也试一次分叉并继续运行。先在少量线程试用大键外置、增量或临时值。正文回收（GC）默认只观测，在确认归档保留策略前保持该设置。

## 各 Saver 的切换操作

| Saver | 存量数据怎么处理 |
| --- | --- |
| PostgreSQL | 用有建表权限的迁移账号初始化现有 schema，完成滚动升级后调用 `activateCheckpointV1Writes()`。[PostgreSQL 步骤](postgresql-checkpoint-migration.md) |
| MySQL、Oracle | 用迁移账号以 `managedCheckpoints(true)` 和 `CREATE_IF_NOT_EXISTS` 准备现有 schema；排空后调用 `activateManagedCheckpointWrites()`。[MySQL](mysql-checkpoint.md) · [Oracle](oracle-checkpoint.md) |
| MongoDB 副本集、Redis 单主、本地文件 | 备份并给旧历史副本预留空间。排空后调用 `activateManagedCheckpointWrites()`，新版会接续切换时保存的历史。[MongoDB](mongodb-checkpoint.md) · [Redis](redis-checkpoint.md) · [本地文件](local-checkpoint.md) |
| MemorySaver | 状态只属于当前进程中的 Saver 实例，没有跨重启的历史数据需要迁移。 |

只要保留原有数据和序列化配置，已发布的裸 state 可直接恢复。MongoDB、Redis 中失去原映射的旧归档，以及旧文件归档或自定义正文存储，需要单独盘点并按对应指南迁移。

## 回退和验收

- **切换前**可以回退到 `2.1.0.0`，通过兼容期写入的检查点继续运行。
- **切换后**应回退到支持托管读写的应用构建。必须使用 `2.1.0.0` 时，要从切换前的备份恢复。切换后产生的新进度不会出现在这份备份里。
- **验证大状态恢复**时，选一个有 10 MiB 外置正文的流程，重启应用后恢复一个用不到该键的节点。正文读取次数和字节数应为零。再访问该键，确认能读到原值。[查看指标](postgresql-checkpoint-migration.md#collection-metrics)
