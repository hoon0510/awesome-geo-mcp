# Awesome GEO MCP

A curated list of MCP servers, command-line tools, self-hosted trackers and agent skills for Generative Engine Optimization (GEO): making a site readable by AI crawlers and measuring whether AI answers mention or cite it.

Checked 2026-12-15. Each entry repeats only what the tool's own README or official docs say. Paid accounts and API keys are listed when the docs name them.

## Contents

- [MCP servers](#mcp-servers)
  - [Site and AI crawler audits](#site-and-ai-crawler-audits)
  - [AI answer visibility and citations](#ai-answer-visibility-and-citations)
  - [Search Console and llms.txt](#search-console-and-llmstxt)
- [Command-line tools and libraries](#command-line-tools-and-libraries)
- [Self-hosted visibility trackers](#self-hosted-visibility-trackers)
- [Agent skills](#agent-skills)
- [Moving results between tools](#moving-results-between-tools)
- [Questions to ask before you pick a tool](#questions-to-ask-before-you-pick-a-tool)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)
- [Disclosure](#disclosure)

## MCP servers

### Site and AI crawler audits

- [aeo-mcp](https://github.com/arthurcarlsonn/aeo-mcp) - Local stdio server (`npx aeo-mcp`) with five tools: an AEO audit score, robots.txt allow/block verdicts per AI bot, llms.txt inspection, JSON-LD extraction and page signals including a client-side rendering flag. No key. MIT.
- [creavores-aeo-mcp](https://github.com/tresor4k/creavores-aeo-mcp) - Local stdio server with nine tools for AEO and AI-search readiness of a URL: direct answers, JSON-LD validation, llms.txt, E-E-A-T, agentic readiness and URL comparison. No key. MIT.
- [geo-seo-mcp-pro](https://github.com/alicexixi85/geo-seo-mcp-pro) - Local stdio server (also Docker) that splits robots.txt rules into AI search and training crawlers and checks llms.txt, JSON-LD, canonical tags and sitemaps. Reports `UNMEASURED` when a site blocks the request. This repository is the free Lite edition. MIT.
- [SearchScope AI Visibility MCP](https://github.com/InovArcAi/searchscope-ai-visibility-mcp) - Remote server on Cloudflare Workers, source included, with three tools: a sampled-site AI visibility audit, entity extraction and generation of 40 to 100 monitoring prompts. No key required. MIT.
- [seo-aeo-geo-mcp](https://github.com/aalhadc/seo-aeo-geo-mcp) - Remote server that audits one page with 58 checks and fetches it as OAI-SearchBot, Claude-SearchBot and PerplexityBot next to a browser request. Free preview, paid full report. The repository holds client configuration, not server code. MIT.
- [SurfacedBy AI Visibility MCP](https://github.com/surfacedby/ai-visibility-mcp) - Free remote server without sign-in that extracts page evidence, checks AI crawler access and checks a pasted AI answer for brand mentions and citations. Its README states that it does not query AI models. MIT.

### AI answer visibility and citations

- [ai-visibility-mcp (d1fpc3)](https://github.com/d1fpc3/ai-visibility-mcp) - Local stdio server that asks Claude, ChatGPT, Perplexity and Gemini customer-style questions and reports whether your business is named, in which position, and which competitors appear. Uses your own provider keys. MIT.
- [ai-visibility-mcp (gradientseo432)](https://github.com/gradientseo432/ai-visibility-mcp) - Local stdio server that runs prompt sets on OpenAI and Gemini with web search on, stores answers and cited sources, and reports mention rate, citation rate, share of voice and gaps. Version 0.1; the README says the adapters are not yet validated against the live APIs. Own keys; DataForSEO optional. MIT.
- [AEO API MCP](https://github.com/aeo-api/aeoapi-mcp) - Remote server for AEO API data: brand mentions in AI answers, cited-source inventory, citation gaps and report comparisons. Requires an AEO API account. MIT.
- [GEO Analyzer MCP](https://github.com/clance1/geo-analyzer-mcp) - Self-hosted server (stdio or HTTP) that audits a page for 16 AI user agents with WAF detection and tracks visibility and sentiment across ChatGPT, Claude and Gemini, with history in SQLite. The page audit needs no key; tracking uses your provider keys. MIT.
- [Intrix GEO MCP](https://intrix.kr/claude-connector) - Remote server (streamable HTTP, `https://intrix.kr/api/mcp`, OAuth) that hands the improvement tasks found by Intrix's repeated AI-answer measurement to Claude or ChatGPT, then records the finished work for re-measurement. Requires an Intrix account. Plugin: [intrix-claude-plugin](https://github.com/intrix-geo/intrix-claude-plugin). See [Disclosure](#disclosure).
- [MaxAEO AI Visibility MCP](https://github.com/maxaeo/maxaeo-ai-visibility-mcp) - Remote server that asks ChatGPT, Perplexity, Gemini, Claude, Copilot, Grok, Google AI Mode or AI Overviews a question and returns the full answer with its cited sources. Requires a MaxAEO account; paid per answer after free credits. MIT.
- [SEO MCP](https://github.com/CancelYourSaas/seo-mcp) - Local MCP server that queries Google Search Console, GA4, Bing Webmaster and IndexNow, crawls a site, and runs AI-readiness and AI-visibility checks across ChatGPT, Claude and Perplexity. MIT.

### Search Console and llms.txt

- [google-seo-mcp](https://github.com/Akxan/google-seo-mcp) - Local or HTTP server with 102 tools across Search Console, GA4, PageSpeed and CrUX, page and site audits, and a GEO module for AI crawler access, llms.txt and structured data. Needs a Google service account or OAuth. MIT.
- [LLMTEXT MCP](https://github.com/janwilmake/LLMTEXT-mcp) - Tools for the llms.txt standard: turn any llms.txt into an MCP server, and parse, validate or generate llms.txt from a sitemap. MIT.

## Command-line tools and libraries

- [agentimization](https://github.com/antlio/agentimization) - Node CLI and library that samples up to 10 pages and runs 36 checks in 8 categories (llms.txt, server versus client rendering, JSON-LD, agent protocols) for a 0 to 100 score, with JSON or Markdown output. MIT.
- [eGEOagents](https://github.com/mverab/eGEOagents) - Python CLI (`egeo`) and Claude Code agents that rewrite pages and generate JSON-LD, with `egeo fix-gaps` reading a tracker's citation-gaps file and rewriting the pages that lose each query. Needs an OpenAI-compatible key for real runs; a mock mode runs offline. MIT.
- [geo-optimizer-skill](https://github.com/Auriti-Labs/geo-optimizer-skill) - Python CLI, library, MCP server and GitHub Action that scores a site's readiness for AI answer engines across 9 categories, generates fixes (`geo fix`) and samples citations (`geo citations`, your own key). JSON output is documented as the stable integration contract. MIT.

## Self-hosted visibility trackers

- [AI search citation analysis with Amazon Bedrock](https://github.com/aws-samples/sample-llm-search-citation-analysis-with-amazon-bedrock) - AWS sample (CDK, Lambda, Step Functions) that asks OpenAI, Perplexity, Gemini, Claude and AI Overviews your keywords, stores answers and citations, and reports share of voice and citation gaps, with CSV and Excel export and a preview MCP server. Labeled sample code, not for production. MIT-0.
- [GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker) - Next.js app, CLI and MCP endpoint that tracks brand visibility and citations in ChatGPT, Perplexity, Gemini and AI Mode and includes a keyless 20-check AEO audit. Live data needs Bright Data and OpenRouter keys. MIT.
- [GetCito](https://github.com/ai-search-guru/getcito-worlds-first-open-source-aio-aeo-or-geo-tool) - Next.js and Express app on Supabase that tracks prompts, mentions, sentiment, citations and competitors, with a REST API, MCP server, webhooks and a Looker Studio connector. Needs Supabase and a Gemini key. MIT.
- [Limelit Open](https://github.com/limelit-co/open) - Single-binary app with SQLite, CLI and MCP server (stdio and HTTP) that tracks brand mentions and citations across ChatGPT, Claude, Perplexity, Gemini, AI Overviews, AI Mode and Bing Copilot, with JSON or CSV export. Pre-release. Own provider keys or a Limelit Cloud key. Apache-2.0.
- [NiubiGEO](https://github.com/Albert-Weasker/niubigeo) - Docker app and sampling CLI that runs domain and keyword tests across chosen models and keeps original answers, citations, failures and history, with CSV and JSON export. Needs an OpenRouter key or direct provider keys. Apache-2.0.

## Agent skills

- [claude-skill-seo-geo-optimizer](https://github.com/199-biotechnologies/claude-skill-seo-geo-optimizer) - Claude skill with standard-library Python scripts that audit HTML, Markdown or JSX for SEO, GEO and AEO and write JSON, Markdown or HTML reports. MIT.
- [get-cited-by-ai](https://github.com/hamrou/get-cited-by-ai) - Claude Code skill with Python scripts that audits AI crawler access and the word count a page shows without JavaScript, runs a prompt panel against seven engine APIs with your keys, and compares before and after. Asks before any billed call. MIT.
- [seo-geo-optimizer](https://github.com/Aryanpanwar10005/seo-geo-optimizer) - Prompt-based skill for Claude Code, Codex, Cursor and Copilot that walks through a 14-phase SEO and GEO workflow and stops for approval before every change. MIT.

## Moving results between tools

Trackers find the questions you lose; fixers rewrite the pages. A plain file connects them:

- `egeo fix-gaps` reads geo-optimizer-skill `geo citations` JSON, or any JSON or CSV with `query`, `cited` and optional `sources`.
- Limelit Open, NiubiGEO and the Amazon Bedrock sample export JSON or CSV.
- [Feeding a citation-gaps file into a content fixer](docs/citation-gaps-to-egeo.md) walks through one export end to end, with the field list.

## Questions to ask before you pick a tool

- Does the audit look at the HTML a crawler receives without running JavaScript? AI user agents such as ChatGPT-User do not execute it, so a page that renders only in the browser can pass a browser-based check and still look empty to them.
- Does a crawler-access check do more than send a request with a bot's user-agent string? A request carrying a bot name is not the bot, and some sites answer verified crawlers differently.
- Does a visibility tracker ask each question more than once? AI answers change between runs of the same question.
- Does it separate a brand mentioned in the answer text from a page cited as a source, and answers that used web search from answers that did not?

## Related lists

- [awesome-geo](https://github.com/luka2chat/awesome-geo) - GEO papers, tools, engines, strategies and case studies, in English and Chinese.
- [awesome-agent-conventions](https://github.com/ItamarZand88/awesome-agent-conventions) - Convention files agents read and write, such as AGENTS.md, llms.txt and MCP configs.
- [awesome-geo-korea](https://github.com/hoon0510/awesome-geo-korea) - GEO MCP servers, measurement tools and agencies in Korea (Korean). See [Disclosure](#disclosure).

## Contributing

Please read the [contribution guide](CONTRIBUTING.md). Link the official source and the date you checked it.

## License

[CC0-1.0](LICENSE)

## Disclosure

The maintainer of this list is the CEO of Intrix (intrix.kr), which is listed above, and also maintains awesome-geo-korea. Every entry, including Intrix, repeats only what the tool's own documentation stated on the checked date.
