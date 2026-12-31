# Changelog

Version = tag.

## Unreleased

- fsf/1 conversion (written with AI help, Claude Sonnet 5.5): the program is read from the hand-written `program.toml` (fsp/1); `scaffold.toml`, `packaging/layout` and the generated workflows are gone; `check.yml` runs the docs-only gates; the frontend file carries the fsf/1 header.

- Changed (AI help, Claude Sonnet 5.5): the floors of the modules the program names move to the released tags: `event` 0.4.0 to 0.5.2 (contract `event` 0.2.0 is unchanged, so `forms/calendar.toml` binds the same range) and `person` 0.7.2 to 0.9.1.

## 0.0.10

Working version, only lightly tested, may change.

### English
- Release signed with a purpose: the release workflow is pinned to `fs-tool-release` d2a5b2da, so `packages` 0.3.0 accepts the package. Pin only, no code change in this program. Checked: not run here beyond `fs-blueprint check`; the release itself is not yet run. Written with AI help (Claude Sonnet 5.5).

### Deutsch
- Release mit einem Zweck signiert: der Release-Workflow ist auf `fs-tool-release` d2a5b2da gepinnt, damit `packages` 0.3.0 das Paket annimmt. Nur Pin, keine Codeänderung in diesem Programm. Geprüft: hier nur `fs-blueprint check` ausgeführt; das Release selbst ist noch nicht gelaufen. Mit KI-Hilfe geschrieben (Claude Sonnet 5.5).

## 0.0.9

Working version, only lightly tested, may change.

### English
- `scaffold.toml`: `starter_min` 0.0.19 -> 0.7.0 (the package asks for `fs-starter >= 0.7.0`); program version 0.0.8 -> 0.0.9. Module `person` floor 0.5.0 -> 0.7.2 (as fs-people: first served package of the 0.7 line, AI-read guard on names). Generated files regenerated. Checked only with sample data on fs-starter 0.7.0; not yet run against installed event/person modules. Written with the help of Claude Sonnet 5.5 (Anthropic).

### Deutsch
- `scaffold.toml`: `starter_min` 0.0.19 -> 0.7.0 (das Paket verlangt `fs-starter >= 0.7.0`); Programmversion 0.0.8 -> 0.0.9. Untergrenze des Moduls `person` 0.5.0 -> 0.7.2 (als fs-people: erstes ausgeliefertes Paket der 0.7-Linie, KI-Lesesperre für Namen). Generierte Dateien neu erzeugt. Nur mit Beispieldaten auf fs-starter 0.7.0 geprüft; noch nicht gegen die installierten Module event/person ausgeführt. Geschrieben mit Hilfe von Claude Sonnet 5.5 (Anthropic).

## 0.0.8 (prepared)

### English
- (0.0.8) Needs the modules `event` 0.4.0 and `person` 0.5.0 or newer: fs-starter 0.0.19 does not open older ones. Written with the help of Claude Sonnet 5.5 (Anthropic).
- One frontend `calendar`; month, week, day, agenda and timeline are views inside it. Replaces the four `fs-frontend-calendars-calendar-*` packages. Needs fs-starter 0.0.19; not published before that starter. (0.0.8) `forms/calendar.toml` is byte-identical to fs-kernel-forms v0.5.0. Written with the help of Claude Sonnet 5.5 (Anthropic).
- `forms/`: the sample data of all four views name the calendars (`calendars.sample`); C-F1..C-F4 byte-identical to fs-kernel-forms v0.4.0, `14c8d0a9a7e01fbeb278201ce4e7749096e659d8`. A host has this fixed source from fs-forms 0.4.0 on. Written with the help of Claude Sonnet 5.5 (Anthropic).

### Deutsch
- (0.0.8) Braucht die Module `event` 0.4.0 und `person` 0.5.0 oder neuer: fs-starter 0.0.19 öffnet ältere nicht. Geschrieben mit Hilfe von Claude Sonnet 5.5 (Anthropic).
- Ein Frontend `calendar`; Monat, Woche, Tag, Agenda und Zeitleiste sind Ansichten darin. Ersetzt die vier Pakete `fs-frontend-calendars-calendar-*`. Braucht fs-starter 0.0.19; vor diesem Starter nicht veröffentlicht. (0.0.8) `forms/calendar.toml` ist byte-identisch mit fs-kernel-forms v0.5.0. Geschrieben mit Hilfe von Claude Sonnet 5.5 (Anthropic).
- `forms/`: die Beispieldaten aller vier Ansichten nennen die Kalender (`calendars.sample`); C-F1..C-F4 byte-identisch mit fs-kernel-forms v0.4.0, `14c8d0a9a7e01fbeb278201ce4e7749096e659d8`. Ein Host hat diese feste Quelle ab fs-forms 0.4.0. Geschrieben mit Hilfe von Claude Sonnet 5.5 (Anthropic).

## 0.0.7

### English
- 0.0.6 was tagged but never released: its release run did not start, because `release.yml` did not grant `actions: read`. The permission is added; 0.0.7 is the first release with everything listed under 0.0.6. Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.6

### English
- The files generated from `scaffold.toml` (CI caller `check.yml`, `.gitattributes`, `packaging/`) are regenerated with `fs-blueprint` of that state. Left out: `packaging/layout/` (its `[package]` table is refused by the program-code gate) and `windows.yml` (cannot install the tool, and would fail on the left-out file). Written with the help of Claude Sonnet 5.5 (Anthropic).
- The package carries the command `fs-calendars` (a link to `fs-starter`); the `.desktop` entry says `Exec=fs-calendars`. Written with the help of Claude Sonnet 5.5 (Anthropic).
- CI pins (`uses:` and `[ci] release`) raised to fs-tool-release `5e9f6cf3db59d2fa5b7935977055baf25d60c63b`, which knows `"fs:link"` and makes that command; `[program] starter_min = "0.0.16"` (the package asks for `fs-starter >= 0.0.16`). Written with the help of Claude Sonnet 5.5 (Anthropic).
- `scaffold.toml`: `[program] "fs:link" = "*=linked,process"` (the standalone program links every module; a module may still run as its own process). Written with the help of Claude Sonnet 5.5 (Anthropic).
- No data migration: data of 0.0.5 is not taken over and may be overwritten.
- Switching frontends inside the window is not possible yet.
- The settings window is not bound yet.
- `forms/`: C-F1..C-F4 byte-identical to fs-kernel-forms main `361ea8865ed29c25d78a8cc85e15030c4bca1e31` (calendar menu and calendar select, drag in the month, `extends` is `net.freesynergy.Calendars`, range `event@>=0.2.0, <0.3.0`). `scaffold.toml`: `calendar-month` is the recommended frontend; module floors `event` 0.1.0 -> 0.3.0 (carries `contract_version` 0.2.0) and `person` 0.1.0 -> 0.4.0. The range is compared with `contract_version` from `fs-starter` 0.0.16 on. Written with the help of Claude Sonnet 5.5 (Anthropic).
- Data package prepared for several calendars: `scaffold.toml` modules `event` 0.1.0 (calendars `scope calendars`; commands event.get/list/search, calendar.create/list/rename/delete) and `person` 0.1.0 (tags `v0.1.0`, crates `fs-event`/`fs-person` 0.1.0 in the registry index), `[ci] release` and the CI callers pinned to fs-release `abba487203151a32d186c2295720991d52876b5b`. `forms/`: C-F1..C-F4 re-copied from fs-forms main `c679357b45315fab53b1db444c0d010e609e5fa8`; the only difference to before is the range `event@>=0.0.1, <0.2.0` (was `<0.1.0`). The forms still show example data until the host serves data; search in the form follows. Not tagged. Written with the help of Claude Sonnet 5.5 (Anthropic).
- `forms/`: C-F4 comment names fs-components 1e20720c (byte-identical to fs-forms branch `unreviewed/pin-w23-calendar`, C-F1..C-F3 unchanged).
- `forms/`: C-F1..C-F4 re-copied byte-identical from fs-forms branch `unreviewed/calendar-p2-r2` (head `a6d223c3edf352bbcbdcd8cc0d358fce2a830dcb`): C-F1 side month compact, create button `event.create` at the empty state (words de+en); C-F4 comment names fs-components 2b90eef3.
- `forms/`: C-F1..C-F4 re-copied byte-identical from fs-forms branch `unreviewed/calendar-bind` (comments only: the module `event` serves `bars-in-time@1.1.0`; `timeline` has no command slot at fs-components ca9e0b20). Written with the help of Claude (Anthropic).
- `forms/`: C-F1..C-F4 re-copied byte-identical from fs-forms `dac844d8a81353fcbc0ec487d05abe11fb954098` (calendar actions menu/activate/event.*). Written with the help of Claude (Anthropic).
- `scaffold.toml`: the capability key is `events` (decision C3: `calendars` is the program name, not a capability; key from fs-interfaces `schema/capabilities.txt`, "events | Events | stable | Events (JSCalendar Event)"). Nothing else changed. Written with the help of Claude (Anthropic).
- Data package (workflow modul-neu/katalog, step P1 of the calendar plan): fs-calendars holds no code any more. Removed: all crates, `Cargo.*`, `.cargo/`, scripts, packaging, todo, conventions. State before: branch `archiv/2026-11-30/pre-data-only` (`e0244e76cdb4129336311dedbc18719051c22cde`).
- Functions that left: the local event store (fs-objects v5), create/edit/delete/restore/history, iCalendar and JSCalendar import/export, invitations, the provisional window and the command line. They are lifted into the module `event`.
- `scaffold.toml`: program 0.0.6, modules `event` 0.0.1 and `person` 0.0.3 (RPM requires `fs-module-event >= 0.0.1`, `fs-module-person >= 0.0.3`), type `Event`, four `[[frontend]]` (calendar-month, -week, -agenda, -gantt). `forms/`: C-F1..C-F4 from fs-forms `91b7a499`. CI callers pinned to fs-release `8033f1d1cdc4cd7da83222ea41b5a0d9ea37b6fa`, `release.yml` `kind: data`. Written with the help of Claude (Anthropic).

## 0.0.5

- **Window back (C0):** new package `fs-calendars-simple`, the standard frontend. Calendars on the left (all, Private, Work, Family, Holidays), a large title with the shown range, Previous / Today / Next, the choice Month | Week | Day | Agenda, and the view of `calendar-view` from fs-components v0.0.28 (time axis, lanes for overlapping items, all-day bar, today and now marked). German and English (MessageFormat 2). The window shows **example data marked once as a preview** (`mode(capabilities)` drops them when the server offers `appointments`); every menu entry is locked "coming soon". A context menu (right click, menu key, Shift+F10): New appointment here, Edit and Delete locked with their reason, Today. Start page and "What comes". Headless pictures with `--picture`.
- **Starter:** `fs-calendars` and `fs-calendars app` open the frontend `fs-calendars-simple` next to the program and pass the words and the exit code on (before: "not available", exit 2). A missing frontend is said in German and English, exit 1. The starter starts no server: none speaks appointments yet.
- **Lock (A4):** `check_lock_sources` strict is red (four libraries with two sources; each binary links exactly one `fs-types` source); the V1+ lift of the core is the next run, before the next calendars release; no `.fs-lock-sources.toml` with `strict = true` until then. / Auf Deutsch: `check_lock_sources` strict ist rot (vier Bibliotheken mit zwei Quellen; jedes Binary linkt genau eine `fs-types`-Quelle); der V1+-Lift des Kerns ist der nächste Lauf, vor dem nächsten calendars-Release; bis dahin keine `.fs-lock-sources.toml` mit `strict = true`.
- **Look:** a legend line with a dot in the calendar colour for each calendar (the navigation list of the shell cannot colour a dot); Previous/Next as arrows, Today as text, light buttons. / Auf Deutsch: Legendenzeile mit Punkt in der Kalenderfarbe je Kalender (die Navigationsliste der Shell kann keinen Punkt färben); Zurück/Vor als Pfeile, Heute als Text, helle Knöpfe.
- **Not in this version:** real appointments in the window, create and change, series dialog, calendar tick boxes, mini calendar, keys; see DESIGN, "Window `fs-calendars-simple`".
