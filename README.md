# FreeSynergy Calendars – data package

fs-calendars is a **data package**: it holds no program code. Appointments are served by the module `event` (planned repo `fs-module-event`, owner of the JSCalendar `Event`, RFC 8984); the person comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `calendars`, modules `event` (0.0.1) and `person` (0.0.3), type `Event`, four frontends.
- `forms/` – the frontends as forms descriptions: month, week, agenda, timeline (copied from fs-forms main `dac844d8a81353fcbc0ec487d05abe11fb954098`, `forms/calendar/`); see `forms/README.md`.

The package is one noarch RPM `fs-calendars` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter`), `fs-module-event`, `fs-module-person` and `freesynergy-filesystem`.

## What moved

Version 0.0.6 removed the old Rust code (core, local store, server, command line, window). Nothing is lost: the state before is the branch `archiv/2026-11-30/pre-data-only` (commit `e0244e76cdb4129336311dedbc18719051c22cde`). The store and the events logic are lifted into the module `event` (plan: `.scratch/kalender-plan/KLEINSTER-WEG.md`, steps K0, E1..E3).

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).
