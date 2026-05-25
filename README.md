# productivities-packages

Monorepo for `@productivities/*` packages — small, single-purpose libraries
extracted from products in the productivities suite (Depth, Distill, etc.) for
reuse across products and the wider community.

## Packages

| Package | Description |
|---|---|
| [`@productivities/document-sources`](./document-sources) | URL → document-source router. Detects PDF, EPUB, DOCX, Google Doc, YouTube, Markdown, LaTeX, RST, Jupyter, audio, video. Zero dependencies. |
| [`@productivities/document-extractor`](./document-extractor) | Universal URL → text extractor. Routes via `document-sources` and parses PDF, DOCX, EPUB, Markdown, LaTeX, RST, Jupyter, Google Docs, plain text. Browser/service-worker friendly. |

## Development

```bash
npm install     # installs both packages and shared devDeps
npm test        # runs each workspace's test script
```

Each package has its own `test` script (`vitest run`). Use `npm test -w @productivities/document-sources` to run just one.

## Publishing

Each package is versioned independently. To publish:

```bash
cd document-sources
npm version patch    # or minor / major
npm publish
```

Then bump `document-extractor`'s dep on `document-sources` to the new version if you changed the router API.

## License

MIT
