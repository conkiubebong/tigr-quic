# Long packet headers

[Index](README.md)

These helpers cover the long header of the Initial packet type, which carries a token. The fields, in order:

| Field | Size |
|---|---|
| first byte | 1 byte |
| version | 4 bytes, big-endian |
| DCID length, DCID | 1 byte, then the bytes |
| SCID length, SCID | 1 byte, then the bytes |
| token length, token | [varint](varint.md), then the bytes |
| Length | [varint](varint.md) |

The packet number and the protected payload follow on the wire. They are not handled here.

## Build

`build_long_header(first_byte, version, dcid, scid, token, payload_len)` returns a `list[int]` that ends after the Length field.

- `first_byte` is written as given; set the form, fixed, type and packet number length bits yourself.
- `dcid`, `scid` and `token` are `list[int]`. Connection ID lengths are not checked; RFC 9000 limits them to 20 bytes for QUIC version 1.
- `payload_len` is the value of the Length field: packet number plus protected payload.

## Read

`parse_long_header(buf)` returns `[header_form, fixed_bit, packet_type, version, length, next_offset]`. `next_offset` is where the packet number starts. The connection IDs and the token are skipped, not returned.

It assumes a complete Initial-style header. It does not check the header form, the packet type or the buffer length, so validate untrusted input before the call.

## Example

```tigr
from packet import build_long_header, parse_long_header

def main() -> None:
    dcid = [1, 2, 3, 4]
    scid = [5, 6]
    token: list[int] = []
    header = build_long_header(0xc0, 1, dcid, scid, token, 1200)
    print(len(header))    # 16

    fields = parse_long_header(header)
    print(fields)         # [1, 1, 0, 1, 1200, 16]

main()
```
