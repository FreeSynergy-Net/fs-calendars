# FreeSynergy Calendars – data package

fs-calendars is a **data package**: it holds no program code. Appointments are served by the module `event` (repo `fs-module-event`, owner of the JSCalendar `Event`, RFC 8984); the person comes from the module `person`. The program is the description of how to show them.

- `scaffold.toml` – the blueprint: program `calendars`, modules `event` (0.3.0) and `person` (0.4.0), type `Event`, four frontends.
- `forms/` – the frontends as forms descriptions: month, week, agenda, timeline (byte-identical to fs-kernel-forms main `361ea8865ed29c25d78a8cc85e15030c4bca1e31`, `forms/calendar/`); the month is the recommended one; see `forms/README.md`.

The package is one noarch RPM `fs-calendars` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter`), `fs-module-event`, `fs-module-person` and `freesynergy-filesystem`.

## What moved

Version 0.0.6 removed the old Rust code (core, local store, server, command line, window). Nothing is lost: the state before is the branch `archiv/2026-11-30/pre-data-only` (commit `e0244e76cdb4129336311dedbc18719051c22cde`). The store and the events logic are lifted into the module `event`.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).

## State

Not released (no tag). `event` 0.3.0 (contract 0.2.0) and `person` 0.4.0 are released on GitHub but not yet in the package repository. It also needs a starter release that compares the forms' range with `contract_version` (`fs-starter` after 0.0.15; the change is on its main branch). The forms bind the calendar menu and the calendar select. Switching frontends inside the window is not possible yet, and the settings window is not bound yet.
