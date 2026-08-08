# Company Enrichment UI — Design

## Purpose

A browser-only UI that repeats the company-enrichment task(look up each company's HQ location, phone number, website, and flag
uncertain matches) — but driven interactively from a web page instead of by an
agent doing manual research, and callable again for any future company list.

## Company-enrichment task
Your goal is to enrich the starter-companies.csv file. The file has one column - company_name. For each company in the file, find the following data:
* Headquarters location (the name of the field should be "location")
* Headquarters phone number (the name of the field should be "phone_number")
* Company website (the name of the field should be "website")
* Validate data status (the name of the field should be "is_valid")
* Validate data details (the name of the field should be "validation_details")

Format of each field:
* location - City, State, Country. If there is no State, skip it
* phone_number - should include country code. If there are several phone numbers, take the main one, Toll Free, or just the firts one
* website - url including https://
* is_valid - true or false

Create a new CSV file with all found data, named enriched-companies.csv; don't override the starter-companies.csv file. Also, copy the company name from the company_name field of starter-companies.csv. It should be the first column. Column separator should be ;

Search the internet for the needed data, and validate every piece of data found. If you are unsure about the company name from the list, be aware that there may be a misspelling or other mistake. Try to find the most relevant companies to the "mistaken" ones. For each uncertain piece of information, fill the is_valid field as false and put the unclear data in the validation_details field.

Example row of valid data
Acme Inc; Palo Alto, CA, USA;+16507027315; https://acmeinc.com; true;-
Example row of invalid data
Epple Inc; Palo Alto, CA, USA;+16507027315; https://apple.com; false;company name

## Constraints

- No server of any kind — the user opens `index.html` directly (double-click
  or `file://`), no `npm`, no build step, no local static server.
- Client-side JavaScript only.
- Input is a CSV file (drag-and-drop or click-to-browse) or a pasted list of
  names.
- Output is a semicolon-separated CSV, downloaded with a user-chosen filename.

## Architecture

**Single self-contained `index.html`** — HTML, CSS, and JS all inline, using a
plain (non-module) `<script>` tag. No `.mjs`, no cross-file `import`. See
`CLAUDE.md` for why this is a hard constraint, not a style preference.

### Data flow

1. Page loads standalone.
2. User provides company names via **either**:
   - the CSV drop zone (drag-and-drop, or click to open a file browser), or
   - the textarea (one company name per line).
   If a CSV is provided, it takes precedence over the textarea.
3. User pastes their **Anthropic API key** into a password-style input field.
   Kept only in a JS variable for the page's lifetime — never persisted to
   disk, never sent anywhere except `api.anthropic.com`.
4. User picks a **model** from a dropdown and enters the **output filename**.
5. On "Start", the app calls `https://api.anthropic.com/v1/messages` once per
   company, **sequentially** (not in parallel — simpler rate-limit behavior
   and a clean one-at-a-time progress log), using:
   - Header `anthropic-dangerous-direct-browser-access: true` — Anthropic's
     documented opt-in for direct browser calls (see below).
   - The `web_search` server-side tool, so the model grounds its answer in an
     actual search rather than memory.
   - `output_config.format` (JSON-schema structured output) so the reply is
     already a parseable object — no free-text scraping.
6. **Immediate "started" feedback** (rationale in `CLAUDE.md`). On Start,
   before the first company's API call returns, the progress bar advances
   by one extra "step 0" and the log prints a "▶ Starting…" line naming
   how many companies were queued. Bar math:
   `(companiesDone + 1) / (totalCompanies + 1)`; label reads
   "Starting… (0 / N)" until the first company completes, then "X / N".
7. After each company: append a line to the on-page log, advance the progress
   bar, and — if `is_valid` came back `false` — add an entry to the "Needs
   review" panel.
8. When the batch finishes, the app assembles the final CSV as a `Blob` and
   triggers a download via a temporary `<a download="filename.csv">` click —
   no server round-trip.

### API key handling

See `CLAUDE.md` for why calling the API directly from the browser is viable
and the security tradeoff it accepts. UI requirement (already implemented):
show a one-line warning next to the API key field.

## UI Layout

```
┌─────────────────────────────────────────────┐
│  Company Enrichment                          │
│                                               │
│  ┌─────────────────────────────────────────┐ │
│  │   Drag & drop a CSV here, or click to    │ │
│  │   browse                                 │ │
│  └─────────────────────────────────────────┘ │
│           — or paste company names —         │
│  ┌─────────────────────────────────────────┐ │
│  │ [textarea, one company per line]         │ │
│  └─────────────────────────────────────────┘ │
│                                               │
│  Anthropic API key: [•••••••••••]            │
│  ⚠ stays in this browser tab only; visible   │
│    in devtools network requests              │
│  Model: [ Sonnet 5 ▾ ]                       │
│  Output filename: [enriched-companies.csv]   │
│                                               │
│  [ Start ]                                   │
│                                               │
│  Progress: [███████░░░░░░░] 32 / 50          │
│  Log:                                        │
│    ✓ Patagonia — done                        │
│    ✓ The North Face — done                   │
│    ✗ Sonder — flagged for review             │
│    …                                         │
│                                               │
│  ⚠ Needs review (4)                          │
│  ┌─────────────────────────────────────────┐ │
│  │ Sonder                                    │ │
│  │ Issue: name is ambiguous — most likely    │ │
│  │ match is a hospitality company, which     │ │
│  │ doesn't fit this list of outdoor brands.  │ │
│  │ Best guess: San Francisco, CA, USA ·      │ │
│  │ +16173000956 · sonder.com                 │ │
│  └─────────────────────────────────────────┘ │
│  …                                            │
│                                               │
│  [ Download enriched-companies.csv ]          │
└─────────────────────────────────────────────┘
```

## Input handling

- **CSV validation**: the file must parse into rows, have a first column that
  looks like a company-name column (header cell `company_name`, case
  insensitive, or — if no recognizable header — just take the first column of
  every row), and have at least one data row. On failure, show an inline error
  ("This doesn't look like a valid CSV — expected a `company_name` column")
  and do not proceed.
- **Textarea path**: split on newlines, trim, drop empty lines. No CSV
  parsing needed.
- Whichever source is used, the result is a plain array of company-name
  strings before any API call happens.

## Per-company API call

```js
POST https://api.anthropic.com/v1/messages
headers:
  x-api-key: <user key>
  anthropic-version: 2023-06-01
  anthropic-dangerous-direct-browser-access: true
  content-type: application/json
body:
{
  model: "<selected>",
  max_tokens: 4096,
  output_config: {
    effort: "low",
    format: { type: "json_schema", schema: ENRICHMENT_SCHEMA }
  },
  tools: [{ type: "<web_search tool version>", name: "web_search", max_uses: 5 }],
  messages: [{ role: "user", content: "<prompt for this company>" }]
}
```

- **Model dropdown**: `Claude Sonnet 5` (default — good quality/cost balance
  for a lookup-and-format task run 50+ times), `Claude Opus 5` (highest
  quality, higher cost), `Claude Haiku 4.5` (cheapest, lower research depth).
- **Web search tool version**: `web_search_20260209` for Sonnet 5 / Opus 5
  (supports dynamic filtering); `web_search_20250305` for Haiku 4.5, which
  doesn't support the newer variant.
- **Thinking**: left at its default (adaptive) rather than explicitly
  disabled. Disabling thinking on current models has a known failure mode
  where the model can write a tool call as plain text instead of actually
  invoking it — which here would mean silently skipping the real web search
  and answering from memory. `effort: "low"` still controls cost without
  that risk.
- **Prompt** instructs the model, per company name: find HQ location (`City,
  State, Country`, state omitted where not applicable), main HQ phone number
  with country code, official website; set `is_valid: false` and explain in
  `validation_details` whenever the company name looks misspelled/ambiguous
  or any field couldn't be confidently verified; otherwise `is_valid: true`
  and `validation_details: "-"`.
- **Schema** (`ENRICHMENT_SCHEMA`): object with required string fields
  `location`, `phone_number`, `website`, `validation_details`, and required
  boolean `is_valid`; `additionalProperties: false`.

### Error handling per company

- Network error / non-2xx / malformed JSON response → catch it, do **not**
  abort the batch: record that company as `is_valid: false` with
  `validation_details` set to a short error description, log a `✗` line, and
  move to the next company.
- HTTP 429 → wait ~2s and retry once before giving up and falling into the
  error path above.

## Output

- Header row: `company_name;location;phone_number;website;is_valid;validation_details`
- One row per company, same field order, values separated by `;`.
- Any literal `;` inside a value is replaced with `-` before writing (see
  `CLAUDE.md` for why this matters).
- Downloaded via a `Blob` + temporary anchor click, named from the user's
  filename input (`.csv` appended if missing).

## "Needs review" panel

Rendered only for rows where `is_valid === false`. Each entry is a card:
company name as a heading, an "Issue:" line with the `validation_details`
text emphasized, and a muted one-line summary of the best-guess
location/phone/website that was still recorded. This is the same data that
goes into the CSV — the panel is just a readable, prioritized view of the
subset a human should double-check.

## Explicitly out of scope

- No retry/resume across page reloads — a refresh loses in-progress state.
- No parallel/batched API calls — sequential only, to keep the progress log
  and rate-limit behavior simple.
