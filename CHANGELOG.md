# Changelog

## 0.0.6 (note)

### English
- `scaffold.toml`: the capability key is `events` (decision C3: `calendars` is the program name, not a capability; key from fs-interfaces `schema/capabilities.txt`, "events | Events | stable | Events (JSCalendar Event)"). Nothing else changed. Written with the help of Claude (Anthropic).

### Deutsch
- `scaffold.toml`: der Capability-Schlüssel ist `events` (Entscheid C3: `calendars` ist der Programmname, keine Capability; Schlüssel aus fs-interfaces `schema/capabilities.txt`). Sonst unverändert. Mit Hilfe von Claude (Anthropic) geschrieben.

## 0.0.6

### English
- Data package (workflow modul-neu/katalog, step P1 of the calendar plan): fs-calendars holds no code any more. Removed: all crates, `Cargo.*`, `.cargo/`, scripts, packaging, todo, conventions. State before: branch `archiv/2026-11-30/pre-data-only` (`e0244e76cdb4129336311dedbc18719051c22cde`).
- Functions that left: the local event store (fs-objects v5), create/edit/delete/restore/history, iCalendar and JSCalendar import/export, invitations, the provisional window and the command line. They are lifted into the module `event`.
- `scaffold.toml`: program 0.0.6, modules `event` 0.0.1 and `person` 0.0.3 (RPM requires `fs-module-event >= 0.0.1`, `fs-module-person >= 0.0.3`), type `Event`, four `[[frontend]]` (calendar-month, -week, -agenda, -gantt). `forms/`: C-F1..C-F4 from fs-forms `91b7a499`. CI callers pinned to fs-release `8033f1d1cdc4cd7da83222ea41b5a0d9ea37b6fa`, `release.yml` `kind: data`. Written with the help of Claude (Anthropic).

### Deutsch
- Daten-Paket (Workflow modul-neu/katalog, Schritt P1 des Kalenderplans): fs-calendars enthält keinen Code mehr. Entfernt: alle Crates, `Cargo.*`, `.cargo/`, Skripte, Packaging, todo, conventions. Stand davor: Branch `archiv/2026-11-30/pre-data-only` (`e0244e76cdb4129336311dedbc18719051c22cde`).
- Entfallene Funktionen: lokaler Termin-Speicher (fs-objects v5), Anlegen/Bearbeiten/Löschen/Wiederherstellen/Verlauf, iCalendar- und JSCalendar-Import/-Export, Einladungen, das vorläufige Fenster und die Kommandozeile. Sie werden ins Modul `event` gehoben.
- `scaffold.toml`: Programm 0.0.6, Module `event` 0.0.1 und `person` 0.0.3 (RPM verlangt `fs-module-event >= 0.0.1`, `fs-module-person >= 0.0.3`), Typ `Event`, vier `[[frontend]]`. `forms/`: C-F1..C-F4 aus fs-forms `91b7a499`. CI-Aufrufer auf fs-release `8033f1d1cdc4cd7da83222ea41b5a0d9ea37b6fa` gepinnt, `release.yml` `kind: data`. Mit Hilfe von Claude (Anthropic) geschrieben.
