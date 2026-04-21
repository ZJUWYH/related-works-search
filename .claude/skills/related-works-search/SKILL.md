---
name: related-works-search
description: Given a natural-language query about recent research — whether it names a specific paper ("find papers related to arxiv:2509.24156"), a topic ("latest 10 papers on reinforcement learning"), or anything in between — find matching works from the open web and produce a bilingual (English + Chinese) markdown comparison table. Source-agnostic: whatever surfaces via the query is eligible (arXiv, OpenReview, ACL Anthology, bioRxiv, journal articles, research blog posts). Uses a two-agent pipeline (Opus for search, Sonnet for extraction + translation + markdown). Output is written to `results/<search-id>/related_works.md`.
---

# related-works-search

Two agents, one query, one bilingual table.

## Agents

| Agent | Model | What it does |
|---|---|---|
| `search-agent` | `claude-opus-4-7` | Reads the user's query, searches the web, picks *N* relevant recent works, fetches each one's raw author block and abstract. |
| `writer-agent` | `claude-sonnet-4-6` | Parses first author + org from the raw author blocks, paraphrases each abstract in English, translates to Chinese, writes the markdown file. |

The split exists to keep Opus focused on search judgment and Sonnet on deterministic text work. Opus doesn't parse strings; Sonnet doesn't call tools.

## Input

A single natural-language query string. Optional knobs: `time_window_days` (default 7), `n` (default 10), `chinese_variant` (default `simplified`).

Examples of valid queries:
- `"find the top 10 papers related to arxiv:2509.24156 published in the past week"`
- `"latest 10 papers on reinforcement learning"`
- `"recent work on sparse autoencoders for interpretability"`

## Search-id

```
<search-id> = <short-topic-slug>-<YYYYMMDDHHMM>
```

- **short-topic-slug** — 3–5 kebab-case tokens capturing what the query is about. Proposed by the search-agent. Lowercase ASCII.
- **YYYYMMDDHHMM** — `date +%Y%m%d%H%M` at runtime.

Examples: `reasoning-retrieval-lrm-202604201430`, `reinforcement-learning-recent-202604200905`.

## Flow

```bash
TIMESTAMP=$(date +%Y%m%d%H%M)

# 1. search-agent (Opus)
#    Input: {"query": "...", "time_window_days": 7, "n": 10, "today": "YYYY-MM-DD"}
#    Output: JSON with topic_summary_slug, nl_search_query, scope_notes, works[]
#    Each work has: url, source, source_id, title, pub_date, author_block_raw, abstract_raw

SLUG=$(jq -r '.topic_summary_slug' search_output.json)
SEARCH_ID="${SLUG}-${TIMESTAMP}"
mkdir -p "results/${SEARCH_ID}"
mv search_output.json "results/${SEARCH_ID}/"

# 2. writer-agent (Sonnet)
#    Input: the JSON + {"search_id": "...", "chinese_variant": "simplified", "user_query": "..."}
#    Output: markdown string → write to results/<search-id>/related_works.md

# 3. present the file
```

## Output

A markdown file with: the original user query, the refined NL search query used, scope notes, a bilingual results table (columns: `#`, Title + link, Source, First Author, Organization, Publication Date, Abstract EN, Abstract 中文), and a short summary paragraph.

See `results/reasoning-retrieval-lrm-202604201430/related_works.md` for a reference run.

## Notes

- Chinese abstracts are paraphrased translations, not official author-provided ones — the output file should say so in its scope notes.
- If a field can't be determined, render it as `unconfirmed` rather than guessed.
- Dates come from the runtime clock; don't hardcode year/month.
