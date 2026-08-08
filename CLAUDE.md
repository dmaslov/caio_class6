# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single-page, client-side-only tool (`index.html`) for enriching a CSV list
of company names with headquarters location, phone number, website, and a
validity flag, using the Anthropic API's `web_search` tool for grounding.
There is no backend, no build step, and no package manager — the whole app
is one HTML file with inline CSS and a plain (non-module) inline `<script>`.

The authoritative design reference is
`docs/superpowers/specs/company-enrichment-ui-design.md` — read it before
making UI or data-flow changes; it documents the *why* behind several
non-obvious choices (see Architecture below).

## Running / verifying changes

There is no server, build, lint, or test command in this repo — it's a
static file.

- **Run it**: open `index.html` directly in a browser (double-click, or
  `file://` URL). No server, no `npm install`.
- **Syntax-check the inline script** after editing it, since there's no
  bundler to catch errors:
  ```bash
  python3 -c "
  import re
  html = open('index.html').read()
  m = re.search(r'<script>(.*?)</script>', html, re.S)
  open('/tmp/_check.js','w').write(m.group(1))
  "
  node --check /tmp/_check.js
  ```
- **Exercise pure logic functions without a browser** (`parseCsv`,
  `buildCsv`, `sanitizeField`, `setProgress`, etc.): extract the function
  source from `index.html` with the same regex approach and call it under
  plain Node with any DOM dependencies stubbed. This is how CSV parsing and
  progress-bar math were verified during development — there's no headless
  browser or Playwright/Puppeteer available in this environment, so this
  extract-and-call pattern is the practical substitute for a real UI test.
- The API-calling path (`callClaude` / `enrichCompany`) requires a real
  Anthropic API key and cannot be exercised in this environment — any
  change there should be flagged as reasoned-from-docs rather than
  verified, unless someone runs it with a live key in an actual browser.

## Architecture

**Everything lives in one file, on purpose.** `type="module"` script
imports are blocked by Chrome/Edge under the `file://` protocol (a CORS
restriction on module fetches), which would force running a local static
server just to open the page. Inlining all HTML/CSS/JS in `index.html`
with a plain `<script>` tag sidesteps that entirely — this is a hard
constraint, not a style preference. Do not split the JS into `.mjs` files
or add `<script src="...">` without re-checking this.

**Data flow** (see the spec doc's "Data flow" section for the full
numbered version):

1. Company names come from either a dropped/browsed CSV (`parseCsv`) or
   the textarea (newline-split) — CSV takes precedence if both are filled.
2. The user supplies their own Anthropic API key directly in the page.
   It's kept only in memory for the tab's lifetime and sent only to
   `api.anthropic.com` — there is no proxy or server in between. Calls use
   the `anthropic-dangerous-direct-browser-access: true` header, which is
   Anthropic's documented opt-in for calling the API directly from browser
   JS (the "dangerous" naming is a deliberate warning that the key is
   visible in devtools' network panel — this is treated as an accepted
   tradeoff for a personal tool, not an oversight).
3. Companies are processed **sequentially**, one Anthropic Messages API
   call each, combining the `web_search` server-side tool (for grounding)
   with `output_config.format` (JSON-schema structured output), so each
   response is directly parseable — no free-text scraping. The web-search
   tool *type string* differs by model (`web_search_20260209` vs the older
   `web_search_20250305` for Haiku); see `webSearchToolFor()`.
4. Progress bar math intentionally includes an extra "step 0" so the bar
   visibly moves the instant Start is clicked, before the first (slow)
   API call returns — see `setProgress()` and the spec doc's step 6.
5. Output is assembled client-side as a semicolon-separated CSV string
   (`buildCsv()`) and downloaded via a `Blob` + temporary `<a download>`
   click — never written through any server.

**CSV field/value quirk**: the output header is
`company_name;location;phone_number;website;is_valid;validation_details`,
and any literal `;` inside a value is replaced with `-` before writing
(`sanitizeField()`) to keep columns aligned — this bug already bit an
earlier manual (non-UI) pass at this same enrichment task, so don't
remove that sanitization step.

`starter-companies.csv` and `enriched-companies.csv` in the repo root are
sample input/output data for this tool, not source code.
