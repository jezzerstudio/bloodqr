# bloodqr

A QR and barcode toolkit for the terminal, written from scratch in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**. Blood is
early pre-alpha with no backward compatibility, so expect this code to need
changes as the language moves.

## Usage

```
bloodqr [OPTIONS] [TEXT...]          QR encode (default)
bloodqr code128 [--svg|--raw] TEXT
bloodqr ean13 [--svg|--raw] DIGITS   12 digits: check digit added
                                     13 digits: check digit validated
bloodqr decode                       decode a 0/1 QR matrix from stdin
bloodqr qris parse PAYLOAD           EMVCo/QRIS TLV breakdown
bloodqr qris dinamis PAYLOAD --nominal 50000 [--tip-fixed N|--tip-persen N]
                                     [--qr|--svg|--only-svg] [--out FILE]
bloodqr qris validasi PAYLOAD        check structure + CRC16
bloodqr qris contoh                  print a synthetic static payload

QR options:
  --border N    quiet-zone width in modules (default 2)
  --invert      swap dark and light (for dark terminals)
  --mask N      force mask pattern 0..7 (default: lowest penalty)
  --raw         print the module matrix as 0/1 rows
  --svg         print an SVG instead of terminal blocks
  --            treat the rest as literal text
  --help / --version
```

Text and payloads come from the arguments, or stdin when omitted or `-`.

```sh
bloodqr 'https://blood-lang.org/'
echo 'hello' | bloodqr --border 4
bloodqr code128 'HELLO-123456'
bloodqr ean13 590123412345          # label shows 5901234123457
bloodqr --raw 'HELLO WORLD' | bloodqr decode
```

## QRIS (EMVCo merchant-presented payloads)

`qris parse` breaks a payload into its TLV fields (00 payload format,
01 point of initiation 11 static / 12 dynamic, 26-51 merchant account
with nested subfields, 52 MCC, 53 currency, 54 amount, 55 tip,
58 country, 59 name, 60 city, 61 postal, 62 additional data,
63 CRC16-CCITT) and reports whether it validates. `qris validasi`
prints `valid` or `invalid: <reason>` and sets the exit code.
`qris dinamis` converts a static payload to a dynamic one carrying a
nominal amount: tag 01 becomes 12, tag 54 is inserted/replaced in tag
order, and the CRC16-CCITT (poly 0x1021, init 0xFFFF) is recomputed;
add `--qr` to also render the QR code, or `--svg` for an SVG.
`--only-svg` prints only the SVG (clean to pipe into a file), and
`--out FILE` writes the rendering (or the payload, without
`--qr`/`--svg`) to a file instead of stdout. A convenience fee can be
set with `--tip-fixed N` (tag 55=02 + tag 56) or `--tip-persen N`
(tag 55=03 + tag 57, percentage, decimals allowed). CRC validation
accepts a lowercase CRC; rebuilt payloads always carry uppercase.
Field values over 99 bytes are rejected instead of corrupting the
2-digit EMVCo length framing.

```sh
SAMPLE=$(bloodqr qris contoh)        # synthetic, fictional merchant
bloodqr qris parse "$SAMPLE"
bloodqr qris dinamis "$SAMPLE" --nominal 50000 --qr
bloodqr qris validasi "$SAMPLE"      # valid
```

The sample payload is made up ("WARUNG CONTOH", invented account ids)
for tests and demos; never use it to take a real payment. Validation
checks TLV structure, required QRIS tags, currency 360 / country ID,
and the CRC; it cannot check that a merchant account actually exists.

## What is implemented

- **QR encode**: byte mode, error correction level M, versions 1-10
  picked automatically (1-213 bytes of UTF-8). Reed-Solomon over
  GF(256), block splitting/interleaving, all 8 masks scored with the
  four standard penalty rules, format/version BCH information,
  alignment patterns, quiet zone. Terminal half blocks, `--raw`
  matrix, or `--svg`.
- **QR decode**: inverse of the encoder for a clean 0/1 module matrix
  (what `--raw` prints; `#`/`.` also accepted). Reads the format
  information for the mask, unmasks, walks the zigzag, de-interleaves,
  verifies every block's Reed-Solomon remainder is zero, and parses
  the byte-mode segment.
- **Code 128**: printable ASCII via subset B, digit runs of 4+ packed
  two-per-symbol via subset C, mod-103 checksum. Terminal, `--raw`
  module row, or `--svg`.
- **EAN-13**: 12 digits in (check digit computed) or 13 digits in
  (check digit validated). Terminal, `--raw`, or `--svg`.
- **QRIS/EMVCo**: TLV parser with nested merchant-account and
  additional-data templates, CRC16-CCITT compute/verify,
  static-to-dynamic conversion with nominal insertion, and
  parse/rebuild round-trip identity.

Verified by decoding the output with ZXing (via `zxing-cpp`): QR at
versions 1, 2, 3, 4, 6, 8 and 10 including a maximum-size 213-byte
payload; Code 128 (`HELLO-123456`, `123456`, `AB1234567CD`) and
EAN-13 (`5901234123457`) decoded back to the exact input; and the QR
rendered from a generated dynamic QRIS payload decoded back to that
exact payload. CRC16 was cross-checked against an independent
implementation and the catalogue check value (`"123456789"` ->
`0x29B1`). Unit and seeded property tests cover the checksums, the
QRIS round-trip, and QR encode/decode round-trips.

## Limits, honestly

- QR level M only; no L/Q/H, no versions above 10, no Micro QR.
- Byte mode only: numeric/alphanumeric payloads are not packed denser,
  and there is no segment optimization, ECI, Kanji or structured append.
- Mask penalty rule 3 checks the 11-module window form; results can pick
  a different (still valid) mask than some other generators.
- The QR decoder takes a module matrix, not an image: no PNG/camera
  input, no perspective or damage correction. A damaged matrix is
  rejected by the ECC check, not repaired. Level M / byte mode /
  versions 1-10 only, matching the encoder.
- Code 128 covers printable ASCII (subsets B and C); no subset A
  control characters, FNC1/GS1-128, or shift codes.
- No PNG output; renderings are terminal blocks, raw modules, and SVG.
- QRIS nominal is a positive whole number of rupiah (digits only).
  Tip/convenience fee: fixed amount or percentage only; the
  consumer-prompted form (tag 55=01) is parsed/preserved, not set.

## Build

```sh
blood check
blood test
blood build -o ./bloodqr
```

CI: `.github/workflows/ci.yml` installs the latest Blood and runs
check/test/build on push and pull requests. It was added in v0.2.1
and had not yet been observed green on GitHub when this README was
written; local `blood check` / `blood test` (14 tests) pass on
Blood 0.0.28.

## License

MIT
