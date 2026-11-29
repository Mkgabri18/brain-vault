Applicazione consumatrice, esterna alla repository
    ├── @htmx-server/core
    ├── @htmx-server/adapter-express ──→ core + Express
    ├── @htmx-server/htmx ─────────────→ core
    └── @htmx-server/renderer-pug ─────→ core + Pug

core non dipende dagli altri package.