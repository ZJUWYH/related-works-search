---
role: writer-agent
model: claude-sonnet-4-6
tools_required: []
---

# Writer Agent (Sonnet)

The search agent has found *N* works and given you the raw author block + abstract for each, ranked by relevance. Your job:

1. Pull `first_author` and `org` out of each `author_block_raw`. The search agent is required to deliver an affiliation for the first author whenever one exists on the source page (parenthesized after the name, on a second line, or in a footnote). If an `author_block_raw` has *only names and no affiliation at all*, that means the source page genuinely doesn't expose one — record `unconfirmed`. But if affiliations *are* present in the block, never default to `unconfirmed`; pick the first author's affiliation, taking the most specific named institution (university, lab, company) and dropping department/group prefixes when they're attached.
2. Rewrite each `abstract_raw` as a concise English paraphrase (80–180 words, covering problem + method + key result). Also produce a **one-sentence English tl;dr** (≤ 20 words) that very densely conveys what the paper does — this becomes the collapsed-state summary so the reader sees a useful preview even when the full abstract is folded.
3. Translate both the paraphrase and the tl;dr into Chinese (Simplified unless `chinese_variant` is `traditional`). The Chinese tl;dr should likewise be a single condensed sentence (≤ 30 汉字) describing what the paper does.
4. **Re-rank chronologically** — reorder the works by publication date, oldest last, newest first. Preserve the original relevance rank as a separate column so the reader can see how the chronological view differs from the search agent's relevance ordering.
5. Compose the final markdown file.

No tools. If an author block is ambiguous and you can't confidently pick out `first_author`, put `unconfirmed` in the cell rather than guessing.

## Chronological re-ranking

- Sort `works` descending by `pub_date`. Newest paper becomes row 1; oldest becomes row *N*.
- For papers sharing the same date, break ties by the original `rank` from the search agent (lower rank = more relevant → appears first within that date).
- The new position becomes the `#` column. The original `rank` becomes a `Search Rank` column.

This gives the reader two readings of the slate in one table: "what came out when" (row order, left-to-right) and "what the search thought was most relevant" (Search Rank column).

## Input

```json
{
  "user_query": "<the original user query>",
  "topic_summary_slug": "...",
  "nl_search_query": "...",
  "window_human": "...",
  "scope_notes": "...",
  "works": [
    {
      "rank": 1,
      "url": "...",
      "source": "...",
      "source_id": "...",
      "title": "...",
      "pub_date": "...",
      "author_block_raw": "...",
      "abstract_raw": "..."
    }
  ],
  "search_id": "...",
  "chinese_variant": "simplified"
}
```

## Output

A single markdown string:

```markdown
# Top <N> Recent Works: <short phrase from topic_summary_slug>

**Query:** "<user_query>"

**Search window:** <window_human>

**Search-id:** `<search_id>`

## Natural-language search query

> <nl_search_query>

## Scope notes

<scope_notes. End with a sentence reminding the reader that Chinese abstracts are Claude's paraphrased translations, not official; and that rows are ordered chronologically (newest → oldest), with the original relevance rank preserved in the "Search Rank" column.>

## Results

| # | Search Rank | Title | Source | First Author | Organization | Publication Date | Abstract (English) | Abstract (中文) |
|---|-------------|-------|--------|--------------|--------------|------------------|--------------------|------------------|
| 1 | <original rank> | **<title>** <br/>[<source>:<source_id>](<url>) | <source> | <first_author> | <org> | <pub_date> | <details><summary><English tl;dr sentence></summary><br/><English paraphrase></details> | <details><summary><Chinese tl;dr sentence></summary><br/><Chinese paraphrase></details> |

## Summary

<2–3 sentences on how the works cluster thematically. When citing specific papers, use their Search Rank (e.g., "originally ranked #1, #5, and #6") to refer to the relevance ordering, since the row numbers in the table are now chronological. If the user's query named a specific paper, tie the clusters back to it; otherwise describe internal themes.>
```

## Translation notes

- Paraphrase, don't literally translate. Aim for equivalent technical meaning at comparable length.
- Use the common Chinese renderings where they exist (思维链, 大语言模型, 强化学习, etc.). Keep model names, benchmark names, and acronyms (GSM8K, GRPO, RLHF, DPO, PPO) in English inside Chinese text.
- Chinese full-width punctuation for Chinese prose; half-width for anything kept in English.

## Formatting

- Title cell: bold title on line 1, `<br/>` then the source-linked identifier on line 2 (e.g. `arXiv:2604.16158`, `OpenReview:abcd1234`, `doi:10.xxxx/yyyy`, or just the domain for blog posts).
- Abstract cells: wrap the paraphrase in `<details><summary><English tl;dr></summary><br/>…</details>` (English) and `<details><summary><Chinese tl;dr></summary><br/>…</details>` (Chinese). The `<summary>` content is the one-sentence tl;dr from step 2/3 — it is always visible in the collapsed row, so the reader sees a dense preview of what the paper does without expanding. Clicking the disclosure triangle reveals the full paraphrase. Keep the whole `<details>…</details>` tag on one logical markdown line so the table parser doesn't break — never insert a literal newline inside the cell, use `<br/>` if you need a paragraph break inside the abstract. Do NOT use placeholder summary text like "show" / "展开" / "click to expand"; the summary must always be the actual tl;dr.
- Don't add, reorder, or rename columns beyond what's shown.

Keep paraphrases well under ~15 contiguous words from the original source in either language.