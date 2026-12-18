# Rohin Agrawal

Computer science at UT Dallas, in the Computing Scholars Honors Program. Most of my work is retrieval and data
pipelines around LLMs, plus a native macOS app.

**Work**

- **Cognizant, Advanced AI practice (intern, Jun-Jul 2026).** Built the retrieval layer of an internal support
  assistant: hybrid BM25 and TF-IDF search plus GraphRAG, behind a semantic cache. Each answer cites the exact
  source lines it rests on, and a grounding check refuses instead of guessing. Pruning related-article edges
  (289,433 to 127,486) cut GraphRAG query time from 21.5 s to 3.5 s at 600 documents, with grounding preserved.
- **ARIA, a Cognizant intern-hackathon team build: an 8-agent pipeline for anti-money-laundering requests.** All 15
  response letters it drafted came out corrupted, because the code stored the raw Python form of the model's
  content blocks instead of plain text. I traced it and fixed it at the source, and extended latency, token and
  cost tracing to all five LLM call sites.

**Open source: 8 merged pull requests in three projects**

- [UTD Nebula Labs](https://github.com/UTDNebula) (`api-tools`, `nebula-api`): a headless-Chrome scraper in Go for
  student discount programs, its MongoDB uploader, and the API schema behind it.
- [Cognizant AI Lab's neuro-san-studio](https://github.com/cognizant-ai-lab/neuro-san-studio): two upstream fixes,
  to log-level inference in the log bridge and to the LLM provider order during `ns init`.
- [OpenClaw](https://github.com/openclaw/openclaw): two merged fixes (a stable Feishu sender identity when
  `open_id` is missing, and `skills info` name matching in the CLI), credited by handle in three release notes.

**Project**

- [Multipaste](https://github.com/NewdlDewdl/multipaste): "Win+V for macOS", a menu-bar app for clipboard history,
  snippet expansion and multi-item paste. About 12,000 lines of Swift, 23 releases, shipped as a universal DMG and
  a Homebrew cask.

[linkedin.com/in/agrawalrohin](https://linkedin.com/in/agrawalrohin)
