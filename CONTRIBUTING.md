# Contributing

Thank you for your interest in contributing to this project!

This repository collects decks published by the HashQuiz community for
[community.hashquiz.dev](https://community.hashquiz.dev). Deck submissions open in phase 1 of the
[roadmap](docs/PRDs/community-marketplace.md#8-roadmap); until then, contributions to the docs and tooling are
welcome.

## Submitting a Deck (Phase 1)

1. Add your deck in `decks/<your-github-login>/<slug>/index.hashquiz.md` (kebab-case slug). Only touch your own
   folder: CI rejects changes to other authors' folders
2. Fill the frontmatter: `title`, `description`, `author`, `tags`, `lang`
3. Every question has exactly 4 choices and, ideally, an explanation (`>` block) with a source
4. Run `bun run check` locally (available in phase 1)
5. Open a PR against `develop` and complete the deck checklist

### Content Rules

- Decks are published under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): you must own the
  content or have the right to share it under this license
- No personal data, no copyrighted material without permission
- Cite sources for facts and figures
- Respectful, inclusive language

A maintainer reviews every deck before it is published, and may remove a deck after a report.

## Getting Started

1. Fork the repository
2. Clone your fork:

   ```bash
   git clone https://github.com/WhiteWoodTech/hashquiz-community-decks.git
   cd hashquiz-community-decks
   ```

3. Install dependencies:

   ```bash
   bun install
   ```

## Development Workflow

### Creating a Branch

Always branch from `develop`:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

### Making Changes

1. Make your changes following the project conventions
2. Run linting to ensure code quality:

   ```bash
   bun run lint
   ```

3. Commit your changes using gitmoji:

   ```bash
   bun run commit
   ```

### Commit Convention

This project uses **Gitmoji** for commit messages. Use the interactive tool:

```bash
bun run commit
```

Or write commits manually with the format: `<emoji> <description>`

Examples:

- `✨ Add new feature`
- `🐛 Fix bug in authentication`
- `📝 Update documentation`

Conventional commits are also accepted: `<type>(scope): <description>`

### Submitting a Pull Request

1. Push your branch to your fork:

   ```bash
   git push origin feature/your-feature-name
   ```

2. Open a Pull Request against the `develop` branch (`main` only receives
   release PRs from `develop`)
3. Fill out the PR template
4. Wait for review

## Code Style

- Follow the existing code style
- Use EditorConfig settings (`.editorconfig`)
- Ensure all linting passes before committing

## Reporting Issues

- Use the issue templates when available
- Provide clear reproduction steps for bugs
- Include environment details when relevant

## Questions?

Feel free to open an issue for any questions or concerns.
