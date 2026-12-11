# Changelog

## Unreleased — maintenance (2026-12-11)

- quick-xml 0.41 → 0.42: the deliberate migration deferred when
  Dependabot first proposed it. 0.42's namespace resolver yields
  `Namespace(&str)` newtypes, `local_name()` returns a `LocalName`
  wrapper, and without the `encoding` feature text events are UTF-8
  `&str` (xMeld is UTF-8 by definition — the `decoder()` indirection is
  gone). 43 tests, clippy and cargo-deny green unchanged.
- serde_json 1.0.157 / serde 1.0.230: three new serde_json RustSec
  advisories (RUSTSEC-2026-0649/-0650/-0659) plus four upstream-yanked
  releases cleared from the lockfile.

## Unreleased — phase 3 (XTA envelope)

- `rmeld create` emits the transport file in the de-facto envelope
  convention: `<XTA>` root around the fachlich message. `--betreff`
  carries the free OSCI Subject string, empty by default. `validate`
  and `parse` (and thus `check`) see through the envelope — the XSD
  gate keeps proving the fachlich message inside. The library keeps
  `to_xml()` (bare) alongside `to_xta(betreff)`.
- Decision grounded in research: no normative schema for the container
  exists (docs/STANDARD-NOTES.md §7); the inner layout is deliberately
  minimal pending the intermediary handbook.

## Unreleased — phase 3 (Wiederholanfrage)

- `create` supports **Wiederholanfragen**: `wiederholanfrage` in the
  JSON references a previous order (`auftragsnummer.alteanfrage` /
  `auftragspositionsnummer.alteanfrage` — take both from the parsed
  previous `Antwort`). At least one reference is required, fail-fast.
  Together with the already-parsed answer-side steering
  (`auftragsnummer`, `auftragspositionsnummer`,
  `anzahlderverbleibendenversuche`) the 0600/0601 surface is complete
  for Behörden that answer in multiple passes.

## Unreleased — phase 2

- Full Suchprofil in `create`: Geschlecht (m/w/x/d) oder Familienstand,
  Geburts-/Sterbeort und -staat, Sterbetag, Einzugs-/Auszugsdatum,
  Ordnens-/Künstlername, gesetzlicher Vertreter, Partnername,
  steuerungsinformationen (option.auskunft, verzichtAufMitteilung) und
  gewerblicher Zweck (Codes 1–10 / Freitext + Geschäftszeichen).
- The Suchregel („mindestens eine Anschrift, oder zwei der weiteren
  zulässigen Daten“) is enforced fail-fast; Anschrift is no longer
  mandatory when two further criteria are supplied.
- `parse`: `anzahlderverbleibendenversuche` (Wiederholanfrage steering)
  surfaces per Auskunft position.
- XTA verdict researched and recorded (docs/STANDARD-NOTES.md §7): the
  `<XTA>`-root container has no normative schema — the envelope stays an
  intermediary contract item; rmeld does not wrap.

## Unreleased — phase 1

- Vendored XMeld 26.11 schema set (+ XInneres modules, XÖV schemata)
  with offline xmllint catalog; provenance and checksums in
  `schema/PROVENANCE.md` / `schema/SHA256SUMS`.
- `crates/rmeld`: create 0600 „Anfrage zur einfachen
  Melderegisterauskunft" from JSON, parse 0601 „Antwort" and RTS
  0900/0910, classify into
  Fulfilled/Neutral/Rejected/TechnicalFault, XSD-validate offline via
  embedded schemas + xmllint.
- `crates/rmeld-cli` (`rmeld`): `create`, `check`, `validate` with
  fachlich exit codes (0/2/3/4/5/6) and `--json`.
- **Correction of the project brief**: „602.1" does not exist; the
  message pair is **0600/0601**. See `docs/STANDARD-NOTES.md`.
- Verified against the official XMeld schemas (fixtures + created
  messages) and the official KoSIT testsuite reference messages
  (FachspezifischEMRA001–006).
