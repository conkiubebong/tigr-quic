# tigr-quic

QUIC variable-length integers and Initial-style long packet headers for Tigr. No dependencies. No connection handling, TLS or packet protection. Verified targets: Windows x64 and Linux x64.

## Install

```sh
daomai install tigr-quic
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-quic/releases/latest) to `daomai install`.

## Quick start

```tigr
from varint import quic_encode_varint, quic_decode_varint

def main() -> None:
    encoded = quic_encode_varint(15293)
    print(encoded)                           # [123, 189]
    print(quic_decode_varint(encoded, 0))    # [15293, 2]

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `varint` | QUIC variable-length integers | [Variable-length integers](tigr_quic/docs/varint.md) |
| `packet` | build and read an Initial-style long header | [Long packet headers](tigr_quic/docs/long-header.md) |
| `tigr_quic` | both of the above (from the next release) | [Index](tigr_quic/docs/README.md) |

Full documentation: [tigr_quic/docs/README.md](tigr_quic/docs/README.md). Release metadata: [update.json](update.json). Module map: [MODULE_MAP.md](tigr_quic/MODULE_MAP.md). Licence: [LICENSE](tigr_quic/LICENSE).
