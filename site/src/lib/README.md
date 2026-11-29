# Site Libraries (`site/src/lib`)

## Overview
Shared utility modules for fetching repository metadata and rewriting repository-relative Markdown links and images during site and documentation builds.

## Interface
- `[github-stars.ts:githubStars]`: Exported `Promise<number | null>` resolving to the repository `stargazers_count` or `null`.
- `[repository-markdown.mjs:repositoryLink]`: Exported function `(url, file, image = false)` returning a resolved GitHub blob/tree or `raw.githubusercontent.com` URL, or the original `url`.
- `[repository-markdown.mjs:transformRepositoryMarkdown]`: Exported function `(tree, file)` transforming a Markdown AST in place.
- `[repository-markdown.mjs:remarkRepositoryLinks]`: Exported remark plugin factory returning `(tree, file) => transformRepositoryMarkdown(tree, file.path)`.

## Invariants
- `[github-stars.ts:githubStars]`: Enforces a 5000 ms request timeout via `AbortSignal.timeout(5000)`, returns `null` if `!response.ok` or on any thrown/rejected error, and only returns `data.stargazers_count` when `Number.isSafeInteger(data.stargazers_count) && data.stargazers_count >= 0`.
- `[github-stars.ts:GITHUB_TOKEN]`: Conditionally attaches an `Authorization: Bearer <token>` header only when `process.env.GITHUB_TOKEN` is truthy.
- `[repository-markdown.mjs:root]`: Computes repository root as `resolve(process.cwd(), '..')`.
- `[repository-markdown.mjs:repositoryLink]`: Returns `url` unchanged if it matches `/^(?:[a-z][a-z\d+.-]*:|\/|#)/i` or `/[\[\]]/`; throws an `Error` if `boundary.startsWith('..')`, `target.origin !== 'https://github.com'`, or `!target.pathname.startsWith('/google/elephant-goldfish-model/blob/main/')`; requires the local path to exist for `statSync(local)`.
- `[repository-markdown.mjs:transformRepositoryMarkdown]`: Removes `tree.children[0]` only when `file` matches `/(?:^|[\\/])SKILL\.md$/` and `tree.children[0]?.type === 'heading' && tree.children[0].depth === 1`; treats `definition` nodes as images only when their identifier appears in an `imageReference` node.

## Side Effects
- `[github-stars.ts:githubStars]`: Issues a network `fetch()` request to `https://api.github.com/repos/google/elephant-goldfish-model` at module evaluation time.
- `[repository-markdown.mjs:repositoryLink]`: Reads filesystem metadata synchronously via `statSync(local)`.
- `[repository-markdown.mjs:transformRepositoryMarkdown]`: Mutates the input AST `tree` in place via `tree.children.shift()` and reassigning `node.url` on `link`, `image`, and `definition` nodes.

## Verification
- Run: `npm test` (and `npm run check:docs` after `npm run build` in `site/`)
