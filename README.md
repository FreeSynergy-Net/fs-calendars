# FreeSynergy Calendars – data package

fs-calendars is a **data package**: it holds no program code. Appointments are served by the module `event` (repo `fs-module-event`, owner of the JSCalendar `Event`, RFC 8984); the person comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `calendars`, modules `event` (0.3.0) and `person` (0.4.0), type `Event`, four frontends.
- `forms/` – the frontends as forms descriptions: month, week, agenda, timeline (byte-identical to fs-kernel-forms v0.4.0, `14c8d0a9a7e01fbeb278201ce4e7749096e659d8`, `forms/calendar/`); the month is the recommended one; see `forms/README.md`.

The package is one noarch RPM `fs-calendars` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter`), `fs-module-event`, `fs-module-person` and `freesynergy-filesystem`.

## What moved

Version 0.0.6 removed the old Rust code (core, local store, server, command line, window). Nothing is lost: the state before is the branch `archiv/2026-11-30/pre-data-only` (commit `e0244e76cdb4129336311dedbc18719051c22cde`). The store and the events logic are lifted into the module `event`.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).

## State

Version 0.0.7 needs `fs-starter` 0.0.16 (it compares the forms' range with `contract_version`), `event` 0.3.0 (contract 0.2.0) and `person` 0.4.0. Installed, it is started with the command `fs-calendars`. The forms bind the calendar menu and the calendar select. Switching frontends inside the window is not possible yet, and the settings window is not bound yet. The sample data of the four forms name the fixed source `calendars.sample`, which a host has from fs-forms 0.4.0 on; `fs-starter` 0.0.16 is older.
