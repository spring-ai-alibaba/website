---
title: "Local file and memory checkpoints"
description: "Persist managed checkpoints on a local filesystem or test the same protocol with an in-memory saver."
---

# Local file and memory checkpoints

When upgrading from 2.1.0.0, follow the [rolling upgrade guide](/docs/frameworks/graph-core/core/checkpoint-rolling-upgrade) first. The storage marker selects the write mode for existing data.

New file directories and memory savers default to managed mode. Follow the rolling upgrade guide for existing directories. Managed checkpoints use `checkpoint-v1` and support body offloading, delta recording, and untracked values on selected top-level keys. Node code keeps using the normal state API. Restoring a graph loads an offloaded body only when code accesses its key.

| Saver | Use | Sharing |
| --- | --- | --- |
| `FileSystemSaver` | Persistence on a single host | JVMs using the same real directory coordinate through file locks |
| `MemorySaver` | Protocol tests and single-process development | Graphs share one saver instance. Data disappears when the process exits |

## Configuration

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

Each delta key needs a compatible strategy. For message updates and deletions by ID, use `MessageIdStrategy`. To test the same configuration with memory, build with `MemorySaver.builder().build()` and reuse that instance in the restoring graph. For new inline-only checkpoints you can omit the blob store and offloading options. Keep the original store and namespace available when accessing already offloaded values.

The file saver writes checkpoint state, bodies, and a manifest under `targetFolder/.managed-checkpoints`. JVMs must use the same real directory, compatible serializers, and the same body namespace. Use a local filesystem with cross-process file locking, atomic replacement within a directory, and directory synchronization. Preserve the entire directory, including the lock file. Use a transactional database saver for cross-host deployments and shared network storage. Each publication rewrites the manifest, which grows with checkpoint metadata. After a process exits unexpectedly, a new execution of the same thread may have to wait for its execution lease to expire.

## Migrate existing files

1. Stop legacy writers and back up the entire directory. Call `activateManagedCheckpointWrites()` to freeze legacy files, then rebuild the saver.
2. Resume existing active `thread-<id>.saver` files directly, including released bare-state checkpoints. The first managed write imports that thread's active history as part of the same transaction.
3. Existing `.saver` files and `-vN.saver` backups are preserved. The old filename convention does not unambiguously identify which thread owns an archive. To import a selected backup, confirm the thread ID, copy the archive into a separate directory as an active `thread-<id>.saver` file, and restore from that directory.
4. After the application writes managed data, use the managed directory as the source of truth. Downgrading to the legacy saver restores only the legacy backup. Later updates remain in the managed directory.

You can fork a new managed archive by specifying its historical checkpoint. Archive pruning keeps exact child checkpoints as long as a parent references them.

## Archive pruning and body collection

Call `saver.pruneArchivedThreads(retention, batchSize)` to prune expired managed archives whose checkpoints are no longer held by parents. The `deleteFile(...)` method applies to the legacy file saver.

Initially, `blobs.collectGarbage(grace, batchSize)` reports candidate counts and bytes and leaves the bodies readable. After checking the metrics, call `blobs.setDeletionEnabled(true)` for the namespace to enable deletion. The collector rechecks checkpoint references, live snapshot leases, grace periods, and deletion mode in the same transaction. Both savers use the shared metrics, including `spring.ai.alibaba.checkpoint.resume.blob.reads` and `spring.ai.alibaba.checkpoint.blob.gc.deleted.bytes`. Legacy `.saver` files are preserved separately.
