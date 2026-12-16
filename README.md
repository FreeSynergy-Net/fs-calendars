# FreeSynergy Calendars – data package

fs-calendars is a **data package**: it holds no program code. Appointments are served by the module `event` (repo `fs-module-event`, owner of the JSCalendar `Event`, RFC 8984); the person comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `calendars`, modules `event` (0.4.0) and `person` (0.5.0), type `Event`, one frontend.
- `forms/` – the one frontend `calendar` as a forms description (`forms/calendar.toml`, byte-identical to fs-kernel-forms v0.5.0, `forms/calendar/`); see `forms/README.md`.

The package is one noarch RPM `fs-calendars` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter`), `fs-module-event`, `fs-module-person` and `freesynergy-filesystem`.

## What moved

Version 0.0.6 removed the old Rust code (core, local store, server, command line, window). Nothing is lost: the state before is the branch `archiv/2026-11-30/pre-data-only` (commit `e0244e76cdb4129336311dedbc18719051c22cde`). The store and the events logic are lifted into the module `event`.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).

## State

Version 0.0.10 (working version, only lightly tested, may change) needs `fs-starter` 0.7.0, `event` 0.4.0 (contract 0.2.0) and `person` 0.7.2 or newer. Checked only with sample data on fs-starter 0.7.0; not yet run against installed event/person modules. It has one frontend, `calendar`, with the views month, week, day, agenda and timeline. Installed, it is started with the command `fs-calendars`. The forms bind the calendar menu and the calendar select.
