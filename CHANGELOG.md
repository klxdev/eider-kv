# Changelog

eider-kv's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.1

Additions; every 0.10.0 function keeps its signature, and the file format is unchanged (0.10.0 and 0.10.1 read and write each other's stores). The follow-ups of eider-lang #275.

- I/O errors are tested. The store's file operations go through an internal module, `kv.file`, that the tests replace with a simulated disk: it fails or shortens chosen operations, reports no space, forgets what a failed fsync was to write (as Linux does), and can lose power, keeping any part of what was not synced. `tests/fault_test.ei` records what each fault does to the caller, the store and the next `open` (README, "When the operating system fails"); `tests/fault_model_test.ei` runs 1600 random workloads with random faults and power losses against the model.
- Fixed, found by those tests:
  - `open` trusted bytes in the file that no fsync had confirmed. After a failed fsync (the store `Failed`, or the process ended) a reopen in the same boot accepted the unsynced writes and synced the file, which succeeds without writing what the failed fsync dropped; later writes were then acknowledged on top of blocks that a power loss removed, and the next `open` found fewer writes than were acknowledged, or `Corrupt`. The same lost the header of a store whose creation's fsync had failed. `open` now writes the unsynced end of the file again before it syncs.
  - `open` synced the directory only when it created the store. A compaction whose directory fsync failed, or that a crash interrupted after the rename, left a rename that a power loss could undo after later writes had been acknowledged in the new file. `open` now always syncs the directory.
  - `close()` returned `Ok` on a store that had failed, although writes it had accepted (`Every(ms)`, `Never`) were not synced. It now returns `Failed`; it still closes.
  - A `data` file of 64 zero bytes or more (a creation that lost power between the file's growth and its header) was `Corrupt` at every `open`. It is now made anew, like a file shorter than a header.
- `kv.open_read_only(dir, options)`: a `Store` that only reads. A shared lock (any number of read-only opens in any number of processes; `open` and `open_read_only` exclude each other with `Locked`), files opened for reading, and no write of any kind: a file that `open` would cut back is read up to its last complete write. Writes, `sync` and `compact` on it return `Invalid`.
- Group commit: with `Always`, writers that are waiting for an fsync share one. A writer appends its block under the writer lock and then waits for an fsync that started after the block was in the file; a write is acknowledged, and visible to readers, only after that. One writer alone does one write and one fsync as before. On the development machine (fsync in 0.2 ms) 4, 8 and 16 writer threads do about 7000, 10000 and 11000 puts per second together, where each count did about 4000.
- With `Always`, `Conflict` and the `Ok` of a write that changed nothing are returned only when the state they are about is durable (with one writer at a time this was always so; with group commit such a call waits for the fsync of the block it read).
- `bench/bench.ei`: puts with `Always` from 1 to 16 threads.

## 0.10.0

For Eider 0.10. The first release (eider-lang #232).

- `kv`: a persistent embedded ordered key-value store in one directory. `open` with options, `get`, `version`, `put`, `delete`, `put_if` and `delete_if` (conditions on a key's version, absence or presence), `write` for atomic batches with conditions, `scan` and `cursor` over ranges and prefixes in both directions with a limit, `snapshot`, `sync`, `compact`, `check`, `stats`, `close`.
- The file: an append-only copy-on-write B+tree with a checksum on every record, format version 1. Recovery cuts the file back to the last complete write. The sync option is `Always`, `Every(ms)` or `Never`.
- `kv.keys`: a partition key and a sort key as one ordered key.
- `examples/table`: state shaped like a DynamoDB table. `bench/bench.ei`: a benchmark.
