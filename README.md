# tigr_protobuf

Protocol Buffers wire format for Tigr over byte lists (`list[int]`, each element 0..255): varints, ZigZag, fixed32 and fixed64, length-delimited and packed fields, groups, unknown-field preservation, a schema-light message API and strict limits. There is no `.proto` compiler. Tested on Windows x64 and Linux x64.

## Install

```
daomai install tigr_binformat-0.3.0
daomai install tigr_protobuf
```

Installing does not pull dependencies, hence the first line.

## Quick start

```tigr
import tigr_protobuf as pb

def main() -> None:
    m = pb.pb_new()
    pb.pb_add_varint(m, 1, 150)
    pb.pb_add_string(m, 2, "testing")
    wire = pb.pb_encode(m)                   # 08 96 01 12 07 ... : list[int]

    got = pb.pb_decode(wire)
    assert got.err == pb.ERR_OK
    print(pb.pb_get_int32(got, 1))           # 150
    print(pb.pb_get_string(got, 2))          # testing

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `tigr_protobuf` | messages, writers, the pull reader, error codes and the 0.1 string helpers | [Messages](protobuf/docs/messages.md), [Wire level](protobuf/docs/wire.md) |
| `protobuf` | the same API under the main name (not in v0.2.0; comes with the next release) | [Getting started](protobuf/docs/getting-started.md) |

Upgrading from 0.1: the string helpers still work, see [the 0.1 API](protobuf/docs/legacy.md).

Full index: [protobuf/docs/README.md](protobuf/docs/README.md). Licence: [MIT](protobuf/LICENSE).
