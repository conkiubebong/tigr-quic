# Variable-length integers

[Index](README.md)

The two high bits of the first byte select the encoded length. The rest is the value, big-endian.

| First two bits | Length | Largest value |
|---|---|---|
| `00` | 1 byte | 63 |
| `01` | 2 bytes | 16383 |
| `10` | 4 bytes | 1073741823 |
| `11` | 8 bytes | `VARINT_MAX` = 4611686018427387903 (2^62 - 1) |

## API

| Name | Behaviour |
|---|---|
| `VARINT_MAX` | largest value that can be encoded |
| `quic_encode_varint(value)` | the shortest encoding as `list[int]`; raises `ValueError` outside `0..VARINT_MAX` |
| `quic_decode_varint(buf, offset)` | `[value, next_offset]`; offsets count bytes |
| `varint_len_from_prefix(first_byte)` | 1, 2, 4 or 8, from the first byte alone |

The names start with `quic_` so they do not collide with the protobuf `encode_varint` of tigr-binformat.

## Example

```tigr
from varint import quic_encode_varint, quic_decode_varint, varint_len_from_prefix

def main() -> None:
    encoded = quic_encode_varint(15293)
    print(encoded)                              # [123, 189]
    print(varint_len_from_prefix(encoded[0]))   # 2
    decoded = quic_decode_varint(encoded, 0)
    print(decoded)                              # [15293, 2]

main()
```

## Several integers in one buffer

Pass the returned offset to the next call.

```tigr
from varint import quic_decode_varint

def main() -> None:
    buf = [37, 123, 189]
    first = quic_decode_varint(buf, 0)
    second = quic_decode_varint(buf, first[1])
    print(first[0])     # 37
    print(second[0])    # 15293

main()
```

## Invalid input

```tigr
from varint import quic_encode_varint

def main() -> None:
    try:
        quic_encode_varint(-1)
    except ValueError:
        print("out of range")

main()
```

Decoding does not check the buffer length first. Call it only on a complete integer: compare `varint_len_from_prefix(buf[offset])` with the bytes that remain. A longer encoding than necessary is decoded too, so `[64, 37]` gives 37.
