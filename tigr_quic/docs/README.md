# tigr_quic documentation

Two pieces of the QUIC wire format, written in pure Tigr: variable-length integers (RFC 9000 Section 16) and an Initial-style long packet header (RFC 9000 Section 17.2).

| Page | Contents |
|---|---|
| [Variable-length integers](varint.md) | encode, decode, read the length from the first byte |
| [Long packet headers](long-header.md) | build and read an Initial-style header |

## Imports

| Import | Names |
|---|---|
| `tigr_quic` | everything below |
| `varint` | `VARINT_MAX`, `quic_encode_varint`, `quic_decode_varint`, `varint_len_from_prefix` |
| `packet` | `build_long_header`, `parse_long_header`, `quic_encode_varint`, `quic_decode_varint` |

The standard library already has a module named `quic`, so this module's main import is `tigr_quic`.

`tigr_quic` is newer than release v0.2.1. That release provides `packet` and `varint` only; `tigr_quic` is available from a source checkout (`--path <repository>`) until the next release.

## Byte buffers

Wire bytes are a `list[int]` with values from 0 to 255.

## Scope

There is no connection handling, TLS or packet protection, and no packet number or payload processing.

## Platforms

[update.json](../../update.json) lists `windows-x64` and `linux-x64` as verified targets.

## Tests

From the repository root:

```sh
daomai run --path . tests/test_quic.tg
```

`tests/test_quic.tg` checks the RFC 9000 Appendix A.1 integer examples, the largest value of several length tiers and two header round trips. `tests/quic_slice.tg` is the earlier single-file version of the same checks; it carries its own copy of the code and needs no imports:

```sh
daomai run tests/quic_slice.tg
```
