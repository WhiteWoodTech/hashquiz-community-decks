# Component Reference

This repository holds decks and tooling only: it has no UI components. The catalog, the host and the player apps
are shipped by the `hashquiz` npm package (source: [`WhiteWoodTech/hashquiz`](https://github.com/WhiteWoodTech/hashquiz)).

## Deck Format

The only "component" here is the deck file, `decks/<github-login>/<slug>/index.hashquiz.md`:

- a YAML frontmatter (`title`, `description`, `author`, `tags`, `lang`, optional `theme`, `solo`, `forked_from`)
- one block per question, separated by `---`, with exactly 4 choices

Format reference: the [HashQuiz README](https://github.com/WhiteWoodTech/hashquiz) and the demo tutorial
[`maxime-lenne/hashquiz-decks`](https://github.com/maxime-lenne/hashquiz-decks). Marketplace fields:
[PRD section 6.3](PRDs/community-marketplace.md#63-deck-metadata).

---

*Last updated: 2026-11-30*
