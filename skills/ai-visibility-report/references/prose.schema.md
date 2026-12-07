# `<domain>_prose.json` — the only text you write

Every number comes from `aggregate.py`. This file carries words only. All keys optional,
but a section without its `insight` renders without a takeaway box.

```json
{
  "summary": {
    "narrative": "3-5 sentences: what was measured, the unbranded result, the branded contrast, the gap.",
    "insight": "One sentence: what it means and where the work is.",
    "previous": { "mention_share": 15, "citation_share": 5, "ai_visibility_score": 11 }
  },
  "by_llm":             { "insight": "Which model recognises/recommends/cites and why (read the answers)." },
  "by_prompt":          { "insight": "The invisible prompts are the target list; entity errors found." },
  "citation_landscape": { "insight": "Top cited domains, brand's own rank, stale domains still cited." },
  "fan_out":            { "insight": "Which searches recur across models, whether the brand ranks for any of them, the content gap they show." },
  "competitors":        { "insight": "Who holds share of voice and on which topic cluster." },
  "search_volume": {
    "rows": [ { "keyword": "topic phrasing", "ai_search_volume": 0 } ],
    "insight": "Explain zeros (threshold) and give head-term demand from _search_volume.json 'head'."
  },
  "opportunities": { "actions": [
    { "title": "Imperative, specific",
      "why": "Cites a number from THIS run",
      "actions": "1) ...  2) ...  3) ...",
      "effort": "Low (1 week) | Medium (2-6 weeks) | High (quarter)",
      "impact": "High/Medium/Low: one clause why",
      "priority": "High | Medium | Low" } ] }
}
```

`previous` only on a re-measure (from the prior month's data JSON `sections.summary`).
Dataset-mode competitors (`competitor_live_probing: false`) also need `competitors.rows`,
`.by_model` and `"live_basis": false` here; the default live mode does not.
