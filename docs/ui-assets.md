# Server-rendered UI assets

The GraphiQL page at `/server/docs/graphql` uses local, pinned JavaScript and
CSS. The browser does not load the explorer or its runtime from a CDN.

| Package | Version | Files used | npm registry integrity |
|---------|---------|------------|------------------------|
| `graphiql` | `1.0.6` | `graphiql.min.js`, `graphiql.min.css` | `sha512-PgKEfWkXxU4Lx92eSEcLF/2en5bjGplxNwwLCKEQ82xU7t8wfj4UL46Zwx40E9LcxJum6KRfGzMjcY+bNwHzpQ==` |
| `react` | `16.14.0` | `react.production.min.js` | `sha512-0X2CImDkJGApiAlcf0ODKIneSwBPhqJawOa5wCtKbu7ZECrmS26NvtSILynQ66cgkT/RJ4LidJOc3bUESwmU8g==` |
| `react-dom` | `16.14.0` | `react-dom.production.min.js` | `sha512-1gCeQXDLoIqMgqD3IO2Ah9bnf0w9kzhwN5q4FGnHZ67hBm9yePzB5JJAIQCc8x3pFnNlwFq4RidZggNAAkzWWw==` |

The files are kept under `src/web/ui/static/vendor/{package}/{version}/` with
the upstream MIT license in each package directory. Update the files and this
table together when changing a pinned release. The project-authored startup
code remains in `src/web/ui/static/js/docs-graphql.js`; it is separate from
the vendored files.

GraphiQL follows the application theme through the generated
`/static/css/graphql-theme.css`, which uses the shared theme tokens. When
JavaScript is unavailable, the page still provides a server-rendered GET form
that submits a GraphQL query to the versioned API endpoint.
