# Tasks

Roadmap tasks for the community marketplace. Phases and rationale:
[`PRDs/community-marketplace.md`](PRDs/community-marketplace.md#8-roadmap).

## Phase 0: Repository and docs

- [x] Create the repository from `github-repository-template`
- [x] Adapt README.md and docs/ to the project, write the marketplace PRD

## Phase 1: Catalog without backend

- [x] Add the `hashquiz` devDependency and `check` / `dev` / `build` scripts
- [x] CI: `hashquiz check` and `hashquiz build` (`decks.yml`)
- [ ] CI: author folder check
- [ ] Deck PR template and "Report a deck" issue template
- [ ] Content rules in `CONTRIBUTING.md`, CC BY-SA 4.0 license for `decks/`
- [x] First decks: the 8 decks of `maxime-lenne/hashquiz-decks`, in `decks/maxime-lenne/`
- [x] `vercel.json` (build command, `dist/` output, `/host` rewrites)
- [ ] Vercel project variables and `community.hashquiz.dev` domain
- [ ] Catalog: deck page, author page, "Download" and "Copy CLI command" buttons
- [ ] Engine: `hashquiz fork <login>/<slug>` command
- [ ] Engine: stable deck ids and marketplace frontmatter fields (`lang`, `license`, `forked_from`)

## Phase 2: One-click fork

- [ ] HashQuiz GitHub App and serverless function
- [ ] "Fork into my repository" (optional repository creation, then a PR)
- [ ] Fork and play counters
- [ ] "Update available" for forks

## Phase 3: Web editor and feedback

- [ ] Web editor with live preview and validation
- [ ] Ratings, comments and suggested fixes
- [ ] Optional `registry.yaml` for decks hosted in third-party repositories

## Completed

- [x] Repository and documentation (phase 0)
- [x] Demo decks imported, deck CI (phase 1)

---

*Last updated: 2026-11-30*
