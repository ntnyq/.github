# Contributing

Thanks for contributing! Documentation fixes, examples, tests, and bug reports are all welcome. Work in the repository for the project you want to improve.

## Before you start

Search existing issues and pull requests for related work. For a new feature or a change to a public API, describe the use case and proposed behavior in an issue or discussion first. Small fixes can go straight to a pull request.

For suspected vulnerabilities, follow the project's security policy and keep the details private.

## Make a change

1. Fork the repository and create a branch from its default branch.
2. Follow the setup instructions in the project's README. For projects that use pnpm, check the `packageManager` field in `package.json` for the expected version.
3. Keep the change focused. Follow the surrounding code style and avoid unrelated formatting changes.
4. Add a regression test for a bug fix when practical. Update relevant examples and documentation when behavior changes.
5. Run the project's checks locally. For JavaScript and TypeScript projects, look in `package.json` for formatting, linting, type-checking, test, and build scripts.

## Open a pull request

Use a descriptive title and follow the project's commit conventions. For projects that use Conventional Commits, a title like `fix: preserve query parameters in redirect URLs` describes the change clearly.

Explain the problem, summarize the change, and link any related issues. List the checks you ran and note anything you could not verify. For visual changes, include before-and-after screenshots when helpful.
