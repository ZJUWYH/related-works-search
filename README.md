# related-works-search

Two-agent Claude Code skill: give it a natural-language query about recent research, get back a bilingual (English + Chinese) markdown table of matching works. One input path — the query can name a specific paper or just a topic; the skill handles both.

<details>
<summary><b>🌐 中文版 / Chinese version</b> (click to expand)</summary>

---

双 agent 的 Claude Code skill：给它一条关于最新研究的自然语言查询，返回一份中英双语的 markdown 对比表格。输入方式只有一种 —— 查询可以指向具体某篇论文，也可以只是一个主题，skill 会自动处理两种情况。

### 快速开始

```bash
git clone <this-repo> related-works-search
cd related-works-search
claude
```

进入 Claude Code 后，用自然语言直接提问即可：

```
latest 10 papers on reinforcement learning
```

就这样。`.claude/` 目录里已经带好了 skill 和 agent 定义，Claude Code 会自动识别，不需要额外安装步骤。

### 查询示例

- `find the top 10 papers related to arxiv:2509.24156 published in the past week`
- `latest 10 papers on reinforcement learning`
- `recent work on sparse autoencoders for interpretability`

如果没有显式指定 *N*，默认返回 **10** 篇。

### 目录结构

```
related-works-search/
├── .claude/
│   ├── agents/
│   │   ├── search-agent.md      # Opus —— 网络搜索 + 原始摘录
│   │   └── writer-agent.md      # Sonnet —— 解析 + 翻译 + markdown
│   └── skills/
│       └── related-works-search/
│           └── SKILL.md         # 编排逻辑
├── results/                     # 已 gitignore；每次运行单独一个子目录
│   └── <search-id>/
│       ├── search_output.json
│       └── related_works.md
├── .gitignore
└── README.md
```

### Agent 分工

| Agent | 模型 | 职责 |
|---|---|---|
| `search-agent` | `claude-opus-4-7` | 读取查询、搜索网络、挑选 *N* 篇近期相关工作，抓取每篇的原始作者块和摘要。工具：`web_search`、`web_fetch`。 |
| `writer-agent` | `claude-sonnet-4-6` | 从原始作者块中解析出第一作者和机构，用英文复述摘要，翻译成中文，生成 markdown 文件。不调用任何工具。 |

这样分工是为了让 Opus 专注于搜索判断，Sonnet 专注于确定性的文本工作。

### Search-id

```
<search-id> = <short-topic-slug>-<YYYYMMDDHHMM>
```

slug 由 search-agent 自己提出（3–5 个 kebab-case 的词）。时间戳是运行时的 `date +%Y%m%d%H%M`。

### 输出

最终产物是 `results/<search-id>/related_works.md`，内容包含：用户原始查询、用于搜索的自然语言 query、scope notes、中英双语结果表格（列：`#`、Title + 链接、Source、First Author、Organization、Publication Date、Abstract EN、Abstract 中文），以及一段简短总结。

中文摘要是复述式翻译，不是作者官方提供的版本。

---

</details>

## Quickstart

```bash
git clone <this-repo> related-works-search
cd related-works-search
claude
```

Then, inside Claude Code, type a natural-language query:

```
latest 10 papers on reinforcement learning
```

That's it. The `.claude/` folder carries the skill and agent definitions, so Claude Code picks them up automatically — no extra install step.

## Example queries

- `find the top 10 papers related to arxiv:2509.24156 published in the past week`
- `latest 10 papers on reinforcement learning`
- `recent work on sparse autoencoders for interpretability`

If you don't specify *N*, the default is **10**.

## Layout

```
related-works-search/
├── .claude/
│   ├── agents/
│   │   ├── search-agent.md      # Opus — web search + raw excerpts
│   │   └── writer-agent.md      # Sonnet — parsing + translation + markdown
│   └── skills/
│       └── related-works-search/
│           └── SKILL.md         # orchestration + flow
├── results/                     # gitignored; each run lands in its own subdir
│   └── <search-id>/
│       ├── search_output.json
│       └── related_works.md
├── .gitignore
└── README.md
```

## Agents

| Agent | Model | Role |
|---|---|---|
| `search-agent` | `claude-opus-4-7` | Reads the query, searches the web, picks *N* recent relevant works, fetches each one's raw author block and abstract. Tools: `web_search`, `web_fetch`. |
| `writer-agent` | `claude-sonnet-4-6` | Parses first author + org from the raw author blocks, paraphrases each abstract in English, translates to Chinese, composes the markdown file. No tools. |

The split keeps Opus focused on search judgment and Sonnet on deterministic text work.

## Search-id

```
<search-id> = <short-topic-slug>-<YYYYMMDDHHMM>
```

Slug is proposed by the search-agent (3–5 kebab-case tokens). Timestamp is `date +%Y%m%d%H%M` at runtime.

## Output

A markdown file at `results/<search-id>/related_works.md` with: the original user query, the refined NL search query used, scope notes, a bilingual results table (columns: `#`, Title + link, Source, First Author, Organization, Publication Date, Abstract EN, Abstract 中文), and a short summary paragraph.

Chinese abstracts are paraphrased translations, not official author-provided ones.
