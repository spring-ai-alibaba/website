---
title: "Checkpoint upgrade and migration"
description: "Keep 2.1.0.0 checkpoints while upgrading applications, switching writes, and verifying recovery."
---

# Checkpoint upgrade and migration

Documents, search results, and full conversation histories can make checkpoints larger and slower to save or restore. Follow these steps to enable [large checkpoint optimizations](persistence.md#large-state) in an existing application while keeping saved conversations and pending approvals available. First roll out a build with the checkpoint bridge. It can keep using the original data and write format. Once every instance is upgraded, schedule one storage cutover using the same upgraded application build.

These steps require a Graph Core build that includes the bridge. **For a new deployment**, follow your [saver guide](persistence.md#choose-a-saver). Supported new stores write the new checkpoint format (`checkpoint-v1`) by default. Stores with existing data keep writing the old format until cutover.

## Upgrade first, then cut over

1. **Back up and prepare.** Back up checkpoints and archives. Keep the same database or directory, serializer, and `threadId` values. Rehearse with a workflow waiting for approval and a conversation with a long history. When preparing an existing JDBC schema, use `CREATE_IF_NOT_EXISTS`.
2. **Upgrade all readers and writers.** Update the application’s Spring AI Alibaba BOM or Graph Core dependency to a version with the bridge. During this period the bridge still writes the published format (bare state). Keep the current graph configuration during the compatibility period. Resume an old workflow with the new build, then use `2.1.0.0` to confirm it can read the bridge's newest progress. Assign each `threadId` to one executor at a time. If an old JDBC or file saver reads a stale cached head across instances, set `maxCachedThreads(0)`.
3. **Pause writes and switch.** Drain in-flight runs, bridge compatibility writes, archive jobs, and pruning. Block old application writers, including any old accounts that can still modify JDBC tables directly. Run the method for your store from the table below. After cutover, writes use `checkpoint-v1`. Restart the application or rebuild the saver and recompile the graph for MySQL, Oracle, MongoDB, Redis, and the file saver. Then restore traffic.
4. **Verify and enable options gradually.** Resume a workflow that paused before the switch. Check that its history and new progress are available. If your application branches from past runs, also start a branch from history and continue it. Try offloading, delta writes, or untracked values with a few threads first. Body garbage collection (GC) observes by default. Keep that setting until you have checked your archive policy.

## Cutover by saver

| Saver | What to do with existing data |
| --- | --- |
| PostgreSQL | Prepare the existing schema with a migration account that can make schema changes. After upgrading, call `activateCheckpointV1Writes()`. [PostgreSQL steps](postgresql-checkpoint-migration.md) |
| MySQL and Oracle | Prepare the existing schema with `managedCheckpoints(true)` and `CREATE_IF_NOT_EXISTS`. After draining writes, call `activateManagedCheckpointWrites()`. [MySQL](mysql-checkpoint.md) · [Oracle](oracle-checkpoint.md) |
| MongoDB replica set, Redis single primary, and files | Back up the store and allow space for a copy of legacy history. After draining writes, call `activateManagedCheckpointWrites()`. The upgraded saver resumes from the history recorded at cutover. [MongoDB](mongodb-checkpoint.md) · [Redis](redis-checkpoint.md) · [Local files](local-checkpoint.md) |
| MemorySaver | State belongs to one saver instance in the running process, so there is no history to migrate across a restart. |

The bridge can read released bare-state checkpoints with the original data and serializer. Older archives that have lost their original mappings, archived files, and custom body stores need separate attention. Inventory those records before the migration.

## Validate and roll back

- **Before the switch**, you can roll back to `2.1.0.0` and continue from checkpoints written during the compatibility period.
- **After the switch**, roll back to an application build that supports managed reads and writes. If you must use `2.1.0.0`, restore the pre-cutover backup. That backup contains progress only up to the point when it was taken.
- **To verify recovery with large state**, resume a workflow with a 10 MiB offloaded value after a restart. Choose a step that does not use the key. Body reads and bytes should both be zero. Then access the key and confirm its original value is available. [Resume metrics](postgresql-checkpoint-migration.md#collection-metrics)
