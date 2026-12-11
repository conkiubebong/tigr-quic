# Module map

Generated from the current .tg source tree for **tigr-quic**.

- Distribution/import identifiers: `packet, varint`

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
