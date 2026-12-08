# fs-calendars: forms descriptions of the frontends

A program is a blueprint plus forms descriptions (ADR 0096). These are **descriptions**, never a frontend crate. They show appointments of the module `event` (type `Event`, JSCalendar, RFC 8984). Byte-identical to fs-kernel-forms main `361ea8865ed29c25d78a8cc85e15030c4bca1e31` (`forms/calendar/`), format 4; the `contract` lines say `event@>=0.2.0, <0.3.0`.

| File | Frontend id (`id` of the file, named in `scaffold.toml`) | Block |
|---|---|---|
| `C-F1-monat.toml` | `calendar-month` | calendar-grid, month |
| `C-F2-woche.toml` | `calendar-week` | calendar-grid, week |
| `C-F3-agenda.toml` | `calendar-agenda` | calendar-grid, agenda |
| `C-F4-zeitleiste.toml` | `calendar-gantt` | timeline |
| `C-F5-due.toml` | `calendar-due` | calendar-grid, agenda: due dates of tasks (module `planning`, read only) |

`C-F5-due.toml` is written here, not copied from fs-kernel-forms.

The module `event` serves the form `bars-in-time@1.1.0` (its catalog/forms.json, main ff814d68); pictures made from `[sample]` (fixture) show fixed events, not a running module.
