# Getting started

## Install

```
daomai install tigr-binformat-0.2.0
daomai install tigr-protobuf
```

`tigr-protobuf` depends on `tigr-binformat` v0.2.0, and installing does not pull dependencies. Then run your program with `daomai run app.tg`.

Import `tigr_protobuf`. The name `protobuf` gives the same API; it is not in release v0.2.0 and comes with the next one.

Tested on Windows x64 and Linux x64.

## A first message

Without a `.proto` compiler you choose the field numbers and types yourself. This program writes what a schema like `{int32 id = 1; string name = 2; int32 delta = 3; repeated uint32 sizes = 4;}` describes, then reads it back.

```tigr
import tigr_protobuf as pb

def main() -> None:
    m = pb.pb_new()
    pb.pb_add_varint(m, 1, 150)
    pb.pb_add_string(m, 2, "testing")
    pb.pb_add_varint(m, 3, -1)                      # negative int32/int64: ten-byte varint
    pb.pb_add_packed_varints(m, 4, [3, 270, 86942])
    wire = pb.pb_encode(m)                          # 08 96 01 12 07 ... : list[int]

    got = pb.pb_decode(wire)
    assert got.err == pb.ERR_OK
    print(pb.pb_get_string(got, 2))                 # testing
    print(pb.pb_get_int32(got, 3))                  # -1
    print(len(pb.pb_get_repeated_varints(got, 4)))  # 3

main()
```

Next: [Messages](messages.md) for every accessor, or [Wire level](wire.md) to work without building a message.
