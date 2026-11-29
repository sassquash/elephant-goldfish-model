# Site Pages (`site/src/pages`)

## Overview
Astro page and API route entry points rendering the landing page and raw Markdown endpoints for documentation entries.

## Interface
- `[[...slug].md.ts:getStaticPaths]`: Exported async function that loads the `'docs'` collection via `getCollection('docs')` and maps each entry to `{ params: { slug: entry.id }, props: { entry } }`.
- `[[...slug].md.ts:GET]`: Exported `APIRoute` handler that parses `props.entry.body` (defaulting to `''`) with `unified`/`remarkParse`/`remarkGfm`, runs `transformRepositoryMarkdown(tree, resolve(entry.filePath))`, prepends `# ${entry.data.title}\n\n${entry.data.description ?? ''}\n\n` to the stringified Markdown, and returns a `Response` with `'Content-Type': 'text/markdown; charset=utf-8'`.
- `[index.astro:Base]`: Astro page component rendering `<Base title={title} description={description}>` with inline `application/ld+json` `WebSite` schema (`name: 'Elephant-Goldfish Model'`, `alternateName: 'EGM'`, `url: 'https://egm.dev/'`), `<Nav />`, `<main id="main"><Home /></main>`, and `<Footer />`.

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `npm test`
