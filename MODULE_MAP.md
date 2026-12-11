# Module map

Generated from the current .tg source tree for **tigr-quic**.

- Distribution/import identifiers: `packet, varint`

## Capabilities

Install with `daomai install tigr-quic`. Imports: `packet`, `varint`. No external Tigr packages. Verified targets: Windows x64 and Linux x64. See the [consumer example](README.md#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode or decode a QUIC variable-length integer | `quic_encode_varint`, `quic_decode_varint`, `varint_len_from_prefix` | `quic_wire/packet/varint.tg` |
| Build or read a QUIC Initial-style long packet header | `build_long_header`, `parse_long_header` | `quic_wire/packet/headers.tg` |

Supply complete, prevalidated byte buffers. Packet helpers cover the token-bearing Initial-style long header. Transport, TLS and packet protection are outside the package.

## Source ownership

- `quic_wire/exports/packet.tg`
- `quic_wire/exports/varint.tg`
- `quic_wire/packet/headers.tg`
- `quic_wire/packet/varint.tg`

## Public API

- `quic_wire/packet/headers.tg` — `build_long_header(first_byte, version, dcid, scid, token, payload_len)`
- `quic_wire/packet/headers.tg` — `parse_long_header(buf)`
- `quic_wire/packet/varint.tg` — `quic_decode_varint(buf, offset)`
- `quic_wire/packet/varint.tg` — `quic_encode_varint(value)`
- `quic_wire/packet/varint.tg` — `varint_len_from_prefix(first_byte)`

## Dependencies

- `quic_wire/exports/packet.tg` → `quic_wire.packet.headers`
- `quic_wire/exports/packet.tg` → `varint`
- `quic_wire/exports/varint.tg` → `quic_wire.packet.varint`
- `quic_wire/packet/headers.tg` → `varint`
