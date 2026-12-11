# tigr-quic

Encode QUIC variable integers and construct packet headers.

## Capabilities

Install with `daomai install tigr-quic`. Imports: `packet`, `varint`. No external Tigr packages. Verified targets: Windows x64 and Linux x64. See the [consumer example](#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode or decode a QUIC variable-length integer | `quic_encode_varint`, `quic_decode_varint`, `varint_len_from_prefix` | `quic_wire/packet/varint.tg` |
| Build or read a QUIC Initial-style long packet header | `build_long_header`, `parse_long_header` | `quic_wire/packet/headers.tg` |

Supply complete, prevalidated byte buffers. Packet helpers cover the token-bearing Initial-style long header. Transport, TLS and packet protection are outside the package.

## Install

Run from the consumer project's directory.

```sh
daomai install tigr-quic
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-quic/releases/latest) to `daomai install`.

## Import

Save as `app.tg` and run `daomai run app.tg` after installation.

```tigr
from varint import quic_encode_varint, quic_decode_varint

encoded = quic_encode_varint(15293)
decoded = quic_decode_varint(encoded, 0)
assert decoded[0] == 15293 and decoded[1] == 2
```

The `tigr-quic` distribution exposes `packet` and `varint` with no external module dependencies.

The source tree keeps public entry files in `quic_wire/exports/`. The release ZIP exposes the names listed above directly.

The standalone protocol example is in `examples/quic_slice.tg`.

## Test

From this repository, check out any dependency repos beside it and run the release-profile test.

```sh
daomai build tests/test_quic.tg --path . --path quic_wire/exports --release -o module-test
./module-test
```

On Windows use `module-test.exe` for the output and executable. Verified native hosts: windows-x64, linux-x64.

## Metadata and license

[update.json](update.json) records the release ZIP, SHA-256, public imports and dependencies.

[LICENSE](LICENSE)

## API reference

Pass wire bytes as `list[int]` with values from 0 to 255. The decoding helpers require complete, prevalidated input; they do not check every length before indexing. Packet helpers cover only the token-bearing Initial-style long header. Connection management, TLS and packet protection are outside this module.

| Import | API | Behavior |
| --- | --- | --- |
| `varint` | `VARINT_MAX` | Largest QUIC varint, `2**62 - 1`. |
| `varint` | `quic_encode_varint(value)` | Return the shortest 1-, 2-, 4- or 8-byte encoding. Raise `ValueError` outside `0..VARINT_MAX`. |
| `varint` | `varint_len_from_prefix(first_byte)` | Read the length from the high two bits of the first byte. |
| `varint` | `quic_decode_varint(buf, offset)` | Return `[value, next_offset]` for one complete varint. Offsets count bytes. |
| `packet` | `build_long_header(first_byte, version, dcid, scid, token, payload_len)` | Write the Initial-style header through its Length field. Supply valid first-byte flags, connection IDs and the declared packet number plus protected payload length. The result ends before the packet number. |
| `packet` | `parse_long_header(buf)` | Read an Initial-style header as `[header_form, fixed_bit, packet_type, version, length, next_offset]`. The return value omits connection IDs and token bytes. |


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

