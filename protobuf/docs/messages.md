# Messages

A `PbMessage` is the list of wire fields in their original order. You name the type when you read a field (`pb_get_sint64(msg, 5)`), as generated code would.

## Decode and encode

| Function | Behavior |
|---|---|
| `pb_decode(data, max_depth=100, max_bytes=268435456, max_fields=4194304) -> PbMessage` | Split `data` into fields. Check `msg.err`; see [Errors and limits](errors-and-limits.md). |
| `pb_encode(msg) -> list[int]` | Serialise the fields in their current order. |
| `pb_new() -> PbMessage` | An empty message. |

A decoded message shares your input list until a payload is appended to it, which copies the list first. Do not change the input while you use the message.

Unknown fields survive `pb_encode` because nothing is dropped. Varints are written minimally, so the output equals the input unless the input used non-minimal varints.

## Read scalar fields

The last occurrence of a scalar wins. A field whose wire type does not fit the requested type is ignored, not an error. An absent field gives the default.

| Protobuf type | Function |
|---|---|
| `uint64`, `int64`, enum | `pb_get_varint(msg, number, default=0)` |
| `int32` | `pb_get_int32` (low 32 bits, sign-extended) |
| `uint32` | `pb_get_uint32` |
| `sint32`, `sint64` | `pb_get_sint32`, `pb_get_sint64` |
| `bool` | `pb_get_bool` |
| `fixed32`, `sfixed32` | `pb_get_fixed32`, `pb_get_sfixed32` |
| `fixed64`, `sfixed64` | `pb_get_fixed64` |
| `double`, `float` | `pb_get_double`, `pb_get_float` (0.0 when absent; use `pb_has`) |
| `bytes` | `pb_get_bytes` (a copy; empty when absent) |
| `string` | `pb_get_string`, `pb_string_ok` |

The integer and bool functions take an optional `default`; the float, bytes and string functions do not.

A Tigr `int` is signed 64-bit, so `uint64` and `fixed64` values above 2^63-1 come back as the same 64 bits and look negative. `tigr_binformat.u64_to_text` prints them as unsigned.

`pb_get_string` decodes ill-formed UTF-8 with U+FFFD. proto3 requires `string` to be UTF-8: `pb_string_ok(msg, number)` returns False when the last occurrence is not.

## Read repeated fields

Numeric fields may be packed, unpacked or both mixed.

| Function | Returns |
|---|---|
| `pb_get_repeated_varints` | 64-bit patterns |
| `pb_get_repeated_int32` | `int32` values |
| `pb_get_repeated_sint64` | ZigZag-decoded `sint32` or `sint64` values |
| `pb_get_repeated_fixed32`, `pb_get_repeated_fixed64` | fixed-width values |
| `pb_get_repeated_floats`, `pb_get_repeated_doubles` | floats |
| `pb_get_repeated_strings` | every `string` occurrence |
| `pb_count_len(msg, number)`, `pb_get_len_at(msg, number, index)` | count of length-delimited occurrences and one payload (for repeated `bytes`) |

A malformed packed run sets `msg.err`, so check it again after these reads.

## Embedded messages

| Function | Behavior |
|---|---|
| `pb_get_message(msg, number, max_depth=100)` | Decode the embedded message; several occurrences are merged, as protobuf specifies. Absent gives an empty message. |
| `pb_get_repeated_messages(msg, number, max_depth=100)` | Each occurrence decoded on its own, in wire order. |

Each returned message has its own `err`.

```tigr
import tigr_protobuf as pb

def main() -> None:
    order = pb.pb_new()
    for name in ["bolt", "nut"]:
        item = pb.pb_new()
        pb.pb_add_string(item, 1, name)
        pb.pb_add_sint(item, 2, -7)
        pb.pb_add_message(order, 1, item)

    got = pb.pb_decode(pb.pb_encode(order))
    assert got.err == pb.ERR_OK
    for item in pb.pb_get_repeated_messages(got, 1):
        assert item.err == pb.ERR_OK
        print(pb.pb_get_string(item, 1) + " " + str(pb.pb_get_sint64(item, 2)))

main()
```

## Build and edit

| Function | Appends |
|---|---|
| `pb_add_varint` | `int32`, `int64`, `uint32`, `uint64`, enum |
| `pb_add_sint` | `sint32`, `sint64` |
| `pb_add_bool` | `bool` |
| `pb_add_fixed32`, `pb_add_fixed64` | fixed-width integers |
| `pb_add_float`, `pb_add_double` | floats |
| `pb_add_bytes`, `pb_add_string` | `bytes`, `string` (NUL is allowed) |
| `pb_add_message`, `pb_add_group` | an embedded message, or a (deprecated) group |
| `pb_add_packed_varints`, `pb_add_packed_sints`, `pb_add_packed_fixed32`, `pb_add_packed_fixed64`, `pb_add_packed_floats`, `pb_add_packed_doubles` | a packed repeated field; nothing for an empty list |

All take `(msg, number, value)`. Appending does not replace earlier fields; to replace a value, call `pb_clear` first.

| Function | Behavior |
|---|---|
| `pb_has(msg, number)` | Is the field present. |
| `pb_clear(msg, number)` | Remove every field with this number. |
| `pb_field_count(msg)` | Number of wire fields (a packed field counts once). |
| `pb_unknown_numbers(msg, known)` | Field numbers not in `known`, without repeats. |
| `pb_dump(msg)` | `number:wire:value` per field, payloads in hex, for debugging. |

`msg.fields` holds `PbField` objects with `number`, `wire`, `v` (varint or fixed bits), and `start`, `end` (payload span in `msg.buf`).
