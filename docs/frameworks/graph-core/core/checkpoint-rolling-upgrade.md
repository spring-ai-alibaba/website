---
title: "检查点 2.1.x 滚动升级"
description: "从 2.1.0.0 的裸 state 安全切换到 checkpoint-v1。"
---

# 检查点 2.1.x 滚动升级

已有的 2.1.0.0 存储首次由桥接版接管时默认继续写裸 state。存量升级和切换可使用同一个应用版本。等待旧实例退出后，再由一项迁移任务写入该存储的托管标记。每个检查点仅有一条写入路径。

此流程适用于包含桥接能力的 Graph Core 构建。使用相同的序列化器，保留检查点、归档及外置正文的备份。

## 先滚动升级，后切换

1. **部署桥接版。** 保持同一个 `threadId` 由一个执行方处理。兼容期的写入沿用已发布的格式和存储位置。旧版的应用进程本地缓存可能仍保存先前的线程头。跨实例查询时，支持缓存配置的旧 JDBC 或文件 Saver 可设 `maxCachedThreads(0)`。将依赖新版运行时元数据的流程留到切换后。
2. **排空旧执行和写入。** 停止旧实例的执行、写入、归档和裁剪任务，并阻止旧实例接收这些请求。对仍能直接连接存储的旧进程，撤销其写入权限或在访问层隔离它们，尤其是与托管模式共用表的 JDBC 后端。
3. **执行存储切换。** 由一个迁移任务调用下表中的方法。等待成功后再恢复业务流量。对于 MySQL、Oracle、MongoDB、Redis 和文件 Saver，重新构建 Saver 并重新编译图，让各实例读取已提交的标记。滚动重启应用同样可以刷新模式。
4. **逐步启用按键能力。** 验证旧线程恢复、历史分叉和暂停恢复。外置正文、Delta、UntrackedValue 仍逐键开启。GC 默认只观测，归档裁剪和正文删除分别配置。

| Saver | 默认选择和切换 |
| --- | --- |
| PostgreSQL | 新 schema 默认写 `checkpoint-v1`。初始化已发布的 schema 时进入裸 state 兼容期。使用 `activateCheckpointV1Writes()` 完成单向切换。切换后触发器拒绝裸 state 的插入和更新。 |
| MySQL、Oracle | 新建检查点表时默认初始化并激活托管模式。存量表先由迁移账号用 `managedCheckpoints(true)` 和 `CREATE_IF_NOT_EXISTS` 安装 schema 和写入保护，再调用 `activateManagedCheckpointWrites()`。运行账号可以使用 `CREATE_NONE`。切换后触发器拒绝旧格式的插入和更新。 |
| MongoDB、Redis | 受支持的 MongoDB 副本集和 Redis 单主在没有旧检查点数据时可初始化为托管。存量通过 `activateManagedCheckpointWrites()` 保存一个隔离的旧数据快照，然后发布托管标记。Redis 托管要求 `noeviction`，Saver TTL 为 `-1`。 |
| 文件 | 支持原子替换和目录同步的本机文件系统，在新目录中默认托管。存量使用 `activateManagedCheckpointWrites()` 保存旧文件的快照，然后发布托管标记。使用同一真实目录并保留锁文件。 |
| 内存 | 新的 `MemorySaver` 默认托管。内存内容只在同一 Saver 实例内可用，无需迁移。 |

MongoDB、Redis 和文件在切换阶段需要空间保存一份可识别的旧历史。原集合、键和文件原样保留。切换后新版只从标记选定的快照导入旧数据，迟到的旧写入不会进入托管历史。已丢失映射的旧归档和自定义正文引用仍需单独迁移。Redis Cluster 继续沿用其已有能力范围，本期托管模式适用于单主。

## 回退和验收

切换前，2.1.0.0 可以继续读取桥接版已写入的裸 state。切换后，用支持托管读写的应用构建回退。只恢复到旧二进制时，以切换前的备份为恢复点。

验收时，先用 2.1.0.0 检查桥接版写出的最新进度，再切换并用新版验证旧历史及新进度。冷恢复跳过一个 10 MiB 外置键时，`spring.ai.alibaba.checkpoint.resume.blob.reads` 与 `spring.ai.alibaba.checkpoint.resume.blob.bytes` 应为零。读取该键会按需加载正文。
