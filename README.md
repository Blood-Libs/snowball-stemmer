# `snowball_stemmer` — Pure Blood Zero-Alloc Snowball Stemming Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/snowball-stemmer/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/snowball-stemmer/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/snowball-stemmer@v0.1.0 --name snowball_stemmer`
> **Docs & Benchmarks:** [blood-libs.github.io/snowball-stemmer/](https://blood-libs.github.io/snowball-stemmer/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 3.911 ms | 3.722 ms | Rust 1.05× faster |
| WASM32 `Oz` gz | 17.4 KiB | 26.6 KiB | -35% |
| Native ELF / RSS | 217.8 KiB / 1880 KiB | 401.7 KiB / 2180 KiB | -46% ELF |
| LLVM Tests | 59/59 passed (1.05s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Snowball 3.2.1 stemming runtime and multi-language
stemmer library** in pure **Blood `v0.0.26`**, with **100% bit-for-bit parity**
against [`CurrySoftware/rust-stemmers`](https://github.com/CurrySoftware/rust-stemmers)
(`2.0.0`, 51.6M+ downloads, `MIT OR BSD-3-Clause`, Snowball `3.2.1`) across six
major global languages:

1. **English (Porter2)** (`Algorithm.English`)
2. **Portuguese** (`Algorithm.Portuguese`)
3. **Spanish** (`Algorithm.Spanish`)
4. **French** (`Algorithm.French`)
5. **German** (`Algorithm.German`)
6. **Italian** (`Algorithm.Italian`)

## Capabilities & Scope

- **Zero-Allocation `SnowballEnv` Runtime (`env.blood`):**
  - Compact 20-byte `@derive(Copy, Eq, Hash, Show)` `SnowballEnv` operating directly
    in place on caller-owned mutable byte buffers (`mut buf: [u8]`) with zero
    per-replacement heap allocations.
  - Complete Snowball execution primitives: `in_grouping`, `out_grouping`,
    `in_grouping_b`, `out_grouping_b`, `go_in_grouping`, `go_out_grouping`,
    `go_in_grouping_b`, `go_out_grouping_b`, `find_among`, `find_among_b`,
    `slice_from`, `slice_del`, `insert`, `eq_s`, `eq_s_b`, `next_char`,
    `previous_char`, `hop`, `hop_back`, and `find_invalid_utf8`.
  - Fast ASCII UTF-8 paths, zero-copy suffix truncation when `ket == limit`, and
    zero-relocation 8-byte packed binary-searched `Among` tables (`tables.blood`,
    ~11 KiB total across all 6 languages).
- **Six Snowball 3.2.1 Algorithms (`english.blood`, `portuguese.blood`,
  `spanish.blood`, `french.blood`, `german.blood`, `italian.blood`):**
  - Exact parity verified across all **180,753** official Snowball 3.2.1
    vocabulary/output pairs from `rust-stemmers 2.0.0` (`29,417` English,
    `32,016` Portuguese, `28,390` Spanish, `20,403` French, `35,033` German,
    `35,494` Italian — `0` mismatches).
  - Preserves every Snowball 3.2.1 refinement: Porter2 `A_0`/`A_3`/`A_4`/`A_11`
    exceptions and `past` short-syllable rule; Portuguese `ã`/`õ` nasal folding
    and `ç` cleanup; Spanish attached pronouns and accent stripping; French
    elisions (`l'`, `d'`, `qu'`), diaeresis (`ë`/`ï`), `amment`/`emment` fallthrough,
    and `palais`/`mauvais` exceptions; German `ß -> ss`, `ae`/`oe`/`ue` umlaut
    folding (`qu` preserved), `-et` exceptions, and apostrophe stripping; Italian
    elisions, `divan` RV rule, clitics, and `ch`/`gh` cleanup.
- **Ergonomic & Zero-Alloc APIs (`types.blood`, `stemmer.blood`):**
  - `Algorithm` (`@derive(Copy, Eq, Hash, Show)`) with `id`, `from_id`, `name`,
    `iso_code`, and `parse`.
  - `Stemmer` (`@derive(Copy, Eq, Hash, Show)`) with `Stemmer.create(alg)`,
    `stem(word: str) -> str`, `stem_into`, and `stem_bytes_in_place`.
  - Top-level zero-allocation `stem_into(alg, word, mut out) -> u64 fails { StemError }`
    and `stem_bytes_in_place(alg, mut buf, len) -> u64 fails { StemError }`, both
    proven under `@budget(max_heap_allocs: 0)`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `stem_into`,
  `stem_bytes_in_place`, and `SnowballEnv` operations pass `@budget(max_heap_allocs: 0)`
  verification across all 6 languages in the Blood BIR VM.
- **Fuzz & property hardened:** `std.Tape` property tests verify valid UTF-8 output,
  bounded output length (`<= word.len()`), guaranteed termination, tight-buffer
  handling, and bit-exact equivalence across `stem_into`, `stem_bytes_in_place`,
  and `stem`, plus zero-trap fuzzing on arbitrary raw bytes.

## Installation

Add `snowball_stemmer` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep {
            name: "snowball_stemmer"
            git: "https://github.com/Blood-Libs/snowball-stemmer"
            tag: "v0.1.0"
            caps: []
        }
    ]
    caps: []
}
```

## Quick Start

### Ergonomic String Stemming

```blood
let en: snowball_stemmer.Stemmer = snowball_stemmer.Stemmer.create(.English)
assert en.stem("fruitlessly") == "fruitless"
assert en.stem("internationalization") == "internation"

assert snowball_stemmer.stem(.Portuguese, "comunicação") == "comunic"
assert snowball_stemmer.stem(.Spanish, "decírselo") == "dec"
assert snowball_stemmer.stem(.French, "établissements") == "établ"
assert snowball_stemmer.stem(.German, "möglichkeit") == "moglich"
assert snowball_stemmer.stem(.Italian, "dell'acqua") == "acqua"
assert snowball_stemmer.stem(.Italian, "all'inizio") == "iniz"
```

### Zero-Allocation Buffer Stemming (`@budget(max_heap_allocs: 0)`)

```blood
let out: [u8; 64] = [0u8; 64]
let n: u64 = snowball_stemmer.stem_into(.English, "consolidation", mut out)?
assert std.bytes.eq(out[0u64..n], "consolid")

let buf: [u8; 32] = [0u8; 32]
// Copy UTF-8 bytes into buf[0..len], then stem in place with 0 heap allocations:
let stem_len: u64 = snowball_stemmer.stem_bytes_in_place(.German, mut buf, len)?
```

> **Input expectation:** Matching `rust-stemmers 2.0.0` and Snowball 3.2.1,
> input words are expected to already be lowercased.

## Parity & Coverage vs Upstream `rust-stemmers 2.0.0`

| Capability | Upstream `rust-stemmers 2.0.0` | `snowball_stemmer` `v0.1.0` |
|---|---|---|
| `SnowballEnv` runtime (`grouping`, `find_among`, `slice_*`, `insert`, `eq_s*`) | Yes (`String` alloc per replace) | Yes (in-place, `@budget(max_heap_allocs: 0)`) |
| English (Porter2 / Snowball 3.2.1) | Yes (`29,417` voc pairs) | Yes (`29,417/29,417` bit-exact) |
| Portuguese (Snowball 3.2.1) | Yes (`32,016` voc pairs) | Yes (`32,016/32,016` bit-exact) |
| Spanish (Snowball 3.2.1) | Yes (`28,390` voc pairs) | Yes (`28,390/28,390` bit-exact) |
| French (Snowball 3.2.1) | Yes (`20,403` voc pairs) | Yes (`20,403/20,403` bit-exact) |
| German (Snowball 3.2.1) | Yes (`35,033` voc pairs) | Yes (`35,033/35,033` bit-exact) |
| Italian (Snowball 3.2.1) | Yes (`35,494` voc pairs) | Yes (`35,494/35,494` bit-exact) |
| Zero-alloc `stem_into` / `stem_bytes_in_place` | No (`Cow<str>` + `String`) | Yes (`@budget(max_heap_allocs: 0)`) |
| Additional regional Snowball languages / `serde` | Optional / 32 more languages | Out of scope for `v0.1.0` (focused 6-language core) |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rust-stemmers` 2.0.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2348753317591143635`), ABBA interleaving, and `5×` liveness gates. Full harness and all 280 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 279-snowball-stemmer Benchmark Workload (6-Language Snowball 3.2.1 Stemming)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 3.911 ms/call | 3.722 ms/call | Rust 1.05× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1880 KiB | 2180 KiB | -14% |
| **Native ELF binary** (stripped release) | 217.8 KiB | 401.7 KiB | -46% |
| **Release build time** (cold) | 2.9s | 4.5s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 5.447 ms/call | 5.062 ms/call | Rust 1.08× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 82.1 KiB / **25.4 KiB** | 97.7 KiB / 29.3 KiB | -13% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 45.1 KiB / **17.4 KiB** | 69.5 KiB / 26.6 KiB | -35% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=59 executed=59 passed=59 failed=0 skipped=0 refused=0` (1.05s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.05×** natively (`3.911 ms` vs `3.722 ms`) and Rust leads **1.08×** in WASM32 (-35% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution for `rust-stemmers 2.0.0` and the Snowball Project (`3.2.1`)
  is documented in [`NOTICE.md`](NOTICE.md).
