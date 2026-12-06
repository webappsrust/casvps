# Translation guide

This guide explains how to translate CasVPS and keep locale files complete.
English (`en.json`) is the source for message keys and their meaning. Translators
change values in their locale file; they do not rename keys or edit English
source messages as part of a translation contribution.

## Supported locales

Locale catalogs are stored in `src/common/i18n/locales/{code}.json`, embedded
in the server, CLI, and agent binaries, and served to the web frontend by the
server. `src/common/i18n/registry.json` is the supported-language registry.
The registry, embedded files, language selector, and documented language list
must agree.

| Code | Language | Native name | Direction | Plural categories |
|------|----------|-------------|-----------|-------------------|
| `en` | English | English | `ltr` | `one`, `other` |
| `es` | Spanish | Español | `ltr` | `one`, `other` |
| `fr` | French | Français | `ltr` | `one`, `other` (`0` uses `one`) |
| `ar` | Arabic | العربية | `rtl` | `zero`, `one`, `two`, `few`, `many`, `other` |
| `de` | German | Deutsch | `ltr` | `one`, `other` |
| `it` | Italian | Italiano | `ltr` | `one`, `many`, `other` (`many` is for nonzero multiples of 1,000,000) |

These six languages are the required minimum. A locale is supported only when
its complete catalog is registered and embedded. Additional languages need a
complete locale file, a registry entry with native name, direction, and plural
categories, and a row in the project's language documentation. Keep the
catalog count and every supported-language list in sync.

## Locale file format

Locale catalogs are UTF-8 JSON with two-space indentation, no comments, and no
trailing commas. The top-level `meta` object records `language`, `name`,
`native_name`, `direction`, `version`, and `translators`. Message keys are
nested dot-separated names; plural messages are objects under their message
key.

```json
{
  "meta": {
    "language": "es",
    "name": "Spanish",
    "native_name": "Español",
    "direction": "ltr",
    "version": "1.0.0",
    "translators": []
  },
  "cli": {
    "messages": {
      "updated": "CasVPS CLI actualizado a {version}."
    }
  }
}
```

Translate values only. Preserve all keys and named placeholders exactly,
including braces and spelling. Placeholder order may change to fit the target
language. Translation interpolation uses literal replacement; do not use
positional placeholders such as `{0}` or printf tokens such as `%s`.

Translate complete phrases and sentences rather than concatenating fragments.
Keep markup out of catalog values; templates apply HTML safely. Preserve product
and brand names, protocol and technology names, code, filenames, configuration
keys, URLs, and literal values users enter, such as `dark` and `auto`. Use a
consistent register and follow the target language's punctuation, quotation,
spacing, gender, and case conventions.

Plural objects must contain every category listed for that language in the
registry. French uses `one` for zero and one. Italian uses `many` for nonzero
round multiples of one million; other counts use the category selected by the
locale's rules. Keep the `{count}` placeholder where the message needs it.

## Language selection

For web requests, language priority is:

1. A valid exact `?lang=` code for the current response.
2. A valid exact `lang` cookie. Invalid cookie values are ignored.
3. The best supported `Accept-Language` match, including a supported base
   locale for a regional tag such as `fr-CA`.
4. `server.i18n.default_language`, which defaults to `en` and must be supported.

The `lang` cookie lasts one year and uses `Path=/`, `SameSite=Lax`, and `Secure`.
There is no language selector in the site header. Visitors change persistent
language in the Language section of `/server/preferences`; the footer links to
`/server/preferences#language`. The Preferences form saves a language choice
only when Preferences consent is accepted. A shared `?lang=fr` URL selects the
response language and also persists to the one-year cookie when Preferences
consent is accepted. Without that consent, it affects only the current response.

For binary output, language priority is `--lang`, the binary's own
configuration, `LC_ALL`, `LANG`, then English. The server reads
`server.i18n.default_language`, the CLI reads `defaults.lang`, and the agent
reads its own `lang` setting. Locale environment values such as
`es_ES.UTF-8` resolve from their supported language code. Unsupported CLI flags
fall through to the binary configuration; unsupported configured values fall
back to English. Bootstrap help runs before configuration is loaded and uses
`--lang`, `LC_ALL`, `LANG`, then English.

The CLI and agent send the selected language in `Accept-Language` on API
requests. The server uses that language for translated API messages and
server-rendered pages.

## Keeping translations current

English is the source catalog for keys and meaning. When a user-facing English
string is added, changed, or removed, update every shipped locale in the same
change with the best available translation. AI translation is expected; human
translators can refine it at any time, and human corrections take precedence.
Do not leave a locale behind or add a temporary marker for machine-translated
text.

To update an existing locale, edit that locale's JSON file and add your name
or handle to `meta.translators` if you want public credit. A translator's
contribution should contain one locale file. Maintainers update this guide's
credits and the README language list when changes are merged.

To add a language:

1. Copy `en.json` to `src/common/i18n/locales/{code}.json` using the lowercase
   language code.
2. Translate every message and plural form; set the locale metadata and plural
   categories correctly.
3. Add the code, language names, direction, and plural categories to
   `src/common/i18n/registry.json`.
4. Add the language to the project documentation in the same change.
5. Rebuild all binaries so the new embedded catalog is available everywhere.

The build checks registry and catalog file parity, required locale metadata and
plural categories, exact message-key parity, interpolation placeholders,
nonempty values, and literal translation keys referenced by Rust sources. The
CLI's generated command, flag, argument, and route-label keys are checked too.
A missing or extra key, invalid plural shape, or placeholder mismatch is a
build failure. Runtime translation falls back to English defensively when a
locale value is missing. An unknown key uses the generic English “Translation
unavailable” message rather than displaying the key itself.

## Exceptions

The following content stays untranslated as specified by the project:

- Product and brand names, protocol and technology names, code, filenames,
  configuration keys, URLs, and literal values users enter.
- `llms.txt` headings, instructions, and route summaries. Resolved product
  branding may still be localized there.
- License-required DB-IP attribution text.
- The fixed-English last-resort error page, which is used when templates and
  translation lookup have failed.
- The service worker's first-use offline fallback. It is English until a page
  has stored translated offline strings; the first page load replaces it.

## Glossary

Reuse terms consistently within each locale.

| English term | Meaning to preserve |
|--------------|---------------------|
| **Server Admin** | An application administrator who manages CasVPS; not an operating-system root user. |
| **host** | The Linux machine running CasVPS and QEMU/KVM. |
| **node** | A CasVPS cluster member, not a guest workload. |
| **guest** | A virtual machine or container managed by CasVPS. |
| **workload** | A managed VM or container and its assigned resources. |
| **storage pool** | A storage provider or collection from which volumes are managed. |
| **volume** | A storage resource used by a workload or operator. |
| **snapshot** | A point-in-time workload state; not a backup unless specified. |
| **backup / restore** | A recoverable archive or restore operation; distinct from snapshots. |
| **token** | A bearer credential; distinct from a password, session, or one-time setup code. |
| **rotate** | Replace a credential while preserving its identity or policy where specified. |
| **revoke** | Immediately invalidate a credential or invitation; historical audit records may remain. |
| **cluster** | The group of CasVPS server nodes, not a collection of guests. |

## Review and credits

Review changed pages at widths of 320, 768, and 1280 pixels. Check keyboard
navigation, accessible names, clipping, wrapping, and overflow. For Arabic,
verify the right-to-left layout and direction. Long translations may be about
40% longer than English; check them in context. Add required font stacks for
scripts the system font stack does not cover and verify long unspaced text wraps.

Maintainers review key parity, placeholders, plural categories, glossary use,
layout, and the supported-language list. Native-speaker review is welcome but
is not a merge requirement. Translators are credited in `meta.translators` and
here when they request public credit. No translator credits are currently
listed.
