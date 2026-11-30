# fs-calendars: forms descriptions of the frontends

A program is a blueprint plus forms descriptions (ADR 0096). These are **descriptions**, never a frontend crate. They show appointments of the module `event` (type `Event`, JSCalendar, RFC 8984). Copied from fs-forms main `dac844d8a81353fcbc0ec487d05abe11fb954098` (`forms/calendar/`), format 4, range `event@>=0.0.1, <0.1.0`.

| File | Frontend id (`id` of the file, named in `scaffold.toml`) | Block |
|---|---|---|
| `C-F1-monat.toml` | `calendar-month` | calendar-grid, month |
| `C-F2-woche.toml` | `calendar-week` | calendar-grid, week |
| `C-F3-agenda.toml` | `calendar-agenda` | calendar-grid, agenda |
| `C-F4-zeitleiste.toml` | `calendar-gantt` | timeline |

The module `event` serves the form `bars-in-time@1.1.0` (its catalog/forms.json, main ff814d68); the pictures still show the fixed events of `[sample]` (fixture), not a running module.
