# fs-calendars: forms descriptions of the frontends

A program is a blueprint plus forms descriptions (ADR 0096). These are **descriptions**, never a frontend crate. They show appointments of the module `event` (type `Event`, JSCalendar, RFC 8984). Copied from fs-kernel-forms main `ec2acd7b5b3677714b84fa096addb143a014e4e4` (`forms/calendar/`), format 4. One difference to that source: the `contract` lines say `event@>=0.2.0, <0.3.0` (source: `event@>=0.1.0, <0.2.0`).

| File | Frontend id (`id` of the file, named in `scaffold.toml`) | Block |
|---|---|---|
| `C-F1-monat.toml` | `calendar-month` | calendar-grid, month |
| `C-F2-woche.toml` | `calendar-week` | calendar-grid, week |
| `C-F3-agenda.toml` | `calendar-agenda` | calendar-grid, agenda |
| `C-F4-zeitleiste.toml` | `calendar-gantt` | timeline |

The module `event` serves the form `bars-in-time@1.1.0` (its catalog/forms.json, main ff814d68); pictures made from `[sample]` (fixture) show fixed events, not a running module.
