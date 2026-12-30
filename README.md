# bloodqr

A QR code generator for the terminal, written from scratch in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**. Blood is
early pre-alpha with no backward compatibility, so expect this code to need
changes as the language moves.

## Usage

```
bloodqr [OPTIONS] [TEXT...]
  --border N    quiet-zone width in modules (default 2)
  --invert      swap dark and light (for dark terminals)
  --mask N      force mask pattern 0..7 (default: lowest penalty)
  --raw         print the module matrix as 0/1 rows (debug)
  --help / --version
```

Text comes from the arguments, or stdin when omitted or `-`.

```sh
bloodqr 'https://blood-lang.org/'
echo 'hello' | bloodqr --border 4
```

## What is implemented

- Byte mode, error correction level M, versions 1-10 picked automatically
  (1-213 bytes of UTF-8).
- Reed-Solomon over GF(256) with the standard primitive polynomial, block
  splitting and interleaving for multi-block versions.
- All 8 mask patterns, scored with the four standard penalty rules
  (runs, 2x2 blocks, finder-like patterns, dark-module proportion).
- Format and version BCH information, alignment patterns, quiet zone.
- Rendering with Unicode half blocks (`▀`, `▄`, `█`) so modules stay
  roughly square in a terminal.

Verified by decoding the output with ZXing (via `zxing-cpp`) at versions
1, 2, 3, 4, 6, 8 and 10, including a maximum-size 213-byte payload: every
code decoded back to the exact input.

## Limits, honestly

- Level M only; no L/Q/H, no versions above 10, no Micro QR.
- Byte mode only: numeric/alphanumeric payloads are not packed denser,
  and there is no segment optimization, ECI, Kanji or structured append.
- Mask penalty rule 3 checks the 11-module window form; results can pick
  a different (still valid) mask than some other generators.

## Build

```sh
blood check
blood test
blood build -o ./bloodqr   # 176 KB on Linux x86-64
```

## License

MIT
