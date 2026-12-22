# rattle-lsm

Log-Structured Merge-Tree (`LSM-Tree`) storage engine layering `MemTable`, `rattle-wal` recovery, immutable `rattle-sstable` runs, tombstones & compaction — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_lsm`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_lsm_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
