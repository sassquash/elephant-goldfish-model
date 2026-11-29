# Site Source (`site/src`)

## Overview
Astro application source for `egm.dev`, defining the Starlight `docs` content collection and organizing shared build utilities and page routes.

## Interface
- `[content.config.ts:collections]`: Exports `collections` containing a `docs` Astro content collection defined via `defineCollection`.
- `./lib/README.md`: Shared utilities for GitHub star count fetching and repository-relative Markdown link rewriting.
- `./pages/README.md`: Astro landing page (`index.astro`) and raw Markdown API route (`[...slug].md.ts`).

## Invariants
- `[content.config.ts:collections.docs.loader]`: Loads Markdown files matching `docs/site/**/*.md` from `base: '..'`.
- `[content.config.ts:generateId]`: Derives entry IDs by removing `'docs/site/'` and the trailing `'.md'` extension.
- `[content.config.ts:collections.docs.schema]`: Validates collection entries against `@astrojs/starlight/schema` `docsSchema()`.

## Side Effects
- None

## Verification
- Run: `npm test`
