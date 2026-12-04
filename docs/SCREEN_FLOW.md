# Screen Flow

Screens of the marketplace `community.hashquiz.dev`. Spec:
[`PRDs/community-marketplace.md`](PRDs/community-marketplace.md).

## Overview

```mermaid
flowchart LR
  Home[Catalog] --> Deck[Deck page]
  Home --> Author[Author page]
  Deck --> Author
  Author --> Deck
  Deck --> Solo[Solo play]
  Deck --> Fork[Fork]
  Home -->|select several decks| Fork
  Fork --> Download[Download file]
  Fork --> CLI[Copy hashquiz fork command]
  Fork --> PR[Fork into my repository<br/>phase 2]
  Home --> Submit[Submit a deck<br/>CONTRIBUTING on GitHub]
```

## Screens

### Catalog

- **Purpose** - List every community deck, with search and filters (tags, language, solo)
- **Entry Points** - `community.hashquiz.dev`, links from the HashQuiz README and demo
- **Exit Points** - Deck page, author page, fork (multi-select), submit a deck

### Deck Page

- **Purpose** - Show the deck metadata, a preview of the questions, the author and the fork count
- **Entry Points** - Catalog, author page, shared link
- **Exit Points** - Solo play, fork, author page

### Author Page

- **Purpose** - Credit the creator: their decks, a badge, a link to their site
- **Entry Points** - Catalog, deck page
- **Exit Points** - Deck page, the creator's site

### Solo Play

- **Purpose** - Try a `solo: true` deck before reusing it (player app `/solo/<login>/<slug>`)
- **Entry Points** - Deck page
- **Exit Points** - Back to the deck page

### Fork

- **Purpose** - Copy one or several decks into the user's decks repository with `forked_from`
- **Entry Points** - Deck page, catalog multi-select
- **Exit Points** - File download, copied CLI command, or a PR on the user's repository (phase 2)

## User Flows

### Flow 1: Reuse a deck (phase 1)

1. The user searches the catalog and opens a deck page
2. They play it solo to judge it
3. They copy `hashquiz fork <login>/<slug>` and run it in their decks repository

### Flow 2: One-click fork (phase 2)

1. The user selects several decks in the catalog, then "Fork"
2. They sign in with GitHub and pick a repository, or create one from the template
3. A PR adds the decks to their repository, they review and merge it

### Flow 3: Publish a deck

1. The creator clicks "Submit a deck" and follows `CONTRIBUTING.md`
2. They open a PR adding `decks/<login>/<slug>/index.hashquiz.md`
3. After CI and review, the deck appears in the catalog and on their author page

---

*Last updated: 2026-11-30*
