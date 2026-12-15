# Module map

**tigr_quic**: QUIC variable-length integers and Initial-style long packet headers.

- Distribution: `tigr_quic`. Import names: `tigr_quic`, `packet`, `varint`.
- Dependencies: none.

## Capabilities

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode or decode a QUIC variable-length integer | `quic_encode_varint`, `quic_decode_varint`, `varint_len_from_prefix` | `tigr_quic/_varint.tg` |
| Build or read a QUIC Initial-style long packet header | `build_long_header`, `parse_long_header` | `tigr_quic/_headers.tg` |

Byte buffers must be complete and validated by the caller. Transport, TLS and packet protection are outside the package.

## Source ownership

- `tigr_quic/__init__.tg`: main import; re-exports `tigr_quic._varint` and `tigr_quic._headers`.
- `tigr_quic/_varint.tg`: integer encoding and `VARINT_MAX`; imports nothing.
- `tigr_quic/_headers.tg`: long header build and parse; imports `tigr_quic._varint`.
- `packet.tg`: public import `packet`; imports `varint` and `tigr_quic._headers`.
- `varint.tg`: public import `varint`; imports `tigr_quic._varint`.

## Public API

- `VARINT_MAX`
- `quic_encode_varint(value)`
- `quic_decode_varint(buf, offset)`
- `varint_len_from_prefix(first_byte)`
- `build_long_header(first_byte, version, dcid, scid, token, payload_len)`
- `parse_long_header(buf)`

## Documentation and tests

- [docs/README.md](docs/README.md)
- `tests/test_quic.tg`: tests through `varint` and `packet`.
- `tests/quic_slice.tg`: self-contained earlier version of the same checks.
