# Errors and limits

Nothing raises on bad input. `PbReader.err` and `PbMessage.err` hold the first error code, `wire_is_valid` returns one, and `error_name(code)` gives a short text. Fields read before an error stay available.

| Code | Meaning |
|---|---|
| `ERR_OK` (0) | no error |
| `ERR_TRUNCATED` | input ends inside a value |
| `ERR_VARINT` | varint longer than 10 bytes, or a tenth byte above 1 |
| `ERR_WIRE_TYPE` | wire type 6 or 7 |
| `ERR_FIELD_NUMBER` | field number 0 or above 536870911 |
| `ERR_LENGTH` | a length exceeds the remaining input |
| `ERR_GROUP` | unbalanced or mismatched group |
| `ERR_DEPTH` | groups nested deeper than `max_depth` |
| `ERR_UTF8` | defined for invalid UTF-8; no function sets it, use `pb_string_ok` |
| `ERR_LIMIT` | input or field count over the limit |
| `ERR_TYPE` | a `PbReader.read_*` call did not match the wire type |

```tigr
import tigr_protobuf as pb

def main() -> None:
    bad = pb.pb_decode([8, 1, 18, 9, 65])        # field 2 claims 9 bytes, 1 is left
    print(pb.error_name(bad.err))                # length exceeds input
    print(pb.pb_get_varint(bad, 1))              # 1

main()
```

## Limits

| Limit | Default | Set with |
|---|---|---|
| Start-group nesting | 100 (`DEFAULT_MAX_DEPTH`) | `max_depth` of `pb_decode`, `wire_is_valid`, `pb_get_message`, `pb_get_repeated_messages`, or `PbReader.max_depth` |
| Input size | 268435456 bytes (`DEFAULT_MAX_BYTES`) | `max_bytes` of `pb_decode` |
| Field count | 4194304 (`DEFAULT_MAX_FIELDS`) | `max_fields` of `pb_decode` |

`max_depth` counts groups only. Embedded messages are decoded one level per call, so bound your own recursion when a schema nests messages in themselves.

Every length is checked against the remaining input before use. Non-minimal varints are accepted, as Go protobuf and prost do.
