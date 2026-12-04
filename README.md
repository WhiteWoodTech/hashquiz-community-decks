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
| `HASHQUIZ_CATALOG` | `true` | Public catalog pages: `/quiz/`, `/quiz/<login>/<slug>/`, `/quiz/tag/<tag>/` |
| `HASHQUIZ_INDEXABLE` | `true` | Lets search engines index the public pages |
| `HASHQUIZ_TRANSPORT` | `supabase` | Required: live games and solo play (without it, the home page only shows the join form) |
| `HASHQUIZ_SUPABASE_URL` | Supabase project URL | With `HASHQUIZ_TRANSPORT` |
| `HASHQUIZ_SUPABASE_ANON_KEY` | Supabase anon public key | With `HASHQUIZ_TRANSPORT` |

The catalog lives at `/quiz/`; `/` is the player home (join form and, with Supabase, the solo decks), and each
solo deck plays at `/solo/<login>/<slug>` (e.g. `/solo/maxime-lenne/retrogaming`). No catalog page shows a question
or an answer. Then add the `community.hashquiz.dev` domain to the project.
Details: [hashquiz package docs](https://github.com/WhiteWoodTech/hashquiz/blob/develop/docs/PACKAGE.md).

## Repository Tooling

This repository is built from
[`github-repository-template`](https://github.com/WhiteWoodTech/github-repository-template): linting, git hooks,
gitmoji commits, semantic-release and Renovate.

## Usage

### Commits

```bash
# Interactive gitmoji commit
bun run commit
```

Accepted formats:

- **Gitmoji**: `✨ Add new feature`
- **Conventional**: `feat(scope): Add new feature`

### Linting

```bash
bun run lint          # Lint all files
bun run lint:md       # Lint Markdown only
bun run lint:md:fix   # Auto-fix Markdown
bun run lint:yaml     # Lint YAML files
```

### GitHub Settings

```bash
bun run setup:github            # Apply .github/settings.yml
bun run setup:github --dry-run  # Preview changes
```

### Release

Releases are automated via GitHub Actions when a PR is merged into `main`:
the version is computed from the commits since the last release, then
`package.json`, `CHANGELOG.md`, a `🔖 Release vX.Y.Z` commit, the `vX.Y.Z` tag
and a GitHub Release (notes + `CHANGELOG.md`) are produced.

```bash
bun run release:dry   # Preview the next version and notes locally
```

#### Release Token (required)

The `🔖 Release` commit is pushed to `main`, which is protected. On a personal
account, neither `GITHUB_TOKEN` nor the GitHub Actions app can bypass that
protection: only a repository admin can. The workflow therefore needs a
`RELEASE_TOKEN` secret holding a personal access token (PAT) of yours.

1. **Create the PAT once**, reused by all your repositories
   ([GitHub → Settings → Developer settings → Personal access tokens](https://github.com/settings/tokens)):
   - fine-grained token: resource owner = your account, **All repositories**,
     repository permissions **Contents**, **Issues** and **Pull requests** in
     read and write
   - or a classic token with the `repo` scope
2. **Store it in the repository** (on each new repository):

   ```bash
   RELEASE_TOKEN=<pat> bun run setup:github --only=secrets
   # or: gh secret set RELEASE_TOKEN
   ```

   Keep the PAT in your password manager or shell environment: with
   `RELEASE_TOKEN` exported, a plain `bun run setup:github` stores it too.
3. **Renew it** before it expires, then store it again with the same command.

Without `RELEASE_TOKEN`, the release job logs a warning and fails when pushing
the release commit to the protected `main`.

#### After a Release: `develop` Is Re-synced Automatically

Rebase merges rewrite SHAs and the release adds a `🔖 Release` commit to `main`,
so `develop` must be rebased onto `main` before the next `develop → main` PR.
The release workflow does it right after the release (`bun run sync:develop`,
force push with lease, allowed on `develop` for that purpose). Commits already
on `main` are dropped, `develop` then contains the release commit.

On your machine afterwards:

```bash
# develop never holds local commits: align it on the remote
git switch develop
git fetch origin
git reset --hard origin/develop

# branch in progress: replay it on the new develop
git switch feature/my-branch
git rebase origin/develop
```

If the workflow reports a conflict (rare: `develop` changed the same lines as
the release commit), sync manually:

```bash
git switch develop && git fetch origin && git reset --hard origin/develop
bun run sync:develop        # rebase develop onto main, push with lease
```

### Git Hooks

Hooks are automatically configured via Husky:

- **pre-commit**: Runs lint-staged on modified files
- **commit-msg**: Validates commit message format
- **post-checkout**: Deletes local branches whose PR was merged (at most once
  per hour; `bun run clean:branches` to run it manually)

## Version Bumping

Versions are determined automatically by commit gitmoji or conventional type:

| Gitmoji | Conventional | Version Bump |
|---------|--------------|--------------|
| 💥 | `type!:`, `BREAKING CHANGE:` | Major |
| ✨ 🎉 | `feat` | Minor |
| 🐛 🚑️ 🩹 🔒️ ⚡️ ♻️ 🚀 ⬆️ ⬇️ | `fix`, `perf`, `refactor` | Patch |

Details and release notes sections: [`docs/TECHNICAL_GUIDE.md`](docs/TECHNICAL_GUIDE.md#semantic-release).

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

## Configuration Files

| File | Purpose |
|------|---------|
| `.github/settings.yml` | GitHub settings: branches, merge rules, labels, protection |
| `renovate.json` | Renovate config (extends the shared preset) |
| `.gitmoji.json` | Gitmoji-cli settings |
| `release.config.js` | Semantic-release config |
| `.markdownlint.json` | Markdown linting rules |
| `.yamllint.yml` | YAML linting rules |
| `.editorconfig` | Editor settings |
| `commitlint.config.js` | Commit message validation |

## Customization

- **GitHub rules** (branches, reviews, required checks, labels): edit
  `.github/settings.yml`, then `bun run setup:github`
- **Dependency updates**: shared rules live in
  [`maxime-lenne/renovate-config`](https://github.com/maxime-lenne/renovate-config);
  project-specific rules go in `renovate.json`
- **Linting**: `.markdownlint.json`, `.yamllint.yml`, `commitlint.config.js`
- **Release**: `release.config.js`

## License

- **Decks** (`decks/`): [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), planned for
  phase 1: keep the author's credit when you reuse or fork a deck
- **Tooling** (everything else): MIT License, see the [LICENSE](LICENSE) file

## Author

**Maxime Lenne** - [maxime-lenne.fr](https://maxime-lenne.fr)

- GitHub: [@maxime-lenne](https://github.com/maxime-lenne)
- LinkedIn: [maximelenne](https://linkedin.com/in/maximelenne)
