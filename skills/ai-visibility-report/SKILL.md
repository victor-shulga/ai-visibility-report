---
name: ai-visibility-report
description: >-
  Generates a client-ready AI Visibility & GEO report (PDF, 12-14 pages) showing how
  often a brand is named and cited inside ChatGPT, Gemini, Claude and Perplexity answers,
  per topic, per model, versus competitors, with a citation map and prioritised GEO
  actions. Runs live DataForSEO AI Optimization calls over REST (no DataForSEO MCP
  needed), costs about 3.6 US cents per answer (a 4-topic run of 64 answers is about
  2.30 USD). White-label: the PDF carries your agency name, colours, logo and footer from
  the config. Use when the user says "AI visibility report", "GEO report", "how do
  ChatGPT / AI assistants see our brand", "visibility in ChatGPT for [client]", "generate
  AI visibility for [domain]", or runs AI-search work for a client and needs a baseline
  or a monthly re-measure. NOT classic SEO rank tracking (use a Search Console or
  rank-tracker tool for that).
---

# AI Visibility Report

Measures a brand inside AI-assistant answers and turns it into a PDF an agency client can
read: mention share and citation share (always separate), by model, by prompt, the domains
the assistants cite, competitor share of voice, AI search demand, and 3-6 GEO actions tied
to specific findings.

Built on DataForSEO's "ai-visibility-report" template. The PDF skeleton and every number
are deterministic: `scripts/aggregate.py` computes, `scripts/build_report.py` lays out. You
write only the config, the prominence judgments and the prose.

Talk to the user in their language. Write the report prose in the market's language
(English for US/UK clients).

**Paths.** `<skill-dir>` below is the folder this SKILL.md lives in (for example
`~/.claude/skills/ai-visibility-report` or `.claude/skills/ai-visibility-report` inside a
project). Run folders live under `$AVR_RUNS_DIR` if the user set it, otherwise under
`./ai-visibility/runs/` relative to the current working directory.

## Hard rules

- **Money is spent only in `collect` and `volume`.** Show the call count and cost before
  `collect` and wait for a yes. Nothing else costs anything.
- **Never invent data.** A failed cell is `not_measured` and leaves the denominator; it is
  never "Absent". A 0 from the volume endpoint is reported as 0 with the reason.
- **The report is confidential.** Client names, competitors and findings go to the user as
  a local file. Never publish it to a public URL (hosted page, public link, shared drive
  with link access) unless the user explicitly asks.
- **Brand the report as the user's agency, from config.** Agency name, footer, colours and
  logo come from `white_label`; never hardcode a brand in the prose or the layout.
- **Headline = unbranded prompts only.** A branded prompt echoes the name back, so its
  "mention" is trivial. The aggregator already does this; don't quote branded mentions as
  visibility in the prose.

## Step 1: Collect the inputs in ONE message

Ask only for what's missing, all at once (not the template's one-question-per-turn interview):

1. Brand name and root domain.
2. 3-5 competitors (name + domain). If the user has none, propose 5 from a quick look at
   who the assistants already name for the category, and let them cut.
3. 4-8 topics, phrased the way a buyer would ask.
4. Market: country + language. Default to United States / English if not stated.
5. White-label, only if not already known: agency name, primary and accent colour, optional
   logo path. If the report is prepared for a client, use the client's colours (primary =
   dark ink, accent = brand colour) and a footer like
   "Prepared by <Agency> for <Client>  •  Confidential".

Defaults the user doesn't need to be asked about: 4 prompts per topic, all four LLM types,
bundled DejaVu font, neutral colours (`#1F2937` / `#2563EB`) when no brand colours are given.

## Step 2: Write the config

Create the run folder `<runs>/<domain>/` (see **Paths**) and write `<domain>_config.json`
following `references/config.example.json`. Fields that matter:

- `brand_pattern` / competitor `pattern`: case-insensitive regex for the name and its
  obvious variants (transliterations, with and without space). Word boundaries on short names.
- `period_slug` (`2026-09`) names the files; `period_current` (`September 2026`) is the label.
- `country_iso` (`US`) steers web search for ChatGPT, Claude, Perplexity (Gemini takes none).
- `track_a_platform`: `chat_gpt` only for United States / English, otherwise `google`.
- `llm_model_overrides`: leave `{}` unless the user wants models pinned for a re-measure.
- `white_label`: `agency_name`, `report_title`, `footer_text`, `logo_path`, `primary_color`,
  `accent_color`, optional `font_path` / `font_name` (+ bold / italic) for a custom TTF.

**Prompts.** Exactly `prompts_per_keyword` per topic, types in this order: Informational,
Comparative, Recommendation, Branded (k=3 drops Branded, k=2 keeps Comparative +
Recommendation, k=1 Comparative). Natural questions a buyer types, geo-qualified where it
reads naturally ("in the US"), in the market language. At most one branded prompt per
topic. IDs `p1..pN` in order.

**Re-measure.** If `<domain>_ai_visibility_*.json` from an earlier month exists in the run
folder, copy its `sections.summary` mention/citation/score into `prose.summary.previous` and
keep the same prompts and, if possible, the same models (`llm_model_overrides` from the old
config's `llms_covered`). Changed models = say so in the narrative.
`avr.py remeasure <config>` does all of this in the same run folder: archives last month's
config / prose / prominence / raw under its slug, pins the models, rolls the period, seeds
`previous`. Idempotent, so it is safe to run from a monthly scheduler.

`country_iso` may be a per-model dict (`{"chat_gpt": "UA", "claude": null}`): Claude
rejects some countries (UA returns 40501) that ChatGPT and Perplexity accept, and Gemini
takes none. Multilingual markets can mix prompt languages; add a `lang` field per prompt
for your own bookkeeping.

## Step 3: Confirm the cost, then collect

Calls = prompts × 4. Typical price is about 4 US cents per answer: 2.31 USD for 64 and
3.99 USD for 96 answers in real runs (Opus- and Pro-tier models cost more than Sonar).
Show: brand, market, topics, prompts, calls, estimated $; wait for yes.

```bash
python3 <skill-dir>/scripts/avr.py collect <run>/<domain>_config.json
```

Run it in the background. It picks the models (deterministic rule, written back into the
config), fans out 6 at a time, writes `raw/<prompt>__<llm>.json` and the checkpoint
`<domain>_ai_visibility_<slug>_cells.json` after every answer. If it dies, re-run the same
command: measured cells are skipped.

In parallel, AI search demand:

```bash
python3 <skill-dir>/scripts/avr.py volume <config> "head term 1,head term 2"
```

Long-tail topic phrasings almost always come back 0 (below the dataset threshold). Pass 4-6
short head terms behind the topics as the second argument so the prose can show real demand.

## Step 4: Judge prominence

```bash
python3 <skill-dir>/scripts/avr.py review <config>
```

Read every printed answer and write `<run>/prominence.json` as
`{"p4": {"chat_gpt": "Shortlist", "claude": "Passing mention", ...}, ...}` covering every
cell where the brand is named:

- **Named first**: the brand is the lead or sole recommendation ("a strong choice").
- **Shortlist**: recommended with conditions or among several options ("probably yes, verify").
- **Passing mention**: named or described but not recommended; also every purely
  descriptive answer ("What do you know about X").

While reading, note what the assistants get wrong about the brand (outdated company name,
wrong role, missing proof). These are usually the highest-value findings of the whole report.

## Step 5: Draft numbers, then write the prose

Run `finalize` once with an empty prose file (`{}` in `<domain>_prose.json`) to get the
computed numbers in `<domain>_ai_visibility_<slug>.json`. Read `sections` and write
`<domain>_prose.json` (schema: `references/prose.schema.md`):

- `summary.narrative` + `.insight`, and one `insight` per section, each built on the
  computed numbers, never on your own arithmetic.
- `search_volume.rows` = the `topics` array from `_search_volume.json`; mention the head
  terms in its insight.
- `opportunities.actions`: 3-6 items, each with `why` citing a specific number from this
  run (invisible prompts, a cited third-party domain, a competitor's share, an entity error).
  GEO moves: fix the entity, earn placement on the lists and directories the models cite,
  third-party proof, pages that answer the invisible prompts. No recycled SEO checklists.
- `fan_out.insight` (section «What AI Searches Before Answering», since 07.12.2026): the
  searches ChatGPT, Claude and Gemini ran before answering, captured free from the same
  live calls (`fan_out_queries`; Perplexity does not expose them). Say which searches recur
  across models, whether the brand ranks for them, and which `site:` domains the model
  opened directly (`sites_checked`: its working shortlist). At least one opportunity should
  turn the recurring searches into pages or placements. Runs collected before 07.12.2026
  show the section as «no data» with the reason; the next `collect` fills it.

Near-zero visibility is a normal result. The story is "here is exactly where you are
invisible and how to get in", and the PDF renders the invisibility call-out on its own.

## Step 6: Build and check

```bash
python3 <skill-dir>/scripts/avr.py finalize <config>
```

It applies the prominence, runs the aggregator and the PDF builder (reportlab, through `uv`
when installed, otherwise the current Python), and prints the page count plus any
near-empty page. Page order: cover → results dashboard (Summary) on page 2 → analysis
sections → Scope & Prompt Set as an appendix → glossary. Do not move the prompt tables back
in front of the results. Then look at the pages yourself: render them with pymupdf to PNG
(`uv run --with pymupdf`, or `pip install pymupdf`), stitch 4 per image, read them. Fix and
re-run before delivering; a report with a blank or broken page does not ship.

## Step 7: Deliver

Hand the user the PDF as a file (its local path, or attach it if the client supports file
delivery). Give them, in their language: the score and the unbranded mention/citation
shares, invisible prompts count, top competitor by share of voice, the 2-3 findings that
matter most, and the cost of the run. Say plainly that it is a point-in-time snapshot: the
same prompt asked again gives a different answer, so single-cell movements are noise.

## Page-level citations (optional, about 0.10 USD per platform)

Which exact pages the assistants cite, the client's versus a competitor's, from DataForSEO's LLM Mentions
dataset (a passive database, not the live answers of this run). Add up to 10 of
`{"key": "label", "url": "https://...", "subpaths": true}` under `"pages"` in the config (`subpaths` = the
whole section, e.g. `/blog/`), then `python3 <skill-dir>/scripts/avr.py pages <config.json>` prints the cost
and `--yes` spends it. Google AI Overviews always; ChatGPT only for United States / English (the dataset has
nothing else). Writes `_page_mentions.json`: per platform, per page `mentions` (times cited as a source),
`ai_search_volume` of the questions where it was cited, and the domains cited next to it. A failed platform is
`not_measured`, never 0. Good pairs: the client's service or case page vs the competitor page that wins the
same prompt (see the citation landscape). Quote these numbers in the `citations` or `opportunities` prose as
dataset estimates, kept apart from the live-answer shares.

## Known traps (all hit on real runs)

| Trap | What happened | Where it's handled |
|---|---|---|
| urllib in threads on macOS | whole run hangs | `dfs.py` uses curl subprocesses |
| Model version sort | `gpt-5` ranked above `gpt-5.6` (shorter list sorts first) | versions padded in `pick_model` |
| Reasoning glued to answer | a model "thought about" a vendor it never told the user | only `type == "message"` sections are kept |
| Names inside URLs | a competitor's name in the slug of a link to another firm was credited to that competitor | `dfs.visible()` strips link targets before matching |
| Gemini sources | `vertexaisearch` redirect URLs, not the real site | `dfs.resolve()` follows them |
| Subdomains | `uk.example.com` and `www.example.com` counted as two sites | `dfs.domain()` reduces to the registrable domain (`.co.uk`, `.com.ua` aware) |
| Score exactly 0 | reportlab arc of 0° divided by zero, PDF build crashed | guarded in `build_report.py` |
| Blank page | a section's trailing spacer spilled onto a new page before the next PageBreak | spacers before breaks are dropped in `build_report.py` |
| AI search volume 0 | long-tail phrasings are under the threshold | pass head terms to `volume` |
| Domains starting with "w" | `lstrip("www.")` stripped every leading "w" of a domain | `_nowww()` in `aggregate.py` |
| Wrong competitor set | the 5 tracked firms were not who the models named per topic | before `finalize`, count who is actually named per topic and say so in the competitors insight |
| Brand still known by an old name | most branded answers used the company's previous name | read every branded answer in `review`; an entity error is a top finding |

## Files

| File | Role |
|---|---|
| `scripts/avr.py` | the CLI: collect, volume, review, finalize, remeasure, pages |
| `scripts/dfs.py` | DataForSEO transport, answer parsing, domain and visible-text helpers |
| `scripts/aggregate.py` | checkpoint + config + prose -> data JSON (all numbers) |
| `scripts/build_report.py` | data JSON -> PDF (fixed skeleton; white-label from config) |
| `scripts/fonts/` | DejaVu Sans (Unicode fallback font) + its license |
| `references/config.example.json` | config template |
| `references/prose.schema.md` | what goes into `<domain>_prose.json` |
| `references/endpoints.md` | DataForSEO endpoint reference from the original template |

**Credentials** (first hit wins, never printed): `DATAFORSEO_LOGIN` + `DATAFORSEO_PASSWORD`
env vars, or `DATAFORSEO_API_KEY` (base64 of `login:password`), or `DATAFORSEO_ENV` pointing
at a .env file with either, or a bare token in `~/.config/dataforseo/key` (chmod 600). Only
`collect` and `volume` need them.
