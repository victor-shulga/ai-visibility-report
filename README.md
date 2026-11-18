# ai-visibility-report

A **Claude Code skill** that measures how often a brand is named and cited inside
ChatGPT, Gemini, Claude and Perplexity answers, and turns it into a white-label PDF
(12-14 pages) an agency can hand to a client.

You give it a brand, 3-5 competitors and 4-8 buyer topics. It writes 4 prompts per topic,
asks every prompt to all four assistants with live web search through the DataForSEO AI
Optimization API, and computes every number with a script, never in the model's head. The
headline counts unbranded prompts only, because a branded question echoes the name back.

A live dashboard with Google and AI on one page instead of a PDF: the
[seo-llm-dashboard](https://github.com/victor-shulga/seo-llm-dashboard) skill runs the same measurement
itself, no need to install both.

## What you get

→ a PDF: AI Visibility Score, mention share and citation share (kept separate), results
per model and per prompt, the list of prompts where the brand is invisible
→ a citation map: which domains and pages the assistants cite for your topics
→ competitor share of voice, overall and per model
→ AI search demand for the head terms behind your topics
→ 3-6 GEO actions, each tied to a number from this run
→ a monthly re-measure on the same prompts and pinned models, with the change against
last month

## Install

```bash
npx skills add victor-shulga/ai-visibility-report
```

Set your DataForSEO API credentials (see the table below), then in Claude: "AI visibility
report for example.com", "GEO report for our client", "how does ChatGPT see our brand".
Claude shows the call count and cost and waits for your yes before spending anything.

Run folders go to `./ai-visibility/runs/<domain>/` in the current directory, or to
`$AVR_RUNS_DIR/<domain>/` if you set it. The PDF stays on your machine.

## Requirements & integrations

| Integration | Used for | Required? | Auth / setup |
|---|---|---|---|
| Claude Code | running the skill, writing prompts, judging prominence, writing the prose | yes | claude.com/claude-code |
| DataForSEO API (AI Optimization) | live answers from ChatGPT, Gemini, Claude, Perplexity; model list; AI search volume | yes | API login + password from your DataForSEO account. Set `DATAFORSEO_LOGIN` and `DATAFORSEO_PASSWORD` env vars (or `DATAFORSEO_API_KEY` = base64 of `login:password`, or `DATAFORSEO_ENV` = path to a .env file with them, or a token in `~/.config/dataforseo/key`, chmod 600). Pay-as-you-go: about 3.6-4 US cents per answer, so 64 answers (4 topics) cost about 2.30 USD and 96 answers about 4 USD. Only the `collect` and `volume` steps spend money. |
| python3 + curl | the scripts in `scripts/` (standard library + curl) | yes | preinstalled on macOS / most Linux |
| reportlab, pymupdf | building the PDF, checking it for empty pages | yes | installed on the fly by `uv` if present (`uv run --with ...`), otherwise `pip install reportlab pymupdf` |
| DejaVu Sans fonts | Unicode text in the PDF | bundled | in `scripts/fonts/`, see `LICENSE-DejaVu.txt` |
| Your own font / logo | white-label branding | optional | `white_label.font_path` / `logo_path` in the run config |

White-label: agency name, report title, footer, colours, logo and font all come from the
`white_label` block of the run config (`references/config.example.json`). With nothing set
the report uses neutral colours and no agency name.

Part of the GTM-system methodology by [Victor Shulga](https://victorshulga.com) (Fractional CRO).
Every skill in the stack: [CATALOG.md](https://github.com/victor-shulga/max/blob/main/CATALOG.md).

## License

MIT © Victor Shulga. The bundled DejaVu fonts keep their own free license
(`skills/ai-visibility-report/scripts/fonts/LICENSE-DejaVu.txt`).
