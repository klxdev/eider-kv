# eider-kv

A persistent, embedded, ordered key-value store for [Eider](https://github.com/klxdev/eider-lang) (eider-lang #232). Keys and values are byte strings. The store lives in one directory, in the process that opens it. Pure Eider on `std`: no C code and no FFI.

- **Ordered keys**: range and prefix scans, forward and reverse, with a limit; cursors for long ranges.
- **Atomic batches**: up to 1024 puts, deletes and checks in one write that is applied as a whole or not at all, also after a crash.
- **Versions**: every item carries the version of the write that stored it. A write can be conditional on a key's version (compare-and-set), on its absence or on its presence.
- **Snapshots**: a read view of one moment that later writes do not change.
- **Crash safety**: an append-only file with checksums on every record. Recovery cuts the file back to the last complete write. An option says when writes are given to fsync. Failed writes, short writes, failed fsyncs and full disks are tested with injected faults.
- **Threads and tasks**: one store handle is shared by any number of tasks and threads. Readers never wait for the writer. Writers that wait for an fsync share one.
- **Read-only opens**: any number of processes can open a store for reading while none has it open for writing.

It is meant for the state of a single-host service: for example data shaped like a DynamoDB table (partition key and sort key, item versions, conditional puts, queries within a partition, a transaction of 25 items). `kv.keys` and [examples/table](examples/table) show that use.

## Using it

In your package's `eider.toml`:

```toml
[deps.kv]
git = "https://github.com/klxdev/eider-kv.git"
version = "0.10.1"
# files and fsync, descriptor reads and writes, the clock of the Every(ms) sync option
uses = ["clock", "fs", "io"]
```

then `eider fetch` and `import kv`. The examples below are the bodies of functions with `uses fs, io, clock` that return `Result[bool, kv.Error]`; they are compiled and run by `tests/readme_test.ei`.

### Open, put, get, delete

```eider
    let st = kv.open(dir, kv.options())?

    let v1 = st.put("fruit/apple".bytes(), "green".bytes())?
    let v2 = st.put("fruit/plum".bytes(), "blue".bytes())?
    match st.get("fruit/apple".bytes())? {
        Some(item) => print("apple: {item.value.len()} bytes, version {item.version}")
        None => print("apple: absent")
    }

    // a write that depends on what was read: it goes through only if the item still has
    // the version that was read
    let seen = st.version("fruit/apple".bytes())?
    let v3 = st.put_if("fruit/apple".bytes(), "red".bytes(), kv.Version(seen))?
    match st.put_if("fruit/apple".bytes(), "brown".bytes(), kv.Version(seen)) {
        Ok(_) => print("written")
        Err(kv.Conflict(_, now)) => print("not written: the version is {now}, not {seen}")
        Err(e) => return Err(e)
    }

    let was_there = st.delete("fruit/plum".bytes())?
    print("versions {v1}, {v2}, {v3}; plum was there: {was_there}; {st.len()?} entry left")
    st.close()?
```

`dir` is a directory path (`List[u8]`). `kv.open` creates it when it is missing. A `Store` is a handle: binding it to another name, passing it to a function and capturing it in a spawned closure all give the same store.

### Versions and conditions

The store has a sequence number that starts at 0 and grows by one with every write that changes something. A write gives its sequence number to every item it stores: that is the item's version. Version 0 means "absent", so the result of `st.version(key)` can always be handed back in `kv.Version(v)`.

| Condition | Holds when |
|---|---|
| `kv.Any` | always |
| `kv.Absent` | the key is not in the store |
| `kv.Exists` | the key is in the store |
| `kv.Version(v)` | the key's version is `v` (`Version(0)` is `Absent`) |

A condition that does not hold makes the whole write fail with `kv.Conflict(index, version)`: the index of the operation in the batch and the version its key has now. Nothing is written.

### Batches

```eider
    let mut b = kv.batch()
    b.put("account/a".bytes(), "90".bytes())
    b.put("account/b".bytes(), "110".bytes())
    b.put_if("transfer/17".bytes(), "a to b, 10".bytes(), kv.Absent)
    b.delete("pending/17".bytes())
    b.check("config".bytes(), kv.Exists)
    match st.write(b) {
        Ok(version) => print("all five applied, as version {version}")
        Err(kv.Conflict(index, now)) => print("none applied: operation {index} found version {now}")
        Err(e) => return Err(e)
    }
```

All conditions of a batch are evaluated on the state before the batch, then all operations are applied as one write with one version. `check` is a condition on a key that the batch does not change. A key may occur only once in a batch. A batch that changes nothing (only checks, or deletes of keys that are absent) writes nothing and returns the current sequence number.

### Scans

```eider
    for name in ["a1", "a2", "a3", "b1", "b2"] { let v = st.put(name.bytes(), "x".bytes())? }

    let a = st.scan(kv.prefix("a".bytes()))?                          // a1 a2 a3
    let some = st.scan(kv.range("a2".bytes(), "b2".bytes()))?         // a2 a3 b1
    let tail = st.scan(kv.from("a3".bytes()))?                        // a3 b1 b2
    let last2 = st.scan(kv.all().reversed().limit(2))?                // b2 b1
    print("{a.len()} {some.len()} {tail.len()} {last2.len()}, the highest key is {util.text(last2[0].key)}")

    // pages: the next one starts after the last key of the one before
    let q = kv.all().limit(2)
    let mut page = st.scan(q)?
    while page.len() > 0 {
        print("a page of {page.len()}")
        page = st.scan(q.after(page[page.len() - 1].key))?
    }

    // a cursor reads a long range a piece at a time, all of it from one snapshot
    let mut c = st.cursor(kv.prefix("b".bytes()))?
    let mut n = 0
    while true {
        match c.next()? {
            Some(entry) => { n += 1 }
            None => break
        }
    }
    print("the cursor gave {n} entries")
```

A `Query` is a range of keys (`lo` included, `hi` excluded), a direction and a limit. `kv.all()`, `kv.range(lo, hi)`, `kv.from(lo)` and `kv.prefix(p)` make one; `.reversed()`, `.limit(n)`, `.after(key)` and `.before(key)` change it. `scan` returns a list of entries (key, value, version) and holds all of them in memory, so give long scans a limit or use a cursor, which reads 64 entries at a time. (`util.text` in the example is the test's helper that makes a `String` of bytes.)

### Snapshots and read-modify-write

```eider
    let v = st.put("counter".bytes(), "1".bytes())?
    let snap = st.snapshot()?
    let v2 = st.put("counter".bytes(), "2".bytes())?
    let then = snap.get("counter".bytes())?.unwrap()
    let now = st.get("counter".bytes())?.unwrap()
    print("the snapshot reads version {then.version}, the store version {now.version}")
```

A `Snapshot` has the reads of `Store` (`get`, `version`, `scan`, `cursor`, `len`, `sequence`) on the state of the moment it was taken. Taking one copies a pointer to the tree's root; no data is copied. Every single read of `Store` (one `get`, one `scan`, one cursor) also works on one consistent state.

There is no interactive write transaction. A transaction that reads and then writes is done optimistically: read from a snapshot, build a batch whose conditions name the versions that were read, and try again when it fails with `Conflict`:

```eider
fn increment(st: kv.Store, key: List[u8]) -> Result[u64, kv.Error] uses fs, io, clock {
    while true {
        let snap = st.snapshot()?
        let (count, version) = match snap.get(key)? {
            Some(item) => (item.value.len() as u64, item.version)
            None => (0, 0)
        }
        // the new value, from what the snapshot showed: here one more byte
        let mut value: List[u8] = List.new()
        for i in 0..count + 1 { value.push(46) }
        let mut b = kv.batch()
        b.put_if(key, value, kv.Version(version))
        match st.write(b) {
            Ok(_) => return Ok(count + 1)
            Err(kv.Conflict(_, _)) => {}
            Err(e) => return Err(e)
        }
    }
    Ok(0)
}
```

The batch can hold `check` operations for keys that were only read, which makes the whole transaction serializable: it is applied only if nothing it read has changed.

### Partition key and sort key

```eider
    let user = "user#7".bytes()
    let v1 = st.put(keys.pair(user, "order#0001".bytes()), "new".bytes())?
    let v2 = st.put(keys.pair(user, "order#0002".bytes()), "new".bytes())?
    let v3 = st.put(keys.pair(user, "profile".bytes()), "Ada".bytes())?
    let everything = st.scan(kv.prefix(keys.partition(user)))?
    let orders = st.scan(kv.prefix(keys.pair(user, "order#".bytes())))?
    print("{everything.len()} items of the user, {orders.len()} of them orders")
    match keys.split(orders[0].key) {
        Some((pk, sk)) => print("the first: {util.text(pk)} / {util.text(sk)}")
        None => {}
    }
```

`import kv.keys`: `keys.pair(pk, sk)` encodes two byte strings as one key so that keys sort by partition key first and by sort key second, for any bytes in either part. `keys.partition(pk)` is the prefix of a partition and `keys.split(key)` gives the two parts back. The encoding writes each zero byte of the partition key as `00 FF` and ends the partition key with `00 01`; the sort key follows unchanged. [examples/table](examples/table) is a longer program in this shape: a batch of 25 items, a conditional put on a version, range queries within a partition, pages, and a transaction over two partitions.

### Options and upkeep

```eider
    let mut o = kv.options()
    o.sync = kv.Every(100)          // fsync at most every 100 ms; kv.Always is the default
    o.cache_bytes = 1048576         // 1 MiB of cached tree nodes
    let st = kv.open(dir, o)?
    let v = st.put("k".bytes(), "v".bytes())?
    st.sync()?                      // make everything written so far durable now
    let s = st.stats()?
    print("sequence {s.sequence}, {s.entries} entries, the tree's records take {s.live_bytes} bytes")
    st.compact()?
    let report = st.check()?
    print("checked: {report.entries} entries in {report.nodes} nodes")
    st.close()?
```

| Option | Default | Meaning |
|---|---|---|
| `create` | `true` | Make the directory and the file when they are missing. |
| `sync` | `kv.Always` | When a write is given to fsync: `Always` (before the write returns), `Every(ms)` (at a write, when the last fsync was `ms` milliseconds or more ago), `Never` (only `sync()`, `compact()` and `close()`). |
| `node_bytes` | 4096 | The size a tree node may reach before it is split, 256 to 16384. Fixed when the file is created; an existing file keeps its own. |
| `cache_bytes` | 8 MiB | Memory for cached tree nodes (0: no cache). |
| `auto_compact` | `true` | Compact during a write when the file has reached `compact_min_bytes` and less than a third of it is in use. |
| `compact_min_bytes` | 1 MiB | See `auto_compact`. |

### Read-only opens

```eider
    let ro = kv.open_read_only(dir, kv.options())?
    let other = kv.open_read_only(dir, kv.options())?       // any number, in any process
    let item = ro.get("k".bytes())?
    let refused = ro.put("k".bytes(), "w".bytes()).is_err()  // Invalid: a read-only store does not write
    let locked = kv.open(dir, kv.options()).is_err()         // Locked: no writer while they are open
    other.close()?
    ro.close()?
```

`open_read_only` gives a `Store` that reads (`get`, `version`, `scan`, `cursor`, `len`, `snapshot`, `check`, `stats`) and returns `Invalid` for every write, `sync` and `compact`. It writes nothing at all: the files are opened for reading, so a read-only directory or file system is enough; nothing is created; where `open` would cut the file back after a crash, it reads up to the last complete write and leaves the rest, and a leftover `data.tmp`, where they are. It takes a shared `flock` on `LOCK`: read-only opens do not exclude each other, in one process or several; `open` fails with `Locked` while one of them is open, and `open_read_only` fails with `Locked` while an `open` holds the store. So the store a read-only open sees never changes. A directory that `open` never made a store in is `Io`. Of the options only `cache_bytes` is used. It needs the capabilities `fs` and `io`.

### The API in one list

- `kv.open(dir, options) -> Result[Store, Error]`, `kv.open_read_only(dir, options) -> Result[Store, Error]`, `kv.options()`.
- `Store`: `get`, `version`, `scan`, `cursor`, `len`, `sequence`, `snapshot`; `put`, `put_if`, `delete`, `delete_if`, `write(batch)`; `sync`, `compact`, `check`, `stats`, `close`.
- `Snapshot`: `get`, `version`, `scan`, `cursor`, `len`, `sequence`. `Cursor`: `next`.
- `Batch` (`kv.batch()`): `put`, `put_if`, `delete`, `delete_if`, `check`, `len`.
- `Query`: `kv.all()`, `kv.range(lo, hi)`, `kv.from(lo)`, `kv.prefix(p)`; `.reversed()`, `.limit(n)`, `.after(key)`, `.before(key)`.
- `Expect`: `Any`, `Absent`, `Exists`, `Version(v)`. `Sync`: `Always`, `Every(ms)`, `Never`.
- `Error`: `Io(msg)`, `Corrupt(msg)`, `Conflict(index, version)`, `Invalid(msg)`, `Locked`, `Closed`, `Failed`. It implements `Show`.
- `kv.keys`: `pair`, `partition`, `split`.

Every operation returns a `Result`. Reads need the capability `io`; writes, `open` and `close` need `fs`, `io` and `clock`. The library starts no thread and no task.

## What is guaranteed

- **Atomic writes.** A write (one operation or a batch) is applied as a whole or not at all. This holds for readers in the same process, and for the file after a crash at any point.
- **Recovery to a complete write.** `open` finds the last write that is complete in the file and whose earlier unsynced writes are complete too, and cuts the file back to its end. What it finds is the state after some write: never part of a batch, and never a later write without an earlier one.
- **Durability with `Always`.** A write that returned `Ok` has been given to an `fdatasync` that returned success after the write's bytes were in the file, and survives a crash of the process and of the machine, as far as the operating system and the disk keep what fsync promises.
- **Durability with `Every(ms)` and `Never`.** A write that returned `Ok` survives a crash of the process (the bytes are in the operating system's cache). A crash of the machine or a power loss can lose the writes since the last fsync. It loses whole writes from the end only.
- **Consistent reads.** Every read works on the state after one write. A snapshot and a cursor stay on their state.
- **Conditions.** The conditions of a write are evaluated and the write applied with no other write in between.
- **One writer, or readers.** A second `open` of the same directory, in this process or in another, fails with `Locked` (an advisory `flock` on the `LOCK` file) while the first is open. `open_read_only` shares the directory with other read-only opens and excludes, and is excluded by, `open`.
- **I/O errors.** No failure of a read, write, fsync, truncate or rename makes the store report a write as done that is not, show part of a batch, or lose a write it reported durable. The table under "When the operating system fails" says what each does.
- **Detected damage.** Every record has a checksum that depends on its offset in the file. A read that meets a damaged record fails with `Corrupt`; it does not return wrong data. `check()` reads and verifies the whole current tree.

## What is not guaranteed and not provided

- **No writing from several processes.** One process opens a store for writing, and then no other process can open it, read-only included. Several processes can read it (`open_read_only`) only while none writes: there is no reader beside a live writer.
- **No repair of damaged data.** Damage in data that was synced before (bit rot, a bad sector) is detected, not repaired. If it is in the last write, `open` goes back to the write before it. If it is in an older record that the current tree still uses, `open` succeeds and reads of the affected keys fail with `Corrupt`. There is no salvage tool. Backups are the answer; a copy of the `data` file taken while no write is running is a complete backup.
- **No protection against forged files.** The checksum (XXH64 with a random salt per file) is for accidents. Someone who can write the file can change its contents. Values chosen by an untrusted party cannot make recovery accept a write that never happened unless that party also knows the file's salt, which is in the file's header.
- **No interactive write transactions**, no locks on keys, no multi-version reads other than snapshots. Use snapshots and conditions as shown above.
- **No background work.** Each write is one `write` call. With `Always`, writers that are waiting for an fsync share the next one (see Concurrency), but the store never delays a write to collect others, so a single writer pays one fsync per write. With `Every(ms)` no timer runs: the writes after the last fsync stay unsynced until the next write that is due, `sync()` or `close()`.
- **Write failures can stop the store.** After a failed fsync, or a failed write that could not be taken back, the store returns `Failed` for every later write, `sync`, `compact` and `close` until it is opened again, because the state of the file on disk is unknown. Reads keep working. There is no retry and no way to clear the state other than `close` and `open`. The faults are injected below the store's file operations, not by the operating system: what a particular kernel, file system or disk does after an error is outside the tests.
- **Space.** The file only grows between compactions: every write appends new copies of the tree nodes it changes (one leaf and the branches above it, about `node_bytes` each). Compaction rewrites the live data into a new file and needs that much free disk space. It runs inside a write (or `compact()`), and writers wait for it; its time grows with the size of the store. A snapshot or cursor taken before a compaction keeps the old file's disk space until it is dropped.
- **Keys with long common prefixes are not compressed**, values are not compressed, and there are no secondary indexes, no TTL, no column families, no merge operators.
- **File systems.** Developed and tested on Linux, on ext4 and on a 9p mount. Network file systems may not honor `flock` or `fsync`.

## When the operating system fails

The store's file operations go through one internal module (`file.ei`) that the tests can make fail. `tests/fault_test.ei` records, for each fault, what the caller gets, what the store does afterwards and what the next `open` finds; `tests/fault_model_test.ei` injects faults and power losses at random operations of random workloads.

| What fails | The caller gets | The store afterwards | The next `open` finds |
|---|---|---|---|
| The `write` of a block | `Io` | Usable: the file is cut back to what it was, the next write works. | Everything acknowledged; not the failed write. |
| The `write` is short | `Ok` | Usable: the rest is written in further calls. | The write. |
| No space, in a batch | `Io` | Usable: nothing of the batch is visible; writes work again when there is space. | Everything acknowledged; nothing of the batch. |
| A write, and then the truncate that takes it back | `Io` | `Failed`. | Everything acknowledged; recovery removes the partial block. |
| The fsync of a write (`Always`, or `Every(ms)` when due) | `Io` | `Failed`: every later write, `sync`, `compact` and `close` returns `Failed`. Reads work and do not show the write. With several writers, every writer whose block that fsync was to cover gets an error. | Everything acknowledged before. The failed write may or may not be there; if it is, `open` has made it durable. |
| The fsync of `sync()` (`Every(ms)`, `Never`) | `Io` | `Failed`. The unsynced writes stay readable. | The writes that are in the file, made durable by `open`. A power loss before that `open` can lose them, as it can lose any unsynced write. |
| An fsync fails once and the next would succeed | as above | `Failed`: the store calls no second fsync, because one that succeeds after one that failed says nothing about the earlier writes. | as above |
| No space or a failed write in a compaction | `Io` from `compact()`; nothing from a write that compacts automatically (`stats().compact_errors` counts it) | Usable. `data` is untouched, `data.tmp` is removed. | The store as it was. |
| The rename of a compaction | `Io` | Usable, on the old file. `data.tmp` is removed. | The store as it was. |
| The fsync of the directory after the rename | `Io` | `Failed`, on the new file. | The complete store, in the new file or after a power loss in the old one; `open` syncs the directory. |
| A read | `Io` from that call | Usable: the next read works. | |
| A read is short | `Ok` | Usable: the rest is read in further calls. | |
| Any step of `open` | `Io` | There is no store object. | Nothing was lost: a later `open` finds every acknowledged write. |

Two rules follow from what fsync means on Linux: after a failed fsync the kernel can drop the unwritten pages and report success for the next fsync, so data written before a failed fsync is not durable whatever a later fsync says.

- A store whose fsync failed stops (`Failed`) and never reports anything written since its last successful fsync as durable.
- `open` does not trust the file's unsynced end either: it writes the bytes after the last offset that a commit record says was synced again (at most the writes since the last fsync, in pieces of 1 MiB), then fsyncs the file and the directory. Only then does it return, so everything an `open` returned is durable. With `Never` and a long unsynced tail this makes `open` after a crash slower by one read and one write of that tail.

`close()` on a store that has failed returns `Failed` (it still releases the files and the lock): the caller is told that not everything it wrote was made durable.

## Limits

| | |
|---|---|
| Key | 0 to 4096 bytes (`kv.MAX_KEY`); the empty key is a key |
| Value | 0 to 4 MiB (`kv.MAX_VALUE`) |
| Batch | 1024 operations (`kv.MAX_BATCH_OPS`), 16 MiB of keys and values (`kv.MAX_BATCH_BYTES`), each key once |
| Versions | 64-bit, one per write |
| File size | 64-bit offsets; in practice bounded by the time a compaction takes |

**Memory.** The store does not keep the data in memory. It holds:

- the node cache: about `cache_bytes / node_bytes` nodes (a node is at most about `node_bytes` plus one entry; with very long keys a node holds few entries and can be several times `node_bytes`);
- per read: the nodes on one path from the root to a leaf, and the result (for `scan`, all selected entries; for a cursor, 64 entries);
- per write: the batch, the decoded nodes it changes, and their encoded bytes (a few times the batch's size plus `node_bytes` per changed node);
- during compaction: a write buffer of 1 MiB, one node per tree level and one value.

## The file format

A store directory holds `data` (everything), `LOCK` (an empty file for `flock`), and during a compaction `data.tmp`. The format is that of 0.10.0: both versions read and write each other's files.

`data` is append-only. All integers are little-endian.

```
header (64 bytes):  "EIDERKV\n" | version u32 = 1 | node_bytes u32 | salt u64 | 32 zero bytes | XXH64 of these 56 bytes (seed 0)
record:             kind u8 | len u32 | payload (len bytes) | sum u64
                    sum = XXH64(kind, len, payload; seed = salt xor the record's offset)
kinds:              1 leaf, 2 branch, 3 value, 4 commit
node payload:       n u16 | n offsets u16 | n entries in key order
  leaf entry:       klen u16 | key | version u64 | 0 | vlen u32 | value            (a value in the leaf)
                    klen u16 | key | version u64 | 1 | offset u64 | length u32     (a value record)
  branch entry:     klen u16 | key | offset u64 | length u32                       (a child node)
value payload:      the value's bytes
commit payload:     sequence u64 | root offset u64 | root length u32 | entries u64 | live bytes u64
                    | block start u64 | previous commit u64 | durable u64
commit record:      kind | len | payload | sum | "\xEEKVCMT\r\n"       (81 bytes)
                    sum = XXH64(the sums of the block's records, kind, len, payload; seed as above)
```

The data is a B+tree. A branch entry's key is the lowest key its child may hold; the first entry's key is not used (the first child takes everything below the second key). Values larger than an eighth of `node_bytes` are stored in value records, so nodes stay small.

A write appends one **block**: the new value records, the new leaves, the new branches up to a new root, and a commit record that names the root. Nothing already in the file is changed. The block is written with one `write` call and then, depending on the option, synced. Only after that do readers see the new root.

**Why this format.** A copy-on-write tree in an append-only file needs no separate log and no in-place updates, so there is one recovery rule and no state in which the file is half one thing and half another: the store is whatever the last valid commit record says. Readers need no locks because nothing they can reach is ever overwritten, and a snapshot is a root pointer. The price is paid in writing: each write appends a path of nodes, so the file grows faster than the data and has to be compacted. A log with sorted segments would write fewer bytes per put, but it needs background merging, a manifest, and a recovery procedure across several files, which is more to get wrong and more to test.

**Recovery.** `open` searches backward from the end of the file for the 8-byte end mark of a commit record. A candidate is accepted when its record has the right shape, every record of its block has a valid sum, and the commit's sum over those sums matches. A commit record also holds `durable`, the offset up to which the file had been given to fsync when the block was written, and the offset of the commit before it. Recovery follows that chain and verifies every earlier block that lies after `durable` the same way, because a file system may keep a later unsynced block and lose an earlier one. If anything fails, the search goes on before the failure. The file is then truncated to the end of the accepted commit, the part of it that no commit record names as synced is written again, and the file and the directory are synced (see "When the operating system fails"). `open_read_only` does the same search and changes nothing. A file with no valid commit is an empty store; a file with a damaged header is refused with `Corrupt`; a file that is shorter than a header, or whose header is all zero bytes (a creation that a crash interrupted), is made anew.

**Compaction** writes the current tree into `data.tmp` (full nodes, in key order, with one commit record that keeps the sequence number; versions do not change), syncs it, renames it over `data` and syncs the directory. A crash before the rename leaves the old file (the leftover `data.tmp` is removed by the next `open`); a crash after it leaves the new one.

## Concurrency

One writer at a time: writes, `sync`, `compact` and `close` take a lock (`std/sync`'s `Lock`) and wait for each other.

**Group commit.** With `Always` a writer holds that lock only while it appends its block. It then waits for an fsync that covers the block: if no fsync is running it runs one itself, and that fsync covers every block appended before it started; if one is running, it waits, and the next fsync covers it together with all the others that arrived meanwhile. A write returns `Ok`, and readers see it, only after such an fsync has returned success; a write whose condition failed (`Conflict`) or that changed nothing returns only after the state it saw is durable. Nothing waits for a timer and nobody waits for writers that have not arrived, so one writer alone does exactly what it did before: one write, one fsync. If the fsync fails, every writer it was to cover gets an error and the store is `Failed`. `compact`, `sync` and `close` first let the waiting blocks have their fsync.

 Readers take no lock on the data: a read copies the current root pointer (a short `Mutex` section) and works on records that are never changed. The node cache is divided into small parts with a `Mutex` each. A reader is never blocked by a write or a compaction. The file descriptor of a compacted-away file stays open as long as a snapshot uses it.

`Store`, `Snapshot` and `Batch` values can be captured by spawned tasks and threads. `tests/concurrent_test.ei` runs writers and readers on tasks and on dedicated threads; `tests/group_commit_test.ei` runs writers on threads with `Always`, with slow, failing and interrupted fsyncs.

## Benchmark

`bench/bench.ei` (not part of the tests) measures the operations with 16-byte keys and 100-byte values. Build it with optimization and run it:

```sh
eider eiderc build bench/bench.ei -o target/bench && target/bench [dir]
```

The numbers below are from one run on the development machine: a virtual machine with 4 shared cores, the store on an ext4 file system on a virtual disk. Its `fdatasync` returns in about 0.2 ms, which a real disk that flushes its cache does not do; with `Always`, expect one device flush per write on real hardware. The numbers vary by 10 to 20 percent between runs. They are a description of this machine, not a claim about others.

| Operation | Time each | Per second |
|---|---|---|
| put, random keys, `Always` (2000 writes) | 220 µs | 4500 |
| batch of 25 puts, `Always` (400 batches) | 830 µs | 1200 batches (30000 items) |
| put, random keys, `Always`, 1 thread (4000 writes in all) | | 3800 |
| the same from 2 threads | | 4600 together |
| the same from 4 threads | | 7000 together |
| the same from 8 threads | | 10100 together |
| the same from 16 threads | | 10900 together |
| put, ascending keys, `Never` (50000 writes into an empty store) | 34 µs | 29000 |
| put, random existing keys, `Never` (50000 writes, 50000 entries) | 57 µs | 17500 |
| batch of 25 puts, `Never` (2000 batches) | 1.0 ms | 980 batches (24500 items) |
| read a version, then `put_if` on it, `Never` | 57 µs | 17400 |
| get, random keys, cached | 1.4 µs | 700000 |
| scan of all 50000 entries, forward or reverse | 0.25 µs per entry | 4 million entries |
| scan of 25 entries from a random key | 4.6 µs | 215000 scans |
| get on 4 threads while one thread writes | | 865000 together |
| put, `Never`, while 4 threads read | 56 µs | 17900 |
| compact, 50000 entries (6.7 MB of live data) | 31 ms in all | |
| check, 50000 entries | 9 ms in all | |
| open of the compacted file | 0.6 ms | |

The rows with several threads are group commit: the threads' writes share fsyncs (before 0.10.1 every row was about 4000, one fsync per write whatever the number of threads). They are the middle of three runs; single runs with 16 threads were between 8700 and 12400. The gain depends on how long an fsync takes compared with the writing of a block: on this machine an fsync is as short as the write, and a disk with a slower flush gains more.

The write numbers with `Never` include automatic compactions: 138 of them ran during the run, each when the file had grown from 6.7 MB to three times that. A put of a 100-byte value appends about 10 kB (three tree levels at 4096-byte nodes), which is where the write time goes. A batch of 25 random keys changes about 25 leaves and costs about as much as 18 single puts without fsync, and far less than 25 with it.

On the 9p mount that holds this repository on the development machine, every file operation is many times slower; see the note under Developing.

## Developing

```sh
sh scripts/build.sh     # check every module
sh scripts/test.sh      # build, then run tests/*.ei and examples/*/tests/*.ei against their .out files
EIDER_TOOLCHAIN=../eider-lang sh scripts/test.sh   # the same, against an eider-lang checkout
KV_TEST_DIR=/var/tmp/kv sh scripts/test.sh         # the tests' stores go under that directory
```

The tests:

| Test | What it does |
|---|---|
| `tests/format_test.ei` | XXH64 against reference values; header, records, nodes as bytes and their searches, the commit record. |
| `tests/keys_test.ei` | `kv.keys`: the order of 234256 pairs of encoded keys, `split`, prefixes. |
| `tests/ops_test.ei` | Every operation of the API on small stores, results printed: conditions, batches, limits, scans, cursors, snapshots, close and reopen, the lock, compaction, files that are not stores. |
| `tests/model_test.ei` | 7 deterministic pseudo-random workloads (18000 batches in all, with conditions, deletes, large values, snapshots, compactions and reopens) compared with an in-memory model after every step: gets, scans in both directions with limits, and the whole content. |
| `tests/crash_test.ei` | Crash injection: the file of a workload is cut at every byte offset (6602 offsets for the short workload, dense samples for the others), single bytes are changed, 512-byte sectors are zeroed, bytes are appended; after each, the store is opened and must hold exactly the batches before the damage, never part of one, and the file must have been cut back. Also after a compaction and with a leftover `data.tmp`. |
| `tests/concurrent_test.ei` | 2 batch writers, 4 compare-and-set incrementers and 4 readers (2 tasks, 2 dedicated threads) on one store with small nodes and automatic compaction; readers check that every state they see is the result of whole batches. Run again under ThreadSanitizer when the C compiler has it. |
| `tests/fault_test.ei` | Each kind of I/O failure once, injected below the store's file operations: a failed and a short write, no space, a failed fsync with each sync option, an fsync that fails once, failures in a compaction (write, rename, directory fsync), failed and short reads, every operation of `open` failed in turn. Prints what the caller got, what the store does next, what a reopen finds, and what is left after a power loss. |
| `tests/fault_model_test.ei` | 1600 episodes of the model test's workloads on the fault layer: a fault of a random kind at a random operation, or a halt of all I/O, then a power loss that keeps a random part of the unsynced changes, then `open` and a comparison with the model: every write acknowledged as durable is there, the content is the state after some whole write, `check()` passes and the store takes writes. |
| `tests/read_only_test.ei` | `open_read_only`: reads, refused writes, the shared lock against `open` in one process and from a second process (the test starts itself again), a crashed file and a leftover `data.tmp` read without one write, truncate, sync, rename or remove (counted by the fault layer), a directory without write permission, read faults. |
| `tests/group_commit_test.ei` | 16 threads writing with `Always` and a slow fsync: fewer fsyncs than half the writes, and a watcher that checks that every state a reader sees is already on the simulated disk; one writer still does one fsync per write; conditions and automatic compaction under group commit; `sync`, `compact` and `close` from another thread; 60 runs with a halt, a failed fsync or another fault at a random operation followed by a power loss, where every acknowledged write must be found. Run again under ThreadSanitizer when the C compiler has it. |
| `tests/readme_test.ei` | The examples of this README. |
| `examples/table/tests/table_test.ei` | The example program's output. |

The tests keep their stores under `target/` unless `KV_TEST_DIR` names another directory. The crash and model tests open stores several thousand times; they take about 10 seconds each on a local file system and a few minutes when `target/` is on a slow network mount. `KV_TEST_DIR` is for that case.

The scripts use the toolchain [`eider`](https://github.com/klxdev/eider-lang/blob/main/docs/site/tooling/eider.md) picks: `$EIDER_TOOLCHAIN` (an installed toolchain's directory, or an eider-lang checkout for unreleased work), else the installed release for `eider.toml`'s `eider = "0.10"`. Without either they stop with exit 2 and say so. The package has no dependencies beyond the toolchain's `core` and `std`.

The modules: `kv.ei` (the API, the writer, recovery, compaction), `tree.ei` (the B+tree: lookups and scans on encoded nodes, the changes of one batch, the bottom-up builder, the audit of `check`), `format.ei` (bytes: checksums, header, records, nodes, the commit record), `keys.ei` (`kv.keys`), `file.ei` (the file operations the store uses, each either the operating system's or, for the tests, a simulated disk with faults and power losses; not part of the API).

## Versions

`VERSION` and `eider.toml` hold this package's version (semver). Before 1.0 its MAJOR.MINOR follows the Eider toolchain it goes with (`eider = "0.10"`) and its PATCH is its own; CHANGELOG.md lists the releases. A release is tagged `v<version>`, which is what `version = "..."` in a dependent's `eider.toml` resolves to. The file format has its own version number in the header (1); a later release that changes the format will say so in the changelog.
