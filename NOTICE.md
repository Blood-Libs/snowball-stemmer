# NOTICE

`snowball_stemmer` (`Blood-Libs/snowball-stemmer`) is an independent, clean-room
pure Blood implementation of the Snowball stemming runtime and six Snowball 3.2.1
stemming algorithms (English/Porter2, Portuguese, Spanish, French, German, and
Italian).

## Upstream References Studied

- **Rust Crate:** `rust-stemmers` `2.0.0` (51.6M+ downloads on crates.io)
  - **Repository:** <https://github.com/CurrySoftware/rust-stemmers>
  - **Crates.io `rust-stemmers 2.0.0` VCS SHA (`.cargo_vcs_info.json`):** `b1c346c113ba8d4e991404a6ff519fe9317e0d4c`
  - **Original Authors / Copyright:** Jakob Demler (`<jdemler@curry-software.com>`), CurrySoftware (`<info@curry-software.com>`), and `rust-stemmers` contributors
  - **Original License:** `MIT OR BSD-3-Clause` (`MIT/BSD-3-Clause`)

- **Snowball Stemming Algorithms & Compiler:** Snowball `3.2.1`
  - **Website / Specification:** <https://snowballstem.org/>
  - **Repository:** <https://github.com/snowballstem/snowball>
  - **Original Authors / Copyright:** Dr. Martin Porter, Richard Boulton, Olly Betts, and Snowball contributors
  - **Original License:** BSD 3-Clause License (`BSD-3-Clause`)

## Semantics Implemented

- **Zero-Allocation `SnowballEnv` Runtime (`env.blood`):**
  - Complete Snowball execution primitives (`in_grouping`, `out_grouping`,
    `in_grouping_b`, `out_grouping_b`, `go_in_grouping`, `go_out_grouping`,
    `go_in_grouping_b`, `go_out_grouping_b`, `find_among`, `find_among_b`,
    `slice_from`, `slice_del`, `insert`, `eq_s`, `eq_s_b`, `next_char`,
    `previous_char`, `hop`, `hop_back`) operating in place on caller-owned
    mutable UTF-8 byte buffers with `@budget(max_heap_allocs: 0)`.
- **Six Snowball 3.2.1 Stemming Algorithms (`english.blood`, `portuguese.blood`,
  `spanish.blood`, `french.blood`, `german.blood`, `italian.blood` + `tables.blood`):**
  - Exact bit-for-bit parity verified against all `180,753` official Snowball 3.2.1
    vocabulary/output pairs bundled in `rust-stemmers 2.0.0` (`29,417` English,
    `32,016` Portuguese, `28,390` Spanish, `20,403` French, `35,033` German,
    `35,494` Italian).

All Blood source files in this repository are original implementations written
in Blood `v0.0.26` and licensed under the MIT License (see `LICENSE`).
