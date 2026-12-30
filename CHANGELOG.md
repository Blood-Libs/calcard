# Changelog

All notable changes to `calcard` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Content-Line Lexer & Unfolder (`lexer.blood`, `lut.blood`):**
  - Byte-oriented `[u8]` scanner with CRLF/LF + SP/HTAB unfolding and zero-copy fast path for unfolded lines, plus single reusable scratch buffer for folded lines.
  - `[group.]NAME *(;PARAM=VAL1,VAL2) : VALUE` parsing with quoted parameters, vCard 3.0 bare parameter tolerance, RFC 6868 decoding (`^n`, `^^`, `^'`), and fast-path text unescaping (`\n`/`\N`, `\,`, `\;`, `\\`).
  - 256-byte O(1) lookup tables (`ASCII_UPPER`, `ASCII_LOWER`, `DIGIT_VAL`, `CHAR_CLASS`) and zero-allocation case-insensitive ASCII matching.
  - `FoldingWriter` with automatic 75-octet UTF-8-boundary-safe line folding and RFC 6868 parameter encoding.
- **iCalendar RFC 5545 + RFC 7986 (`ical.blood`, `types.blood`):**
  - Strongly typed `ICalendar`, `VEvent`, `VTodo`, `VJournal`, `VFreeBusy`, `VTimezone` (`STANDARD`/`DAYLIGHT`), `VAlarm` (`AUDIO`/`DISPLAY`/`EMAIL`), and `Other(RawComponent)`.
  - Complete value types: `Date`, `DateTime` (floating, UTC `Z`, `TZID`, fixed offset), `DateOrDateTime`, `Duration`, `Period`, `UtcOffset` (4- and 6-digit), `Geo`, `Recur` (structured `RRULE`), `CalAddress`, `Status`, `Transp`, `Classification`, `Action`, `Trigger`, `Attachment`, `Attendee`/`Organizer`, `Binary` (Base64 via `std.enc`).
  - Fluent builders and RFC 5545 serializer with 75-octet UTF-8 folding.
- **vCard 3.0 & 4.0 RFC 2426 / RFC 6350 (`vcard.blood`):**
  - Strongly typed `VCard` with `VERSION`, `FN`, `N` (`StructuredName`), `NICKNAME`, `EMAIL`, `TEL`, `ADR` (`StructuredAddress`), `ORG`, `TITLE`, `ROLE`, `BDAY`, `ANNIVERSARY`, `URL`, `GEO`, `TZ`, `UID`, `REV`, `NOTE`, `CATEGORIES`, `PHOTO`, `KIND`, `IMPP`, `LANG`, `GENDER`, `RELATED`, `KEY`, `PRODID`, group prefixes (`item1.EMAIL`), and full `PropertyMeta` (`TYPE`, `PREF`, `MEDIATYPE`, `ALTID`, `PID`, `LANGUAGE`, `LABEL`, `VALUE`, `SORT-AS`).
  - `PartialDateTime` supporting reduced-precision (`1996-04`), truncated (`--0203`, `---15`), extended ISO, and basic RFC 6350 timestamps.
  - Fluent builders and RFC 6350 / RFC 2426 serializer.
- **Unified Stream Parser (`stream.blood`):**
  - `parse_all`, `parse_all_bytes`, `parse_all_with`, `parse_icalendar`, `parse_vcard` handling arbitrary concatenated `VCALENDAR` and `VCARD` streams in lenient or strict mode with nesting depth guard.
- **JSON / jCal / jCard Bridges (`json.blood`):**
  - Streaming `std.json.Writer` encoders: `icalendar_to_json`, `vcard_to_json`, `calcard_to_json`, `icalendar_to_jcal` (RFC 7265), and `vcard_to_jcard` (RFC 7095).
- **Test Suite:**
  - Unit tests, upstream fixtures from `stalwartlabs/calcard` and `hoodie/icalendar`, roundtrip & 3-pass folding idempotence checks, malformed/strict-mode tests, and `std.Tape` property/fuzz tests.
