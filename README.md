# FreeSynergy Calendars – data package

fs-calendars is a **data package**: it holds no program code. Appointments are served by the module `event` (planned repo `fs-module-event`, owner of the JSCalendar `Event`, RFC 8984); the person comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `calendars`, modules `event` (0.1.0) and `person` (0.1.0), type `Event`, four frontends.
- `forms/` – the frontends as forms descriptions: month, week, agenda, timeline (copied from fs-forms main `c679357b45315fab53b1db444c0d010e609e5fa8`, `forms/calendar/`); see `forms/README.md`.

The package is one noarch RPM `fs-calendars` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter`), `fs-module-event`, `fs-module-person` and `freesynergy-filesystem`.

## What moved

Version 0.0.6 removed the old Rust code (core, local store, server, command line, window). Nothing is lost: the state before is the branch `archiv/2026-11-30/pre-data-only` (commit `e0244e76cdb4129336311dedbc18719051c22cde`). The store and the events logic are lifted into the module `event` (plan: `.scratch/kalender-plan/KLEINSTER-WEG.md`, steps K0, E1..E3).

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).

## State

Data package: appointments in several calendars (module `event` 0.1.0, calendar scope `calendars`). Not yet: the frontends still show example data until the host serves data (B7/select); search in the form follows; calendar rename/delete and the calendar select in the forms come with the next forms package. Not released (no tag).
