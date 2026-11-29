---
title: "Checkpoint rolling upgrade for 2.1.x"
description: "Roll forward from 2.1.0.0 bare state to checkpoint-v1."
---

# Checkpoint rolling upgrade for 2.1.x

When the bridge first opens an existing 2.1.0.0 store, it continues writing bare state. You can upgrade and cut over with the same application build. After the old processes have drained, one migration task records the managed mode in the store. Every checkpoint goes through one write path.

Use a Graph Core build that includes the bridge. Keep the same serializer and back up checkpoints, archives, and external bodies.

## Upgrade first, then cut over

1. **Roll out the bridge.** Keep one executor per `threadId`. During this period, checkpoints use the released format and storage location. Older processes may cache thread heads locally. For cross-instance reads, JDBC and file savers with cache configuration can use `maxCachedThreads(0)`. Enable workflows that require new runtime metadata after cutover.
2. **Drain and isolate old writers.** Stop old executions, writes, archival work, and pruning. Prevent old processes from receiving new execution traffic. Revoke storage write permissions or isolate any old processes that retain direct access, especially for JDBC backends that share tables with the managed mode.
3. **Cut over the store.** Run the method below once as a migration task and wait for success before restoring traffic. For MySQL, Oracle, MongoDB, Redis, and file savers, rebuild the saver and recompile its graph to load the committed marker. Restarting the application with the same build also refreshes the mode.
4. **Enable key-level features gradually.** Verify legacy recovery, historical forks, and paused runs. Body offloading, Delta, and UntrackedValue remain per-key options. GC starts in observation mode. Configure archive pruning and physical body deletion separately.

| Saver | Default and cutover |
| --- | --- |
| PostgreSQL | New schemas default to `checkpoint-v1`. Schema initialization brings a released schema into bare-state mode. Call `activateCheckpointV1Writes()` for the one-way cutover. A trigger rejects legacy inserts and updates after activation. |
| MySQL and Oracle | New checkpoint tables initialize and activate managed mode. On existing tables, have the migration account apply additive changes with `managedCheckpoints(true)` and `CREATE_IF_NOT_EXISTS`, then call `activateManagedCheckpointWrites()`. Application accounts can use `CREATE_NONE`. Triggers reject legacy inserts and updates after activation. |
| MongoDB and Redis | A supported MongoDB replica set or Redis single primary can initialize managed mode when it has no legacy checkpoint data. For existing stores, `activateManagedCheckpointWrites()` publishes a marker after freezing the legacy source. Managed Redis requires `noeviction` and saver TTL `-1`. |
| File | A new directory on a local filesystem supporting atomic replacement and directory sync defaults to managed mode. For an existing directory, `activateManagedCheckpointWrites()` publishes a marker after freezing legacy files. Use the same real directory and preserve the lock file. |
| Memory | A new `MemorySaver` defaults to managed mode. State is scoped to one saver instance, so no persistent migration is required. |

MongoDB, Redis, and file cutover need room for a copy of identifiable legacy history. Original collections, keys, and files stay in place. After cutover the managed saver imports from the frozen source selected by the marker. Late legacy writes stay outside managed history. Unmapped archives and custom body references need a separate migration. This release supports managed checkpoints on a Redis single primary.

## Validate and roll back

Before cutover, 2.1.0.0 can resume from bare state written by the bridge. After cutover, use an application build with managed read and write support for rollback. When rolling back to the old binary, the pre-cutover backup is the recovery point.

Verify that 2.1.0.0 can read the bridge's latest progress, then cut over and verify historical and new progress with the upgraded build. During a cold resume that skips an offloaded 10 MiB key, both `spring.ai.alibaba.checkpoint.resume.blob.reads` and `spring.ai.alibaba.checkpoint.resume.blob.bytes` should report zero. Accessing the key loads its body on demand.
