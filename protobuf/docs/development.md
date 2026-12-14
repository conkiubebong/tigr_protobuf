# Development

## Design

The 0.1 module worked on `str`, had no negative numbers and found fields by scanning. The wire format is bytes, so the current API is built on byte lists.

- **Sans-IO.** `PbReader` is a cursor over a region of a list you supply; it never copies the input. An embedded message is parsed by another reader over the same list (the idea of `bytes::Bytes`).
- **64-bit patterns.** `uint64`, `int64` and `fixed64` travel as the same 64 bits of a Tigr `int`. `int32` is the low 32 bits sign-extended, and a negative value is written as ten bytes.
- **Schema-light.** A message is its list of wire fields, so unknown fields survive re-encoding. Go protobuf also keeps unknown fields; prost drops them.
- **proto3 semantics.** Last scalar wins, packed and unpacked repeated fields mix, a twice-present embedded message is merged.
- **Groups** are skipped safely and preserved, and written back with their end tag.
- **No exceptions.** Failures are [error codes](errors-and-limits.md).

## Tests

Run from the repository root, with `tigr-binformat` checked out beside it.

```sh
daomai run --path . --path ../tigr-binformat tests/test_protobuf.tg       # known answers, 94 checks
daomai run --path . --path ../tigr-binformat tests/protobuf_probe.tg      # 0.1 string API
powershell -NoProfile -ExecutionPolicy Bypass -File tests/diff/run_diff.ps1   # differential
```

The known-answer test covers vectors from the protobuf encoding guide, varint and ZigZag boundaries, proto3 semantics, groups, error codes and limits.

The differential run needs Rust and Go; the environment variables that locate the tools are listed at the top of `tests/diff/run_diff.ps1`. It builds a proto3 message `Everything` with 23 fields covering the scalar types, a nested message and packed repeated fields, generates 3000 cases, 5193 raw inputs (many of them mutated) and 1302 UTF-8 inputs, and compares with Rust `prost` 0.14.6 and Go `google.golang.org/protobuf` 1.36.12: encoded bytes, decoded values and accept/reject decisions. There are no mismatches apart from these known differences:

- group recursion is limited to 100 in Tigr and prost, 10000 in Go;
- prost omits `-0.0`;
- Go quiets signalling `float32` NaN.

## Performance

`tests/bench_protobuf.tg` measures throughput. These figures were measured with the DaoMai 0.2.4 native release build on Windows x64, one core:

| Workload | Throughput |
|---|---|
| `pb_decode` of 2000 nested rows (106 KB) plus `pb_get_repeated_messages` and two field reads | about 27 MB/s |
| `pb_encode` of a decoded 106 KB message | about 68 MB/s |
| packed `uint64` decode, 100 000 values (332 KB), via `pb_get_repeated_varints` | about 88 MB/s (26 M values/s) |

```sh
daomai build tests/bench_protobuf.tg --path . --path ../tigr-binformat --release -o bench
./bench 100 decode    # validate | decode | encode | packed
```

## Origin

Implemented from the [Protocol Buffers encoding specification](https://protobuf.dev/programming-guides/encoding/). Behavior was checked against Rust `prost` (Apache-2.0) and Go `google.golang.org/protobuf` (BSD-3-Clause), used by the differential tests only; no code was copied from them.
