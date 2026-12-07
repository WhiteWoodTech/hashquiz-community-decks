# hashquiz-community-decks

<!-- markdownlint-disable -->
<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" alt="GitHub" width="80" height="80" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original-wordmark.svg" alt="Github Action" width="80" height="80" />
</p>

<p align="center">
  <strong>hashquiz-community-decks</strong>
</p>

<p align="center">
<a href="https://github.com/WhiteWoodTech/hashquiz-community-decks/actions?query=workflow%3ALint+branch%3Amain">
		<img src="https://img.shields.io/github/actions/workflow/status/WhiteWoodTech/hashquiz-community-decks/lint.yml?branch=main"
			 alt="Build Status">
	</a>
  <a href="https://github.com/WhiteWoodTech/hashquiz-community-decks/actions?query=workflow%3ARelease+branch%3Amain">
		<img src="https://img.shields.io/github/actions/workflow/status/WhiteWoodTech/hashquiz-community-decks/release.yml?branch=main"
			 alt="Build Status">
	</a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" />
  </a>
  <a href="https://bun.sh">
    <img src="https://img.shields.io/badge/Package%20Manager-Bun-black" alt="Bun" />
  </a>
  <a href="https://gitmoji.dev">
    <img src="https://img.shields.io/badge/gitmoji-%20😜%20😍-FFDD67.svg" alt="Gitmoji" />
  </a>
  <a href="https://semantic-release.gitbook.io/">
    <img src="https://img.shields.io/badge/semantic--release-gitmoji-e10079?logo=semantic-release" alt="semantic-release: gitmoji" />
</a>
</p>
<!-- markdownlint-restore -->

---

Decks published by the HashQuiz community, the source of the marketplace
**[community.hashquiz.dev](https://community.hashquiz.dev)**.

[HashQuiz](https://github.com/WhiteWoodTech/hashquiz) is a real-time multiplayer quiz (a Kahoot alternative): a deck
is one Markdown file, `index.hashquiz.md`, played live or solo. On the marketplace, anyone can browse the community
decks, try them and **fork** the ones they want into their own decks repository.

> **Status:** phase 1 in progress. The 8 decks of the demo repository are here, validated and built by CI; the
> catalog site and the fork tooling are next: see the [roadmap](docs/PRDs/community-marketplace.md#8-roadmap).

## Decks

| Deck | Author | Questions | Solo |
|------|--------|-----------|------|
| [`ai-dev`](decks/maxime-lenne/ai-dev/index.hashquiz.md) | maxime-lenne | 24 | No |
| [`culture-geek`](decks/maxime-lenne/culture-geek/index.hashquiz.md) | maxime-lenne | 10 | Yes |
| [`genai-introduction`](decks/maxime-lenne/genai-introduction/index.hashquiz.md) | maxime-lenne | 10 | Yes |
| [`histoire-tech`](decks/maxime-lenne/histoire-tech/index.hashquiz.md) | maxime-lenne | 10 | Yes |
| [`open-space-tech`](decks/maxime-lenne/open-space-tech/index.hashquiz.md) | maxime-lenne | 15 | Yes |
| [`retrogaming`](decks/maxime-lenne/retrogaming/index.hashquiz.md) | maxime-lenne | 10 | Yes |
| [`tech-fundamentals`](decks/maxime-lenne/tech-fundamentals/index.hashquiz.md) | maxime-lenne | 34 | Yes |
| [`web-annees-2000`](decks/maxime-lenne/web-annees-2000/index.hashquiz.md) | maxime-lenne | 10 | Yes |

```bash
bun install
bun run check                                     # validate every deck
bun run dev decks/maxime-lenne/retrogaming/index.hashquiz.md   # local game
bun run build                                     # static site in dist/
```

## How It Works

```mermaid
flowchart LR
  A[Creator: fork + PR<br/>decks/login/slug/index.hashquiz.md] --> CI[CI: hashquiz check + build<br/>+ author folder check]
  CI --> R[Maintainer review] --> M[(main)]
  M -->|deploy| S[community.hashquiz.dev<br/>catalog, deck pages, solo play]
  S -->|fork: download, CLI or GitHub PR| U[User decks repository<br/>forked_from: login/slug@sha]
  U --> B[hashquiz build] --> W[User site]
```

| Repository | Role |
|------------|------|
| [`WhiteWoodTech/hashquiz`](https://github.com/WhiteWoodTech/hashquiz) | Quiz engine and `hashquiz` npm package (CLI `check`, `dev`, `build`) |
| [`maxime-lenne/hashquiz-decks`](https://github.com/maxime-lenne/hashquiz-decks) | Public demo and tutorial: start your own decks repository from it |
| `WhiteWoodTech/hashquiz-community-decks` | **This repository**: community decks feeding the marketplace |

## Deck Layout

One folder per author (GitHub login), then one per deck:

```text
decks/
  <github-login>/
    <slug>/
      index.hashquiz.md   # the quiz, every question has exactly 4 choices
      assets/             # optional images
```

## Submitting a Deck (Phase 1)

1. Fork this repository and add `decks/<your-login>/<slug>/index.hashquiz.md`
2. Open a pull request against `develop` and fill in the deck checklist
3. CI validates the deck (`hashquiz check`, build, your folder only), then a maintainer reviews it
4. Once merged, the deck is published on [community.hashquiz.dev](https://community.hashquiz.dev)

Details: [`CONTRIBUTING.md`](CONTRIBUTING.md) and the [spec](docs/PRDs/community-marketplace.md#64-submission).

## Forking a Deck

A fork is a copy you own, which keeps a `forked_from: <login>/<slug>@<sha>` field for attribution and upstream
updates. Planned ways to fork: download the file, `hashquiz fork <login>/<slug>` (phase 1), or one click that opens a
PR on your repository (phase 2). See the [fork flow](docs/PRDs/community-marketplace.md#65-fork-flow).

## Deployment (Vercel)

[`vercel.json`](vercel.json) builds the site with `bun run build` into `dist/` (no framework preset) and serves
`/host` as the host dashboard. Set these variables in the Vercel project (Production and Preview):

| Variable | Value | Effect |
|----------|-------|--------|
| `HASHQUIZ_SITE_URL` | `https://community.hashquiz.dev` | Canonical links, share image, `sitemap.xml` |
| `HASHQUIZ_LANG` | `fr` | Language of the pages (the current decks are in French) |
| `HASHQUIZ_INDEXABLE` | `true` | Lets search engines index the home, `/quiz`, the quiz pages and `/tags` |
| `HASHQUIZ_HOST_INDEXABLE` | `true` (optional) | Lets search engines index the host pages `/host/` and `/host/tag/<tag>` |
| `HASHQUIZ_TRANSPORT` | `supabase` | Required: live games and solo play (without it, the home page only shows the join form) |
| `HASHQUIZ_SUPABASE_URL` | Supabase project URL | With `HASHQUIZ_TRANSPORT` |
| `HASHQUIZ_SUPABASE_ANON_KEY` | Supabase anon public key | With `HASHQUIZ_TRANSPORT` |

`/quiz` lists every deck and `/` the solo decks with the most used tags; each deck has its page at
`/quiz/<login>/<slug>` (e.g. `/quiz/maxime-lenne/retrogaming`), solo mode by default, and `/tags/<tag>` groups the
decks of a tag. No page shows a question or an answer. Then add the `community.hashquiz.dev` domain to the project.
Details: [hashquiz package docs](https://github.com/WhiteWoodTech/hashquiz/blob/develop/docs/PACKAGE.md).

## Repository Tooling

Built from [`github-repository-template`](https://github.com/WhiteWoodTech/github-repository-template): gitmoji
commits checked by commitlint (`bun run commit`), markdownlint and yamllint (`bun run lint`), Husky hooks,
semantic-release on merge into `main`, GitHub settings as code (`bun run setup:github`) and Renovate. Details:
[`docs/TECHNICAL_GUIDE.md`](docs/TECHNICAL_GUIDE.md#git-hooks) (hooks, dependencies, release token, `develop`
sync, scripts, linting rules), [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md#git-conventions) (branches and
commits) and [`docs/PROJECT_STRUCTURE.md`](docs/PROJECT_STRUCTURE.md#configuration-files) (configuration files).

## Documentation

| File | Description |
|------|-------------|
| [`docs/PRDs/community-marketplace.md`](docs/PRDs/community-marketplace.md) | Marketplace spec, diagrams and roadmap |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Epics and user stories |
| [`docs/TASKS.md`](docs/TASKS.md) | Roadmap tasks |
| [`AGENTS.md`](AGENTS.md) | AI agent guide and conventions ([agents.md](https://agents.md) standard) |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | Code style and git conventions |
| [`docs/TECHNICAL_GUIDE.md`](docs/TECHNICAL_GUIDE.md) | Technical implementation details |
| [`docs/PROJECT_STRUCTURE.md`](docs/PROJECT_STRUCTURE.md) | Directory and file organization |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution guidelines |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |

## License

- **Decks** (`decks/`): [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), planned for
  phase 1: keep the author's credit when you reuse or fork a deck
- **Tooling** (everything else): MIT License, see the [LICENSE](LICENSE) file

## Author

**Maxime Lenne** - [maxime-lenne.fr](https://maxime-lenne.fr)

- GitHub: [@maxime-lenne](https://github.com/maxime-lenne)
- LinkedIn: [maximelenne](https://linkedin.com/in/maximelenne)
