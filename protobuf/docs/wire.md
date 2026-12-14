# Wire level

Use these when you do not want a `PbMessage`: write fields straight into a list, or walk the input field by field. Field numbers are 1..536870911 (`MAX_FIELD_NUMBER`). Wire types are `WIRE_VARINT`, `WIRE_I64`, `WIRE_LEN`, `WIRE_SGROUP`, `WIRE_EGROUP` and `WIRE_I32`.

## Writers

Every `put_*` and `field_*` function appends to the list you pass. The writers do not check field numbers.

| Function | Behavior |
|---|---|
| `put_varint(out, v)`, `varint_size(v)` | Base-128 varint of a 64-bit pattern (negative: 10 bytes), and its size. |
| `zigzag64(n)`, `unzigzag64(u)`, `zigzag32(n)`, `unzigzag32(u)` | ZigZag mapping. |
| `put_tag(out, field, wire)` | Field key. |
| `put_fixed32`, `put_fixed64`, `put_float`, `put_double` | Little-endian values without a key. |
| `put_len_bytes(out, data)` | Length prefix and bytes. |
| `field_varint_bytes`, `field_int32_bytes`, `field_sint_bytes`, `field_bool_bytes`, `field_fixed32_bytes`, `field_fixed64_bytes`, `field_float_bytes`, `field_double_bytes`, `field_len_bytes` | Key plus value, `(out, field, value)`. |
| `field_packed_varints_bytes`, `field_packed_sints_bytes`, `field_packed_fixed32_bytes`, `field_packed_fixed64_bytes`, `field_packed_floats_bytes`, `field_packed_doubles_bytes` | Packed repeated field; nothing for an empty list. |

## Reader

`PbReader(data, start, end)` is a pull parser over `data[start:end]` that does not copy the input.

- `next()` reads the next field key. It returns False at the end or on error; check `err`.
- After True, `field` and `wire` describe the field. Consume the value with exactly one of the calls below before the next `next()`.

| Call | Consumes |
|---|---|
| `read_varint()` | a varint, as a 64-bit pattern |
| `read_fixed32()`, `read_fixed64()` | a fixed-width value |
| `read_len()` | a length-delimited value; returns its length, payload is `data[span_start:span_end]` |
| `skip()` | any value, including a whole group (the span then covers the group body) |

A `read_*` call that does not match the wire type sets `ERR_TYPE`. The fields are `data`, `pos`, `end`, `err`, `field`, `wire`, `span_start`, `span_end` and `max_depth`.

To parse an embedded message, give its span to another `PbReader` over the same list.

```tigr
import tigr_protobuf as pb

def main() -> None:
    inner: list[int] = []
    pb.field_sint_bytes(inner, 1, -5)
    wire: list[int] = []
    pb.field_varint_bytes(wire, 1, 150)
    pb.field_len_bytes(wire, 2, inner)

    r = pb.PbReader(wire, 0, len(wire))
    while r.next():
        if r.field == 1 and r.wire == pb.WIRE_VARINT:
            print(r.read_varint())                      # 150
        elif r.field == 2 and r.wire == pb.WIRE_LEN:
            r.read_len()
            sub = pb.PbReader(wire, r.span_start, r.span_end)
            while sub.next():
                print(pb.unzigzag64(sub.read_varint()))  # -5
            assert sub.err == pb.ERR_OK
        else:
            r.skip()
    assert r.err == pb.ERR_OK

main()
```

## Validation

| Function | Behavior |
|---|---|
| `wire_is_valid(data, max_depth=100) -> int` | `ERR_OK` or the first error at wire level. Embedded messages are not entered. |
| `string_is_valid(data, start, end) -> bool` | Is `data[start:end]` well-formed UTF-8. |
