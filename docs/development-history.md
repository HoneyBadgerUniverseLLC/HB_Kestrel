# Development history

## Design provenance

The Kestrel (1982) and Kestrel 16 (1992) designs descend from the HB-1 and HB-2
computer systems that originated in [Time Warp Universe](https://github.com/James-HoneyBadger/Time_Warp_Universe)
(now Time Warp Studio). Those systems were a C++20/Qt 6 implementation; this
repository reimplements the same fictional computers in Rust on real 6502 and
65C816 processors, with machine-code ROMs rather than host-language
interpreters. The original HB-1 and HB-2 implementations are preserved in Time
Warp Universe's `archive/time-warp-universe` branch and
`archive/time-warp-universe-31.0.2` tag, and the transfer is recorded in that
repository's `docs/migration/`.

## The C++ to Rust migration

HB Computers began with a C++20/Qt 6 implementation and migrated to Rust and egui crate by crate. The older implementation remains in Git history; it is not required to build or run the current repository.

During the migration, differential comparisons against separately generated C++ artifacts helped locate differences in processor behavior, including missing INC/DEC flag updates in the 6502 core. These historical comparisons are not a claim that the current CI reruns the old C++ implementation.

For current implementation and verification see [Architecture](ARCHITECTURE.md), [Programmer’s Guide](programmers-guide.md), and the [Rust workspace guide](../rust/README.md).
