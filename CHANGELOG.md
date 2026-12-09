# Changelog

eider-kv's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.0

For Eider 0.10. The first release (eider-lang #232).

- `kv`: a persistent embedded ordered key-value store in one directory. `open` with options, `get`, `version`, `put`, `delete`, `put_if` and `delete_if` (conditions on a key's version, absence or presence), `write` for atomic batches with conditions, `scan` and `cursor` over ranges and prefixes in both directions with a limit, `snapshot`, `sync`, `compact`, `check`, `stats`, `close`.
- The file: an append-only copy-on-write B+tree with a checksum on every record, format version 1. Recovery cuts the file back to the last complete write. The sync option is `Always`, `Every(ms)` or `Never`.
- `kv.keys`: a partition key and a sort key as one ordered key.
- `examples/table`: state shaped like a DynamoDB table. `bench/bench.ei`: a benchmark.
