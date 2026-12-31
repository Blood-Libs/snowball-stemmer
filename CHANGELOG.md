# Changelog

All notable changes to `snowball_stemmer` (`Blood-Libs/snowball-stemmer`) are
documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types (`types.blood`):** `Algorithm` (`English`, `Portuguese`, `Spanish`,
  `French`, `German`, `Italian`) with `id`, `from_id`, `name`, `iso_code`, and
  `parse`; copyable `Stemmer` handle (`Stemmer.create`, `algorithm`, `stem`,
  `stem_into`, `stem_bytes_in_place`); zero-allocation `StemError` and
  `StemErrorKind` (`BufferTooSmall`, `InvalidUtf8`, `InvalidLength`).
- **Zero-Allocation `SnowballEnv` Runtime (`env.blood`):** Complete mutable
  in-place Snowball runtime (`in_grouping`, `out_grouping`, `in_grouping_b`,
  `out_grouping_b`, `go_in_grouping`, `go_out_grouping`, `go_in_grouping_b`,
  `go_out_grouping_b`, `find_among`, `find_among_b`, `slice_from`, `slice_del`,
  `insert`, `eq_s`, `eq_s_b`, `next_char`, `previous_char`, `hop`, `hop_back`),
  RFC 3629 UTF-8 validator (`find_invalid_utf8`), public `Among` struct, and
  zero-relocation 8-byte packed `Among` binary search.
- **Six Snowball 3.2.1 Algorithms (`english.blood`, `portuguese.blood`,
  `spanish.blood`, `french.blood`, `german.blood`, `italian.blood`, `tables.blood`):**
  100% bit-for-bit parity with `rust-stemmers 2.0.0` (Snowball 3.2.1), including
  all Porter2 exceptions (`A_0`, `A_3`, `A_4`, `A_11`), Portuguese nasal vowel
  folding (`ã`/`õ`), Spanish attached pronouns and accent stripping, French
  elisions/diaeresis/verb exceptions, German umlaut/eszett folding and apostrophe
  suffixes, and Italian elisions/`divan` RV rule/clitics.
- **Ergonomic & Zero-Alloc Entry Points (`stemmer.blood`):**
  `stem_into`, `stem_bytes_in_place` (both proven under `@budget(max_heap_allocs: 0)`),
  and `stem(alg, word: str) -> str` plus matching `Stemmer` methods.
- **Verification Suite (`stemmer_tests.blood`, `budget_property_tests.blood`):**
  Comprehensive unit tests across all `SnowballEnv` primitives and all 6
  languages, `@budget(max_heap_allocs: 0)` proofs for every language, `std.Tape`
  property tests (valid UTF-8 output, bounded length, termination, API
  equivalence), and zero-trap fuzz tests on arbitrary byte inputs.
