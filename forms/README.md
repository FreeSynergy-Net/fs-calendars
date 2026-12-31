# fs-calendars: forms description of the frontend

A program is a blueprint plus forms descriptions (ADR 0096). This is a **description**, never a frontend crate. It shows appointments of the module `event` (type `Event`, JSCalendar, RFC 8984). Byte-identical to `forms/calendar/calendar.toml` of fs-kernel-forms (tag `v0.22.4`, the newest tag; the same bytes are in every tag from v0.17.0 on), format 4; the `contract` lines say `event@>=0.2.0, <0.3.0`.

| File | Frontend id (`name` of the file, named in `program.toml`) | Views |
|---|---|---|
| `calendar.toml` | `calendar` | month, week, day, agenda (block `calendar-grid`), timeline (block `timeline` at the same place) |

Views are not frontends. The four former view descriptions are kept in `docs/folded-calendar-views/` (not packaged).

The module `event` serves the form `bars-in-time@1.1.0` (its catalog/forms.json, main ff814d68); pictures made from `[sample]` (fixture) show fixed events, not a running module.
