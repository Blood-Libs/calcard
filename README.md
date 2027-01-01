# calcard

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/calcard/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/calcard/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/calcard@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/calcard/](https://blood-libs.github.io/calcard/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.165 ms | 0.331 ms | **Blood 2.01× faster** |
| WASM32 `Oz` gz | 75.9 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 390.9 KiB / 2464 KiB | 596.8 KiB / 2216 KiB | -34% ELF |
| LLVM Tests | 36/36 passed (1.29s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` parser, fluent builder, 75-octet UTF-8 folding serializer, and structured JSON/jCal/jCard bridge for **iCalendar (RFC 5545 + RFC 7986)** and **vCard 3.0 & 4.0 (RFC 2426 / RFC 6350)**.

- **`caps: []`, `0 unsafe`, `0` external dependencies** — built exclusively on Blood `std` (`std.bytes`, `std.enc`, `std.json`, `std.num`, `std.text`); works natively on LLVM, in the Blood BIR VM, and on freestanding `wasm32-unknown-unknown`.
- **Performance-first `[u8]` architecture:**
  - Single-pass line unfolder (`CRLF`/`LF` + `SP`/`HTAB`) with zero-copy slicing on unfolded lines and one reusable `std.bytes.Bytes` scratch buffer on folded lines.
  - 256-byte O(1) character classification & ASCII case-folding lookup tables (`CHAR_CLASS`, `ASCII_UPPER`, `ASCII_LOWER`, `DIGIT_VAL`).
  - Zero-allocation ASCII case-insensitive property/parameter matching directly over `[u8]` slices (no `to_uppercase()` heap allocation per property).
  - Zero-copy fast paths for text unescaping (`\n`, `\,`, `\;`, `\\`) and RFC 6868 parameter decoding (`^n`, `^^`, `^'`).
- **UTF-8-safe 75-octet line folding** — `FoldingWriter` folds all serialized iCalendar and vCard lines to `<= 75` UTF-8 octets (excluding `CRLF`) without ever splitting multi-byte UTF-8 sequences (accented Latin, CJK, 4-byte emojis).

## Installation

```sh
blood pkg add github:Blood-Libs/calcard@v0.1.0
```

## Quick Start

### Parse & Build iCalendar (RFC 5545 + RFC 7986)

```blood
// Parse an iCalendar document (lenient by default; use ParseOptions.strict() for strict RFC mode)
let cal: calcard.ICalendar = calcard.parse_icalendar(ics_text)?

// Build an iCalendar fluently and serialize with 75-octet UTF-8 folding
let ev: calcard.VEvent = calcard.VEvent.new("meeting-2026@example.com")
    .with_summary("Design Review — Blood Libs 🚀")
    .with_description("Agenda:\n1. Lexer perf, 2. Folding; 3. Release")
    .with_dtstart(.DateTime(calcard.DateTime.with_tzid(2026u16, 12u8, 30u8, 15u8, 0u8, 0u8, "America/Sao_Paulo")))
    .with_duration(calcard.Duration.minutes(45u32))
    .with_status(.Confirmed)
    .with_transp(.Opaque)
    .with_rrule(calcard.Recur.new(.Weekly).with_interval(2u32).with_byday([calcard.WeekdayNum.plain(.Wednesday)]))
    .with_organizer(calcard.Organizer.new("mailto:lead@example.com").with_cn("Tech Lead"))
    .with_attendee(
        calcard.Attendee.new("mailto:dev@example.com")
            .with_cn("Developer")
            .with_role(.ReqParticipant)
            .with_partstat(.Accepted)
            .with_rsvp(true)
    )
    .with_alarm(calcard.VAlarm.display("Starting in 15m", calcard.Trigger.before_start(calcard.Duration.minutes(15u32))))

let out_ics: str = calcard.ICalendar.new()
    .with_calscale("GREGORIAN")
    .with_name("Engineering")
    .with_event(move ev)
    .to_ics()
```

### Parse & Build vCard 3.0 & 4.0 (RFC 2426 / RFC 6350)

```blood
let card: calcard.VCard = calcard.VCard.v4("Ada Lovelace")
    .with_n(calcard.StructuredName.simple("Lovelace", "Ada").with_prefix("Countess"))
    .with_email(calcard.TypedText.new("ada@example.org").with_type("work").with_pref(1u8).with_group("item1"))
    .with_tel(calcard.TypedText.new("tel:+44-20-7946-0958").with_type("work").with_value_type("uri"))
    .with_adr(
        calcard.StructuredAddress.new()
            .with_street("12 St James's Square")
            .with_locality("London")
            .with_country("UK")
            .with_type("work")
    )
    .with_org(["Analytical Engine Lab", "Research"])
    .with_bday(calcard.VCardDateEntry.from_partial(calcard.PartialDateTime { year: .Some(1815u16), month: .Some(12u8), day: .Some(10u8) }))
    .with_geo(calcard.Geo.new(51.5074, -0.1278))
    .with_kind(.Individual)

let out_vcf: str = card.to_vcf()
let parsed: calcard.VCard = calcard.parse_vcard(out_vcf)?
assert parsed == card
```

### Stream Multiple Concatenated `VCALENDAR` / `VCARD` Objects & Export JSON

```blood
// Parse a single stream containing mixed VCALENDAR and VCARD blocks
let items: Vec<calcard.CalCard> = calcard.parse_all(mixed_stream)?
for item in items {
    let json_obj: str = calcard.calcard_to_json(item)
    // Also available:
    //   calcard.icalendar_to_json(cal)  / calcard.icalendar_to_jcal(cal)  (RFC 7265)
    //   calcard.vcard_to_json(card)     / calcard.vcard_to_jcard(card)    (RFC 7095)
    let _ = json_obj
}
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `ParseMode`, `ParseOptions` (strictness & nesting depth guard), `ParseError` with line/offset diagnostics |
| `lut.blood` | 256-byte O(1) LUTs (`ASCII_UPPER`, `ASCII_LOWER`, `DIGIT_VAL`, `CHAR_CLASS`), zero-alloc ASCII CI matching, byte-slice integer parsers, Gregorian calendar validation |
| `types.blood` | `Parameter`, `Property`, `Date`, `DateTime`, `DateOrDateTime`, `PartialDateTime`, `UtcOffset`, `Duration`, `Period`, `Geo`, `Binary` (`std.enc` Base64), `DataUri`, `Weekday`, `WeekdayNum`, `Frequency`, `Recur` (`RRULE`) |
| `lexer.blood` | Zero-copy/single-buffer `LineScanner` unfolder, `[group.]NAME;PARAMS:VALUE` parser, RFC 6868 param codec, text unescaper, structured `;`/`,` splitter, 75-octet UTF-8-safe `FoldingWriter` |
| `ical.blood` | RFC 5545 + RFC 7986 `ICalendar`, `VEvent`, `VTodo`, `VJournal`, `VFreeBusy`, `VTimezone` (`STANDARD`/`DAYLIGHT`), `VAlarm`, `Other(RawComponent)`, `Attendee`, `Organizer`, `Trigger`, `Attachment`, fluent builders & `.to_ics()` |
| `vcard.blood` | RFC 2426 + RFC 6350 `VCard` (3.0 & 4.0), `StructuredName`, `StructuredAddress`, `PropertyMeta`, `TypedText`, `TypedList`, `TypedMedia`, `OrgEntry`, `GeoEntry`, `VCardDateEntry`, `VCardKind`, `VCardGender`, fluent builders & `.to_vcf()` |
| `stream.blood` | `CalCard` enum and top-level `parse_all`, `parse_icalendar`, `parse_vcard` (+ `*_bytes` / `*_with`) |
| `json.blood` | Streaming `std.json.Writer` bridges: `icalendar_to_json`, `vcard_to_json`, `calcard_to_json`, `icalendar_to_jcal` (RFC 7265), `vcard_to_jcard` (RFC 7095) |

## Parity & Coverage vs Upstream Crates

| Feature Area | `calcard` (Blood v0.1.0) | `stalwartlabs/calcard` | `hoodie/icalendar` |
|---|---|---|---|
| Content-line unfolding (`CRLF`/`LF` + `SP`/`HTAB`) + BOM | Full (zero-copy fast path) | Full | Full |
| `[group.]NAME *(;PARAM=VAL1,VAL2) : VALUE` + quoted params | Full | Full | iCal only |
| RFC 6868 parameter encoding (`^n`, `^^`, `^'`) | Full (parse & emit) | Partial | Partial |
| Text escaping/unescaping (`\n`, `\,`, `\;`, `\\`, vCard 3 `\:` ) | Full (fast path) | Full | Full |
| 75-octet UTF-8-safe line folding serializer | Full (verified by property tests) | Full | Full |
| Multi-object stream parser (`VCALENDAR` + `VCARD`) | Full (`parse_all`) | Full | Single calendar |
| `VEVENT`, `VTODO`, `VJOURNAL`, `VFREEBUSY`, `VTIMEZONE`, `VALARM`, `Other` | Full typed AST + builders | Generic entry tree | Typed builders (no `VTIMEZONE`) |
| RFC 5545 value types (`Date`, `DateTime`, `Duration`, `Period`, `UtcOffset`, `Geo`, `Recur`, `Binary`, `Trigger`, `Attachment`, `Attendee`, `Organizer`) | Full | Full | Partial (string `RRULE`) |
| RFC 7986 iCalendar extensions (`NAME`, `COLOR`, `IMAGE`, `CONFERENCE`, `REFRESH-INTERVAL`, `SOURCE`) | Full | Full | Partial |
| vCard 3.0 & 4.0 (`FN`, `N`, `ADR`, `EMAIL`, `TEL`, `ORG`, `BDAY`, `ANNIVERSARY`, `GEO`, `TZ`, `PHOTO`, `KEY`, `GENDER`, `KIND`, `IMPP`, `LANG`, `RELATED`, groups, `PREF`/`TYPE`/`MEDIATYPE`/`ALTID`/`PID`) | Full typed AST + builders | Full | N/A |
| Structured JSON / jCal (RFC 7265) / jCard (RFC 7095) export | Full (`*_to_json`, `*_to_jcal`, `*_to_jcard`) | JSCalendar/JSContact | `serde` derive |
| Strict & lenient parsing modes + nesting depth guard | Full | Full | Single mode |
| RRULE occurrence expansion (`datecalc`) | Planned (Phase 2 — see `rrule` package) | Full | No |
| Full bidirectional JSCalendar/JSContact JSON import + IANA tzdb mapping | Planned (Phase 2) | Full (`jmap` feature) | N/A |
| vCard 2.1 `QUOTED-PRINTABLE` / legacy non-UTF-8 charsets | Planned (Phase 2) | Full (`mail-parser`) | N/A |

## Known Limitations (Phase 2)

1. **Recurrence expansion:** `Recur` parses and serializes full RFC 5545 `RRULE` structures, but does not enumerate occurrence dates in v0.1.0 (delegated to dedicated recurrence-expansion engines).
2. **JSON import:** `json.blood` provides structured JSON, jCal (RFC 7265), and jCard (RFC 7095) serialization; full RFC 8984 JSCalendar / RFC 9553 JSContact bidirectional import is slated for Phase 2.
3. **vCard 2.1 legacy encodings:** Bare vCard 2.1/3.0 parameters (e.g. `TEL;WORK;VOICE;PREF:...`) and Base64 (`ENCODING=b`/`BASE64`) are supported; `ENCODING=QUOTED-PRINTABLE` with legacy non-UTF-8 charsets (e.g. ISO-8859-1) is slated for Phase 2.
4. **Field naming note:** Because `region` is a reserved keyword in Blood, `StructuredAddress` exposes the region field as `r#region` (while its fluent builder is `StructuredAddress.with_region`).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`8267911752120026947`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 33-calcard Benchmark Workload (RFC 5545 iCalendar + RFC 6350 vCard 4.0 Stream Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.165 ms/call | 0.331 ms/call | **Blood 2.01× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2464 KiB | 2216 KiB | +11% |
| **Native ELF binary** (stripped release) | 390.9 KiB | 596.8 KiB | -34% |
| **Release build time** (cold) | 3.0s | 10.4s | 3.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.284 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 267.2 KiB / **92.3 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 181.3 KiB / **75.9 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (1.29s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.01× faster natively** (`0.165 ms` vs `0.331 ms`) and Blood runs **100% freestanding in WASM32** (`0.284 ms`, `75.9 KiB` `Oz` gz, `0` host imports), whereas upstream Rust crate fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -34% native ELF, and +11% Peak RSS.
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

## License & Credits

Licensed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE)).

See [NOTICE.md](NOTICE.md) for full upstream attribution to [`stalwartlabs/calcard`](https://github.com/stalwartlabs/calcard) and [`hoodie/icalendar`](https://github.com/hoodie/icalendar).
