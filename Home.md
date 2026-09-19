# Keepical — Wiki

Welcome to the code wiki for **Keepical**: a static, fully client-side web app for
loss-minimizing editing of `.ics` files without losing unknown properties,
`VTIMEZONE`, `VALARM`, or HTML content during roundtrips.

> **Core promise:** If you only change an event title, all other properties of that
> event **and** all other `VEVENT`s remain as byte-identical as possible.


## Wiki conventions

- Each page describes **one** topic and links to the relevant source files.
- Code references use paths relative to the project root, for example `src/export/patch.ts`.
- Diagrams use Mermaid and are rendered directly by GitHub.
