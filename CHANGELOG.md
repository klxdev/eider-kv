# Changelog

eider-kv's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.2

Additions; every 0.10.1 function keeps its signature and its behaviour, and the file format is unchanged (0.10.0, 0.10.1 and 0.10.2 read and write each other's stores). More follow-ups of eider-lang #275.

- Interactive write transactions. `st.begin()` gives a `Txn` with `get`, `version` and `scan` that read the state of the moment it began plus its own writes, `put` and `delete` that stay in memory, `commit`, which applies them as one atomic write or returns `Conflict` and applies nothing, and `rollback`. Nothing is locked: a commit checks what the transaction depends on, under the writer's lock, the way a conditional batch does. Two levels (`st.begin_with(level)`): `kv.Serializable`, the default, checks every key the transaction read and repeats every scan it made (no lost update, no write skew, no phantom); `kv.SnapshotIsolation` checks only the keys it writes (no lost update; write skew is possible). README, "Transactions", has the precise rules, what a `Conflict` names, the costs and the limits (`kv.MAX_TXN_READS`, `kv.PENDING`).
- `kv.salvage(src, dst)`, and `tools/salvage.ei` as a program: reads a damaged store and writes every entry that still passes its checksums into a new store. It takes the newest state whose commit record holds; where a node or a value of that state is damaged, the range of keys below it is filled from the newest earlier state that the file still has for it, and the returned `Salvage` lists each such range with the sequence its entries are from, and counts the damage. It never returns an entry that was not written. It cannot recover a file whose header has lost its salt (one changed bit there is repaired). README, "Salvage".
- README, corrected: what `open` does with a damaged record depends on the sync option. With `Every(ms)` and `Never`, `open` verifies every write since the last fsync and goes back to the write before the first damaged one, which can be many writes back, without an error; the README said that such damage shows as `Corrupt` on reads. The behaviour is as it was; `salvage` is the way to get at what `open` passes over, and must run before an `open` for writing cuts the file.
- Tests: `txn_test` (the cases, both levels), `txn_model_test` (interleaved transactions against a model), `txn_fault_test` (commits and reads on the fault layer, power losses), `txn_concurrent_test` (tasks and threads; also under ThreadSanitizer), `salvage_test` (named damage and 2640 randomly damaged files against the model of every state), `salvage_fault_test` (faults and power losses during a salvage, 900 episodes), `readme_more_test`.
- Not in this release: a timer for `Every(ms)`. A thread that syncs must hold the store, and a thread's handle is joined when it is dropped, so a store that is not closed would keep its process from ending; `open` would also need the `threads` capability. `Every(ms)` is as before: a program that needs the bound without a following write calls `sync()` from a timer of its own.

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
