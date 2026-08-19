# Contributing

This repo is the **distribution point** for Cerid AI knowledge packs: the
tarballs ship as GitHub release assets, and the only committed file is the
README. The build recipes, source adapters, and catalog metadata live upstream
in [`Cerid-AI/cerid-ai`](https://github.com/Cerid-AI/cerid-ai)
(`config/knowledge_packs.json`), so most contributions belong there, not here.

## Where to send what

- **Propose a new pack** — open an issue here with the source (publisher, URL),
  license evidence (only permissively-licensed or public-domain content ships;
  link the license), and rough scope. Accepted proposals become an adapter
  recipe in `cerid-ai`.
- **Bug in a pack's content or manifest** — file it on
  [`Cerid-AI/cerid-ai`](https://github.com/Cerid-AI/cerid-ai/issues); tarballs
  are rebuilt from recipes, never hand-edited.
- **README / provenance-table fixes** — PR here directly.

## PR conventions

- **No AI attribution.** Do not add `Co-Authored-By: Claude` / `Anthropic` / any
  other AI tool line to commits, PR titles, or PR descriptions — even if you used
  an AI assistant during development. Commits are authored by humans.
- **One concern per PR.**
