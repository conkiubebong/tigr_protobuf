# The 0.1 string API

Version 0.2.0 made byte lists the main API. Nothing was removed: the six string functions of 0.1 are unchanged and still exported. They keep their limits: a string holds one byte per character, there are no negative numbers, and lookups return the first match only. New code should use [messages](messages.md) or the [wire level](wire.md).

The module became a package in 0.2.0 and depends on `tigr-binformat` v0.2.0. The import name `tigr_protobuf` did not change.

| Function | Behavior |
|---|---|
| `encode_varint(value) -> str` | `""` for a negative value. |
| `decode_varint(raw, offset=0, limit=10) -> list[int]` | `[value, next_offset]`, or `[-1, offset]` when invalid. |
| `field_varint(field, value) -> str` | A varint field; `""` for a bad field number or a negative value. |
| `field_text(field, value, max_bytes=1048576) -> str` | A length-delimited field; `""` for a bad field number or a value over `max_bytes`. |
| `first_varint(raw, wanted_field, max_bytes=1048576) -> int` | First varint with this number; -1 when absent or invalid. |
| `first_text(raw, wanted_field, max_bytes=1048576) -> str` | First length-delimited value with this number; `""` when absent or invalid. |

```tigr
import tigr_protobuf as pb

def main() -> None:
    message = pb.field_varint(1, 150) + pb.field_text(2, "tigr")
    print(pb.first_varint(message, 1))    # 150
    print(pb.first_text(message, 2))      # tigr

main()
```
