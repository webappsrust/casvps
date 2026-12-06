# Translation

CasVPS translation requirements, supported locales, language selection,
catalog format, contribution workflow, glossary, and review guidance are in the
[translator guide](translating.md).

The catalogs in `src/common/i18n/locales/` are embedded in the server, CLI, and
agent. English (`en.json`) is the source for message keys and meaning; all
supported locales must retain exact key, placeholder, and plural-category
parity. A valid `?lang=` selects the current response and persists in the
one-year language cookie only when Preferences consent is accepted. The build
validates the registry and catalogs before compiling.
