# Contributing

Keep Beauty small and useful for reading. Prefer semantic HTML, native browser behavior, logical
properties and readable CSS. New JavaScript behavior and framework-specific components belong in
consuming websites, not the core library.

1. Install with `npm ci` on Node 22 or newer.
2. Edit `src/`, never generated `dist/` files. Document changes to public tokens or behavior.
3. Run `npm run format`, `npm run check`, and `npm run test:browser` after installing Playwright's
   Chromium, Firefox and WebKit engines.
4. Review English/Russian examples at 320 px and desktop widths, both palettes and keyboard focus.
5. Include the generated distributables and a changelog entry with a focused change.

Use meaningful regression cases. Test behavior such as scope isolation or keyboard usability rather
than duplicating the implementation. Keep dependency versions exact; Dependabot proposes updates
that must pass the same checks. Report a bug with the browser, a small HTML example and expected
behavior at https://github.com/zavarovkv/beauty-css/issues.

## Development

Node.js 22 or newer is needed **only for contributors**.

```sh
npm ci
npm run check
npx playwright install chromium firefox webkit
npm run test:browser
npm run dev
```

Open `http://127.0.0.1:4173/`. Russian documentation is at `/ru/`. The English and Russian pages,
classless/prose specimens and right-to-left fixture are generated from `scripts/build-site.mjs`.
After editing a source file, rebuild it with `npm run build` and `npm run build:site`, then reload.

| Directory  | Responsibility                                                   |
| ---------- | ---------------------------------------------------------------- |
| `src/`     | Canonical plain CSS: tokens, content, forms, page layout         |
| `dist/`    | Generated distributables and checksums, committed for direct use |
| `scripts/` | Deterministic build, static demo generation and local preview    |
| `site/`    | Localized live specimens, demo layout and optional UI controls   |
| `tests/`   | Distribution, contrast, markup and browser behavior checks       |
| `docs/`    | CSS reference, architecture and release process                  |

`npm run build` generates readable/minified classless, prose and optional file picker files. Parsed selectors are scoped
with PostCSS; Lightning CSS validates and minifies the results. The [distribution manifest](dist/manifest.json) records version, byte/gzip sizes, SHA-256 and SHA-384 integrity values.

The npm package contains only source CSS, distributables, README, changelog and license. Build,
test, demo and browser dependencies are development-only. There are no install-time scripts.

## Build the independent demo

```sh
npm run build
SITE_BASE_URL=https://example.com/beauty/ SITE_DEFAULT_LANGUAGE=ru npm run build:site
```

Serve `_site/` at that URL. All local assets and navigation links are relative, so a subdirectory
works without rewriting files. Canonicals, alternate languages and the demo sitemap use
`SITE_BASE_URL`. `SITE_DEFAULT_LANGUAGE` accepts `en` (default) or `ru`; the other language lives
under its language code. The demo is available for local preview or independent hosting.

The catalog includes live specimens with expandable, copyable HTML, every public helper,
light/dark palette swatches and the complete variable reference. `site/catalog.mjs` owns the bilingual
specimens; each preview and its source share the same markup. Colors and token defaults come directly
from `src/tokens.css`. On wide screens contents stay beside the examples; on mobile they collapse into
a native disclosure. The optional script adds theme choice, copying and a local form demonstration.

The generator uses Node built-ins and the committed `dist/` files, so publishing a reviewed snapshot
needs no npm dependencies in a host site. Downloaded CSS matches the shown development version,
which may be ahead of npm. The demo does not publish an npm release.

[Architecture](docs/architecture.md) · [Release instructions](docs/releasing.md)
