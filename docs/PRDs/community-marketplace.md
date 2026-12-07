# PRD: HashQuiz Community Marketplace

| | |
|---|---|
| **Status** | Draft, phase 1 not started |
| **Owner** | Maxime Lenne |
| **Target domain** | `community.hashquiz.dev` |
| **Repository** | `WhiteWoodTech/hashquiz-community-decks` (this repository) |
| **Last updated** | 2026-11-30 |

## 1. Context

[HashQuiz](https://github.com/WhiteWoodTech/hashquiz) is a real-time multiplayer quiz engine (a Kahoot alternative)
distributed as the `hashquiz` npm package. A deck is a single Markdown file, `index.hashquiz.md`, and a decks
repository turns a folder of decks into a static site with `hashquiz build`.

Three decks repositories already exist:

| Repository | Role |
|------------|------|
| `maxime-lenne/hashquiz-decks` | Public demo and step-by-step tutorial, a few example decks |
| `WhiteWoodTech/hashquiz-trainings-decks` | White Wood Tech training decks |
| `WhiteWoodTech/hashquiz-community-decks` | **This repository**: decks published by the community |

The engine repository holds code only, and the demo repository must stay small and didactic. Community decks
therefore need their own home, with a submission process, quality checks and a public catalog.

## 2. Vision

`community.hashquiz.dev` is a marketplace where anyone can browse community quizzes, try them, and **fork** the
ones they want into their own decks repository. This repository is the source of truth that feeds the catalog.

## 3. Goals and non-goals

### Goals

- Give deck creators a place to publish, get credit and see their decks used
- Let any HashQuiz user find a quiz and reuse it in minutes
- Keep quality high with automated checks and a human review
- Keep attribution when a deck is forked, as the content license requires
- Run without a backend in phase 1 (static site + GitHub)

### Non-goals (for now)

- Paid decks or revenue sharing
- Accounts hosted by HashQuiz (GitHub is the identity provider)
- Publishing decks from a web editor (phase 3)

## 4. Users

| Persona | Need |
|---------|------|
| **Deck creator** | Publish a quiz, be credited, know it is used, improve it from feedback |
| **Deck consumer** (trainer, teacher, meetup host) | Find a good quiz on a topic, adapt it, play it with their audience |
| **Maintainer** | Review submissions quickly, keep the catalog clean and legal |

## 5. Deck creator desire map

What drives a creator to publish, what holds them back, and the marketplace features that answer each point.

```mermaid
flowchart LR
  C((Deck<br/>creator))

  subgraph D["Desires"]
    D1[Be recognized<br/>as an expert]
    D2[See the quiz<br/>help others]
    D3[Save time<br/>by reusing]
    D4[Improve the deck<br/>from feedback]
    D5[Promote a training<br/>or a brand]
  end

  subgraph B["Blockers"]
    B1[Fear of publishing<br/>a quiz not good enough]
    B2[Format and Git<br/>feel intimidating]
    B3[Losing authorship<br/>once forked]
    B4[No idea whether<br/>it is used]
  end

  subgraph F["Marketplace features"]
    F1[Author page, badge,<br/>link to their site]
    F2[Fork and play<br/>counters]
    F3[Web editor + preview<br/>+ hashquiz check]
    F4[forked_from + CC BY-SA<br/>guaranteed attribution]
    F5[Friendly review<br/>+ deck template]
    F6[Ratings, comments,<br/>suggested fixes]
    F7[Fork other decks<br/>as a starting point]
  end

  C --> D1 & D2 & D3 & D4 & D5
  C -.-> B1 & B2 & B3 & B4

  D1 --> F1
  D2 --> F2
  D3 --> F7
  D4 --> F6
  D5 --> F1
  B1 --> F5
  B2 --> F3
  B3 --> F4
  B4 --> F2
```

F1 (author page), F2 (counters) and F4 (attribution) answer several desires or blockers at once: they belong to the
first phases. F3 (web editor) opens publishing to non-developers but costs the most: it comes last.

## 6. How it works

### 6.1 Overview

```mermaid
flowchart LR
  subgraph Contrib["Contributors"]
    A[Fork + PR<br/>decks/login/slug/index.hashquiz.md]
  end
  subgraph Lib["WhiteWoodTech/hashquiz-community-decks"]
    CI[CI: hashquiz check + build<br/>+ author folder check]
    M[(main)]
    T[Release tags v1, v2...]
  end
  subgraph Site["community.hashquiz.dev (Vercel)"]
    J[decks.json]
    H[Catalog + deck pages<br/>+ solo play /quiz/login/slug]
  end
  subgraph Conso["A third-party decks repository"]
    D[decks/: own decks<br/>+ forked decks]
    B[hashquiz build decks]
    S2[Its own site]
  end

  A --> CI --> M --> T
  M -->|deploy| J --> H
  H -->|fork: download, CLI or GitHub PR| D --> B --> S2
  T -->|import at build time<br/>git clone --depth 1| D
  H -->|link or iframe to a deck| S2
  J -.->|runtime catalog fetch<br/>to be built| S2
```

### 6.2 Repository layout

One folder per author (GitHub login), then one per deck:

```text
decks/
  <github-login>/
    <slug>/
      index.hashquiz.md
      assets/            # optional images used by the deck
```

`hashquiz build` already walks sub-folders recursively (`collectDecks` in the engine), so this layout builds as-is.
The deck id is its path, for example `maxime-lenne/docker-basics/index.hashquiz.md`.

### 6.3 Deck metadata

The engine already reads `title`, `description`, `theme`, `author`, `tags` and `solo` from the frontmatter. The
marketplace adds:

| Field | Required | Purpose |
|-------|----------|---------|
| `author` | Yes | Display name of the creator |
| `tags` | Yes | Catalog filters |
| `lang` | Yes | Catalog language filter (`fr`, `en`...) |
| `license` | No | Defaults to `CC-BY-SA-4.0` |
| `forked_from` | Set on forks | `<login>/<slug>@<commit sha>`, attribution and upstream updates |

Fields unknown to the engine must stay ignored by `hashquiz check`, or be added to the parser first.

### 6.4 Submission

1. The creator forks this repository and adds `decks/<login>/<slug>/index.hashquiz.md`
2. They open a PR against `develop`, using the deck PR template (checklist: 4 choices per question, explanations,
   sources, language, metadata, license acceptance)
3. CI runs:
   - `hashquiz check` on every deck
   - `hashquiz build` of the whole catalog
   - markdownlint and yamllint
   - an **author folder check**: the PR may only touch `decks/<pr-author-login>/` (maintainers excepted)
4. A maintainer reviews the content (CODEOWNERS), with `new-deck` / `deck-update` labels
5. Merge, then the next deploy publishes the deck on `community.hashquiz.dev`

### 6.5 Fork flow

```mermaid
sequenceDiagram
  actor U as User
  participant MP as community.hashquiz.dev
  participant CR as hashquiz-community-decks
  participant GH as HashQuiz GitHub App
  participant R as User decks repository
  participant V as User site (Vercel)

  CR->>MP: build (decks.json + previews)
  U->>MP: Browse, filter (tags, language), play solo
  U->>MP: Select 3 quizzes, then "Fork"
  alt No decks repository yet
    MP->>GH: Create a repository from the hashquiz-decks template
  end
  MP->>GH: Copy the decks with forked_from: author/slug@sha
  GH->>R: Open a PR "Add 3 community decks"
  U->>R: Review, adapt, merge
  R->>V: CI: hashquiz check + build, then deploy
  CR-->>R: Later: "update available" (diff since forked_from)
```

Rules:

- A fork is a **copy**: the user owns and edits it freely
- A fork always carries `forked_from` (attribution required by CC BY-SA, fork counter, upstream updates)
- Forks reach the user's repository through a **PR**, never a direct push

### 6.6 Reuse without forking

| Method | Works today | Notes |
|--------|-------------|-------|
| Import at build time (`git clone --depth 1 --branch <tag>` into `decks/community/`) | Yes | Pinned version, the consumer chooses when to update |
| Link or iframe to a deck (`/quiz/<login>/<slug>`) | Yes | No build on the consumer side, ideal for blogs and courses |
| Runtime fetch of the remote `decks.json` | No | Needs an engine option (e.g. `HASHQUIZ_EXTRA_DECKS_URLS`) and a CORS header on the site |

## 7. Licensing and moderation

- **Deck content**: Creative Commons BY-SA 4.0, accepted in the PR template. Tooling in this repository stays MIT
- **Content rules** (`CONTRIBUTING.md`): no copyrighted material without rights, no personal data, sources cited for
  facts, respectful language
- **Moderation**: human review on every PR, removal on report (issue template "Report a deck")

## 8. Roadmap

```mermaid
flowchart LR
  P0[Phase 0<br/>Repository and docs] --> P1[Phase 1<br/>Catalog without backend]
  P1 --> P2[Phase 2<br/>One-click fork]
  P2 --> P3[Phase 3<br/>Web editor and feedback]
```

### Phase 0: Repository and docs

- Repository created from `github-repository-template`
- Documentation, spec and roadmap (this PRD)

### Phase 1: Catalog without backend

- `hashquiz` devDependency, `check` / `build` scripts, CI (check, build, author folder check)
- Deck PR template, `CONTRIBUTING.md` content rules, CC BY-SA 4.0 content license
- First example decks
- Vercel deploy on `community.hashquiz.dev`
- Catalog: deck page, author page (F1), "Download" and "Copy CLI command" buttons
- Engine: `hashquiz fork <login>/<slug>` command (reads the site `decks.json`, writes the deck, adds `forked_from`)
- Engine: stable deck ids, so a moved file does not break `forked_from`

### Phase 2: One-click fork

- HashQuiz GitHub App + a small serverless function (Vercel or Supabase Edge, like `solo-submit`)
- "Fork into my repository": optional repository creation from the template, then a PR
- Fork and play counters (F2), "update available" for forks

### Phase 3: Web editor and feedback

- Web editor with live preview and `hashquiz check` (F3), publishing through a PR
- Ratings, comments and suggested fixes (F6)
- Optional `registry.yaml` to list decks hosted in third-party repositories

## 9. Open questions

- Catalog UI: extend the existing host catalog (less work) or a dedicated marketplace page
- Stable deck id format: explicit `id` in the frontmatter or derived from `<login>/<slug>`
- Where the "update available" signal lives (CLI only, or the GitHub App opening PRs)
- Link with the planned static site documenting the HashQuiz tools
