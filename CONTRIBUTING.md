# Contributing

Thanks for your interest in Enterprise Content Intelligence. Contributions of every size are welcome: bug reports, docs fixes, new document formats, better retrieval, tests.

## Ways to help

- **Report a bug:** open an issue with what you ran, what you expected and what happened (logs help; never paste API keys).
- **Suggest a feature:** open an issue first so we can agree on the approach before you write code.
- **Send a pull request:** small, focused PRs are easiest to review.

## Getting started

1. Fork the repository and clone your fork.
2. Copy `.env.example` to `.env` and add your own keys (the `.env` file is git-ignored; never commit secrets).
3. Start the stack with `docker compose up --build` (see the README for the full setup and the Data folder layout).
4. Create a branch for your change: `git checkout -b your-change`.

## Pull request checklist

- The app still starts with `docker compose up --build` and answers a question with citations.
- New behaviour is described in the README if users need to know about it.
- No secrets, personal data or large binary files in the diff.
- One logical change per PR, with a short description of what and why.

## Good first areas

- Support for another document format in the ingestion pipeline.
- Tests for the classifier tiers (folder, filename, regex, LLM).
- Retrieval quality: evaluation questions with expected source files.
- Docs: clearer setup steps for Windows and macOS.

## License

By contributing, you agree that your contributions are licensed under the MIT License of this repository.
