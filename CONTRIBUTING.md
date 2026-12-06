# Contributing to ntp-time-sync

Thanks for taking the time to contribute. This guide explains how to report problems and how to submit changes.

By participating you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting Bugs and Requesting Features

- Search the [existing issues](https://github.com/buffcode/ntp-time-sync/issues) first.
- Open a new issue with the **Bug report** or **Feature request** template.
- Security problems go through the [Security Policy](SECURITY.md), never into a public issue.

## Development Setup

Requirements:

- Node.js 22, 24 or 26
- npm 12 or newer (enforced via `devEngines`; the repository `.npmrc` relies on npm 12 features)
- optionally [Deno](https://deno.com/) for the Deno integration tests

```bash
git clone https://github.com/buffcode/ntp-time-sync.git
cd ntp-time-sync
npm ci
```

The `.npmrc` refuses packages published in the last 7 days and blocks unapproved install scripts. Keep these settings;
do not bypass them to install a dependency.

## Making Changes

1. Fork the repository and create a branch from `master`, e.g. `fix/socket-timeout`.
2. Write a failing test in `test/unit/` first, then make it pass.
3. Keep the change focused. One pull request per topic.
4. Update `README.md` when you change public behavior or options.

## Checks

Run these before you open a pull request. CI runs the same checks.

```bash
npm run prettier:lint      # code style (fix with: npm run prettier)
npm run build              # dual CJS + ESM build, type-checks src/
npm run test:unit          # unit tests (type-checks tests, too)
npm run test:integration   # CJS and ESM import checks against dist/
npm run verify:package     # package contents, publint, attw
```

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/) in English:

```
type(scope): subject
```

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`, `perf`
- Imperative mood, no trailing period, e.g. `fix(socket): close socket on timeout`

## Pull Requests

- Fill in the pull request template.
- Link the related issue, e.g. `Closes #123`.
- All CI checks must be green before a review.
- A maintainer reviews and merges the pull request.

## License

By contributing you agree that your contributions are licensed under the [GPL-3.0](LICENSE) license of this project.
