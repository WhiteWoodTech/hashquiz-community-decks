# Tasks

Roadmap tasks for the community marketplace. Phases and rationale:
[`PRDs/community-marketplace.md`](PRDs/community-marketplace.md#8-roadmap).

## Phase 0: Repository and docs

- [x] Create the repository from `github-repository-template`
- [x] Adapt README.md and docs/ to the project, write the marketplace PRD

## Phase 1: Catalog without backend

- [ ] Add the `hashquiz` devDependency and `check` / `build` scripts
- [ ] CI: `hashquiz check`, `hashquiz build`, author folder check
- [ ] Deck PR template and "Report a deck" issue template
- [ ] Content rules in `CONTRIBUTING.md`, CC BY-SA 4.0 license for `decks/`
- [ ] First example decks
- [ ] Vercel project and `community.hashquiz.dev` domain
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

---

*Last updated: 2026-11-30*
