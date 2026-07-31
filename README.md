# Greenpeace PT — Validador de Leads

Offline CSV validator used by our telemarketing agency in Portugal to check lead
files before sending them for Salesforce ingestion.
Development based on our [existing validator for Spain](https://colabora.greenpeace.es/validador-nuevas-tipificaciones/)
by [Osvaldo Gago](https://github.com/osvik).

**Live:** https://greenpeace.github.io/gppt-validador-leads/

## What it is

A single self-contained HTML file. No build step, no dependencies, no server.
Opening `index.html` in any browser runs it — from this URL, from a local copy,
or with no internet connection at all.

**No data leaves the browser.** The CSV is read locally via the File API and is
never uploaded anywhere. There is no backend and no logging. This matters because
the files contain donor names, NIFs, IBANs, phone numbers and addresses.

## Scope

Portugal only. This is a clone of the Spanish validator, not a shared codebase —
Spain's rules were removed rather than kept behind a locale switch. The two tools
will drift, and that is intentional.

Notable differences from the Spanish original:

- NIF (9 digits, mod-11 check digit) instead of DNI/NIE
- IBAN `PT` + 23 digits, with a real mod-97 checksum; the `PT` prefix must be uppercase
- Postcode `0000-000` instead of 5 digits
- Portuguese phone ranges, with the two columns mutually exclusive: `PHONE` takes
  landlines (`2…`, plus `30…` nomadic VoIP) and `MOBILEPHONE` takes mobiles
  (`91/92/93/96`). A number in the wrong column is an error naming the right one.
- 20 Salesforce districts — note `Azores` in English, every other value in Portuguese
- Positive outcome is any `CIERREDESC` starting with `Interessado`
- No donation flow: `1st payment Amount` and `Transaction Payment Method` must be empty
- Commas are rejected in every field, quoted or not
- Rows whose field count doesn't match the header are reported as structural errors,
  naming the column that most likely contains a stray delimiter

## Changing the rules

Everything intended to be edited is in the `CONFIGURATION` block at the top of the
`<script>` section:

| Constant | Purpose |
|---|---|
| `RESPONSE_CODES` | Valid call response codes |
| `isPositiveOutcome` | Which responses trigger the cross-field checks |
| `DISTRICTS` / `DISTRICT_ALIASES` | Salesforce district values and known misspellings |
| `SOURCES`, `GENDERS`, `FREQUENCIES` | Picklist values |
| `NO_DONATION_FLOW` | Set `false` if a one-off donation flow is added |
| `START_DATE_WINDOW` | Donation start date window: `12-months` or `calendar-year` |
| `WARN_WHITESPACE` | Warn about leading/trailing spaces (off — Salesforce trims them) |
| `COLUMNS` | Expected CSV header, in order |
| `MSG` | All agent-facing error text |

Validation logic lives below that and generally shouldn't need touching to adjust
a threshold or a list.

Code, identifiers and comments are in English; every string shown to the agent is in
Portuguese and lives in `MSG` or inline in the render functions.

## Releasing a change

1. Edit `index.html`
2. Bump `VERSION` **and** the `<span class="stamp">` in the header — they are separate
3. Commit, and tag the commit with the same version

The version is shown in the UI and written into every saved report, so the first
support question is always "que versão diz?". Tagging means you can retrieve the
exact file an agent was running.

Browsers cache aggressively. After a release, agents may need `Ctrl+Shift+R`.
