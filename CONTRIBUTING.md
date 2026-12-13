# Contributing

Thanks for your interest in contributing to qontinui. This document explains how to submit changes and what you're agreeing to when you do.

**Outside pull requests are not accepted at present.** Every change to this repository comes from a branch of this repository, pushed by the maintainer or the maintainer's automation, and a pull request from a fork will not be merged. The terms and steps below are the ones that apply if outside contributions open.

## License & DCO

This project is licensed under the **MIT License** (`MIT`), from version 1.3.0 on. See [`LICENSE`](LICENSE) for the full text. Versions already published keep the licence they were published under.

Contributions are accepted under the **[Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org)**; there is no Contributor License Agreement to sign. Certify that you wrote (or otherwise have the right to submit) your contribution by adding a `Signed-off-by` trailer to every commit:

```bash
git commit -s -m "your message"
```

`-s` appends `Signed-off-by: Your Name <your@email>` from your `git config user.name` / `user.email`. Your contributions are licensed under the same MIT License as the project (inbound = outbound), and you retain copyright in them.

## Code style

This repository follows these conventions:

- Edit existing files in preference to creating new ones; keep changes scoped to the task.
- No comments unless the *why* is non-obvious. Don't narrate what well-named code already says.
- No backwards-compatibility shims unless explicitly requested.
- Type-check with `npm run typecheck` (`tsc --noEmit`, strict, configured in `tsconfig.json`), lint with `npm run lint` (ESLint with the `typescript-eslint` recommended rules, configured in `eslint.config.js`), and test with `npm test`, which builds `dist/` with `tsup` first and then runs the `node --test` tests in `test/` against it. There is no formatter configured. The README's Development Workflow section gives the same check line.
- The `qontinui CI` workflow (`.github/workflows/qontinui-ci.yml`, job `build`) runs on every pull request: it installs dependencies, then type-checks, lints, builds and runs the tests, so a type error, a lint error or a failing test fails the check. `pre-commit run --all-files` runs only generic file checks (YAML, JSON, large files, merge-conflict markers), not the type-check, lint or tests.

## Submitting a change

1. Fork the repository and create a feature branch.
2. Make your change. Add tests where appropriate.
3. Run the local checks (type-check, lint, tests) — the Code style section above names the commands.
4. Open a pull request against `main`. Describe the *why* in the PR body, not the *what* — the diff already shows the *what*.
5. Sign off every commit (`git commit -s`, see License & DCO above).
6. A maintainer will review. Expect feedback; we keep the bar high because every change becomes part of the shipped product.

## Reporting bugs / requesting features

Open a GitHub issue. For security vulnerabilities, please email the maintainers directly rather than filing a public issue.

## Code of conduct

Be kind. Be specific. No harassment. Discussions stay on the technical merits.
