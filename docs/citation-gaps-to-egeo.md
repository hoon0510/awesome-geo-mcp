# Feeding a citation-gaps file into a content fixer

Visibility trackers tell you which questions you are not cited for. Content fixers rewrite the page that loses those questions. This guide connects the two with a plain file, so you can measure in one tool and fix in another.

The example uses the Intrix citation-gaps export and [eGEOagents](https://github.com/mverab/eGEOagents) `egeo fix-gaps`. The file shape is the one `egeo fix-gaps` already reads, so any tracker that writes the same fields works the same way.

## 1. Get the file

In an Intrix dashboard, open a measurement round and press **인용 공백 저장** (Save citation gaps). You get a JSON file:

```json
{
  "tool": "intrix",
  "format_version": 1,
  "brand": "Acme",
  "domain": "acme.com",
  "measured_on": "2026-11-30",
  "cited_threshold": 0.5,
  "summary": { "queries": 3, "cited": 1, "gaps": 1, "unjudged": 1 },
  "entries": [
    {
      "query": "best project tracker for small teams",
      "domain_cited": false,
      "cited_rate": 0.1,
      "mentioned_rate": 0.3,
      "answers": 20,
      "searched_answers": 20,
      "cited_sources": ["https://rival.example/compare", "https://blog.example/top-10"]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `entries[].query` | The question that was asked. |
| `entries[].domain_cited` | `true` when the share of answers citing your domain is at least `cited_threshold`. |
| `entries[].cited_rate` | Share of answers that cited your domain (0 to 1). |
| `entries[].cited_sources` | Other pages cited for the same question, most cited first (up to 5). |
| `entries[].error` | `no_searched_answers` when no answer used web search. Such entries are skipped by `egeo fix-gaps`. |

Each question is asked several times, so `domain_cited` is a share, not a single yes/no. Answers that skipped web search are left out of the share rather than counted as "not cited".

A CSV version (`?format=csv`) has the columns `query,cited,sources,cited_rate,searched_answers`. Sources are separated by spaces.

## 2. Run the fixer

From the eGEOagents README:

```bash
egeo fix-gaps gaps.json --project project.yaml --dry-run   # see which pages it would rewrite
```

According to the eGEOagents usage notes, `--dry-run` calls no model and needs no key, while a real page-mode run needs `OPENAI_API_KEY`. Drop `--dry-run` when the page list looks right. The `--project` file, `--mode page|sections`, `--max-sources` and the output folder are documented in the [`fix-gaps` reference](https://egeoagents.com/docs/cli/#egeo-fix-gaps).

## 3. Measure again

A rewrite is a guess until the next round shows the question is cited. Re-measure the same questions after the pages are re-crawled, and compare `cited_rate` per query.

## Writing the same file from your own tracker

If you run your own tracker, write either shape and `egeo fix-gaps` reads it:

- JSON object with `domain`, `brand` and `entries[]`, where every entry has `query` and `domain_cited`.
- CSV with `query`, `cited` and optional `sources`.

Extra fields such as `cited_rate` are ignored by readers that do not know them.
