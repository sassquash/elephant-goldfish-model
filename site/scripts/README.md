# Site Scripts (`site/scripts`)

## Overview
Build verification, browser analytics regression testing, and screenshot/OG image capture scripts for `egm.dev`.

## Interface
- `[capture.mjs:capture]`: `async function capture({ url, out, width, height, scheme = 'light', fullPage = false, scale = 1 })`.
- `[capture.mjs:server]`: HTTP server bound to `127.0.0.1:0` serving `site/dist/` with MIME types for `.html`, `.css`, `.js`, `.svg`, `.png`, `.woff2`.
- `[capture.mjs:CHROME_PATH]`: `process.env.CHROME_PATH` optional Chrome executable override.
- `[check-docs.mjs:githubStars]`: Imports and tests `../src/lib/github-stars.ts?test=${index}`.
- `[check-docs.mjs:repositoryLink]`: Imports and tests `repositoryLink`, `transformRepositoryMarkdown`, `remarkRepositoryLinks` from `../src/lib/repository-markdown.mjs`.
- `[verify-analytics.mjs:route]`: CLI arg `process.argv[3]` (defaults to `'/'`, allowed: `'/'` or `'/guide'`).
- `[verify-analytics.mjs:disabled]`: CLI arg `process.argv[2]` path to built HTML without an analytics ID.
- `[verify-analytics.mjs:CHROME_PATH]`: `process.env.CHROME_PATH` optional Chrome executable override.
- `[verify-analytics.mjs:visit]`: `async function visit(host, { failed = false, holdGtag = false, html = enabled } = {})`.
- `[og.html:body]`: Static 1200x630 light-mode HTML/CSS template referencing `../src/styles/tokens.css` and `../src/assets/fonts/google-sans-flex.woff2`.

## Invariants
- `[capture.mjs:server]`: Trailing-slash request paths resolve to `${path}index.html` under `dist/`.
- `[capture.mjs:capture]`: Waits for `waitUntil: 'networkidle0'` and `document.fonts.ready` before calling `page.screenshot`.
- `[capture.mjs:browser]`: Launches Chrome with `channel: 'chrome'` and `args: ['--no-sandbox']`; closes browser and server in `finally`.
- `[check-docs.mjs:githubStars]`: Returns `11832` for `{ ok: true, count: 11832 }` and `null` for negative count, string count, `!ok`, or thrown fetch error.
- `[check-docs.mjs:repositoryLink]`: Resolves repo-relative links/images against `skills/egm-draft/SKILL.md` to `blob/main`, `tree/main`, or `raw.githubusercontent.com`; preserves `#section`, `/guide`, `https://`, `mailto:`, and `[RelativePath]#L1`; throws `/escapes/` or `/ENOENT/` for escaping/missing paths.
- `[check-docs.mjs:transformRepositoryMarkdown]`: Rewrites `link`, `image`, and `definition` URLs, removes depth-1 heading, and leaves code blocks unchanged.
- `[check-docs.mjs:skillNames]`: Every directory in `../../skills/` must appear in `pages` as `skills/${name}` and have `../../docs/site/skills/${name}.md` containing `skills/${name}/SKILL.md`.
- `[check-docs.mjs:pages]`: Every page in `pages` must have `../dist/${page}/index.html` (1 `<h1\b`, `type="text/markdown"`, existing `/_astro/` assets) and `../dist/${page}.md` (starts with `'# '`, no `'<nav'`).
- `[check-docs.mjs:redirects]`: Every redirect in `redirects` must have `../dist/${oldPath}/index.html` containing `content="0;url=/${target}"`.
- `[check-docs.mjs:full]`: `../dist/{llms.txt,llms-full.txt,llms-small.txt,pagefind/pagefind.js}` must exist and `llms-full.txt` must include `'egm-review-loop'` and `'Getting started'`.
- `[verify-analytics.mjs:route]`: `process.argv[3]` must be `'/'` or `'/guide'`, and `process.argv[2]` must be provided.
- `[verify-analytics.mjs:visit]`: Intercepts all requests so nothing reaches Google or another network host; asserts `errors.length === 0` across scenarios.
- `[verify-analytics.mjs:delayed]`: GA must not load and `dataLayer` must not contain `'config'` before consent completes, on pending consent, on `REJECTED` consent, or on cookie script failure.
- `[verify-analytics.mjs:config]`: Initial `ACCEPTED` config sets `page_location` without `private=secret` or `#private` (preserving `?utm_source=test`), `allow_google_signals: false`, and `allow_ad_personalization_signals: false`.
- `[verify-analytics.mjs:delayed]`: `REJECTED` consent sets `window['ga-disable-G-TEST'] = true` and blocks later measurements; regranting `ACCEPTED` resumes measurements without reloading `googletagmanager.com`; repeated `__finishConsent()` calls do not duplicate script tags or config commands.
- `[verify-analytics.mjs:race]`: Revoking consent before a held gtag response executes sets `window['ga-disable-G-TEST'] = true` and prevents queued measurements.
- `[verify-analytics.mjs:gated]`: Non-canonical hosts (`preview.example.com`, `localhost`) and builds without a measurement ID make 0 requests and leave `window.dataLayer === undefined`.

## Side Effects
- `[capture.mjs:server]`: Binds an HTTP server on `127.0.0.1:0`.
- `[capture.mjs:browser]`: Launches and closes headless Chrome via `puppeteer.launch`.
- `[capture.mjs:capture]`: Writes PNG screenshots to `site/public/og.png` and `site/screenshots/{hero-light,hero-dark,full-light,full-dark,mobile,mobile-dark}.png` and logs each output path to stdout.
- `[check-docs.mjs:originalFetch]`: Temporarily mutates `globalThis.fetch` during `githubStars` checks and restores it in `finally`.
- `[check-docs.mjs:pages]`: Reads files and directories from `../../skills/`, `../../docs/site/skills/`, and `../dist/` and logs pass summary to stdout.
- `[verify-analytics.mjs:enabled]`: Reads `../dist${route === '/' ? '' : route}/index.html` and `process.argv[2]`.
- `[verify-analytics.mjs:browser]`: Launches and closes Chrome via `puppeteer.launch`.
- `[verify-analytics.mjs:results]`: Prints JSON verification report to stdout via `console.log`.

## Verification
- Run: `npm test` (and `npm run check:docs` / `npm run test:browser` in `site/`)
