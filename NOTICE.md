# Third-Party Notices and Attribution

This package (`calcard`) is an independent, clean-room implementation of RFC 5545 / RFC 7986
iCalendar, RFC 2426 / RFC 6350 vCard (3.0 & 4.0), RFC 6868 parameter encoding, and RFC 7265 /
RFC 7095 JSON bridges written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero external
dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding
`wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `stalwartlabs/calcard`
- **Repository:** <https://github.com/stalwartlabs/calcard>
- **Commit studied:** `ef896a8753113886bc1996578b158d4066979c13`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:** Copyright (C) 2020, Stalwart Labs LLC (`hello@stalw.art`)

Content-line tokenization semantics, lenient/strict stream parsing for concatenated `VCALENDAR`
and `VCARD` streams, vCard 3.0 & 4.0 property/parameter handling (including Base64 `ENCODING=b`,
`data:` URIs, truncated/reduced-precision dates, `GEO`, `GENDER`, grouped properties), 75-octet
UTF-8-aware line folding, and real-world sample fixtures (`ical_001..003.ics`, `vcard_001..003.vcf`)
were studied from `stalwartlabs/calcard` and re-implemented idiomatically in pure Blood.

### 2. `hoodie/icalendar`
- **Repository:** <https://github.com/hoodie/icalendar>
- **Commit studied:** `8881180e58c4da877f1e9582d7959789e9367e5d`
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Copyright:** Copyright (c) Hendrik Sollich (`hendrik@hoodie.de`) and contributors

Strongly-typed iCalendar component builders (`VEvent`, `VTodo`, `VJournal`, `VFreeBusy`,
`VTimezone`, `VAlarm`, `Trigger`, `Attendee`), multi-value attendee parameter lists (`MEMBER`,
`DELEGATED-TO`, `DELEGATED-FROM`), folding consistency tests, text escaping rules, and
`icalendar-rb` fixtures were studied from `hoodie/icalendar` and re-implemented idiomatically in
pure Blood.

## Standards & Specifications Implemented

- **RFC 5545** — Internet Calendaring and Scheduling Core Object Specification (iCalendar)
- **RFC 7986** — New Properties for iCalendar (`NAME`, `DESCRIPTION`, `UID`, `LAST-MODIFIED`, `URL`, `REFRESH-INTERVAL`, `SOURCE`, `COLOR`, `IMAGE`, `CONFERENCE`)
- **RFC 9074** — `VALARM` Extensions (`UID`, `ACKNOWLEDGED`)
- **RFC 6868** — Parameter Value Encoding in iCalendar and vCard (`^n`, `^^`, `^'`)
- **RFC 2426** — vCard MIME Directory Profile (vCard 3.0)
- **RFC 6350** — vCard Format Specification (vCard 4.0)
- **RFC 7265** — jCal: The JSON Format for iCalendar
- **RFC 7095** — jCard: The JSON Format for vCard
- **RFC 2397** — The `data` URL scheme
