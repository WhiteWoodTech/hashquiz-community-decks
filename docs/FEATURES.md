# Features

Marketplace features organized by epics and user stories. Full spec:
[`PRDs/community-marketplace.md`](PRDs/community-marketplace.md). Issues will be linked once created.

## Epics

| # | Epic | Phase | Description |
|---|------|-------|-------------|
| 1 | Deck submission | 1 | Creators submit decks through a PR, validated by CI (`hashquiz check`, build, author folder check) and reviewed by a maintainer. |
| 2 | Catalog | 1 | `community.hashquiz.dev` lists every deck with filters (tags, language), deck pages, author pages and solo play. |
| 3 | Fork | 1-2 | Users copy a deck into their own decks repository with `forked_from` attribution: download, CLI, then one-click PR through a GitHub App. |
| 4 | Creator recognition | 1-2 | Author pages, badges, fork and play counters, so creators see their decks used. |
| 5 | Feedback and editing | 3 | Ratings, comments, suggested fixes and a web editor with preview to publish without Git. |

---

## User Stories

| Epic | User Story | Phase | Status |
|------|------------|-------|--------|
| 1 | As a creator, I want a deck template and a PR checklist so that I know what a good deck looks like | 1 | Planned |
| 1 | As a creator, I want CI to validate my deck so that I fix format errors before the review | 1 | Planned |
| 1 | As a maintainer, I want CI to reject PRs touching another author's folder so that decks stay owned by their authors | 1 | Planned |
| 2 | As a user, I want to filter decks by tag and language so that I find a quiz on my topic | 1 | Planned |
| 2 | As a user, I want to play a deck solo from its page so that I can judge it before reusing it | 1 | Planned |
| 3 | As a user, I want to download a deck or copy a `hashquiz fork` command so that I add it to my repository | 1 | Planned |
| 3 | As a user, I want to fork several decks in one click so that a PR adds them to my repository | 2 | Planned |
| 3 | As a user without a decks repository, I want one created from the template so that I can start right away | 2 | Planned |
| 3 | As a fork owner, I want to know when the original deck changes so that I can pull its fixes | 2 | Planned |
| 4 | As a creator, I want an author page linking to my site so that I get credit and visibility | 1 | Planned |
| 4 | As a creator, I want to see how many times my deck was forked and played so that I know it is useful | 2 | Planned |
| 5 | As a user, I want to rate a deck and suggest a fix so that decks improve over time | 3 | Planned |
| 5 | As a creator who does not use Git, I want a web editor with preview so that I can publish a deck | 3 | Planned |

---

## Technical Features

| Feature | Repository | Phase | Description |
|---------|------------|-------|-------------|
| `hashquiz fork <login>/<slug>` | `WhiteWoodTech/hashquiz` | 1 | Reads the site `decks.json`, writes the deck, adds `forked_from` |
| Stable deck ids | `WhiteWoodTech/hashquiz` | 1 | A moved deck file must not break `forked_from` |
| Marketplace frontmatter fields | `WhiteWoodTech/hashquiz` | 1 | `lang`, `license`, `forked_from` accepted by the parser |
| Author folder check | This repository | 1 | CI script comparing changed paths with the PR author |
| HashQuiz GitHub App | New | 2 | OAuth, repository creation, fork PRs |
| Runtime catalog fetch | `WhiteWoodTech/hashquiz` | Later | Host reads extra `decks.json` URLs (needs CORS on the site) |

---

*Status is managed directly on GitHub issues once they exist.*
