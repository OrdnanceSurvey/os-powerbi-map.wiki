# Contributing

We welcome contributions from the community via issues, discussions, and pull requests. The repository is maintained by a small team (currently 2 developers) alongside their other work. We will do our best to respond in a timely manner, but please bear this in mind when expecting feedback.

## Reporting issues

Please use the [GitHub Issues](https://github.com/OrdnanceSurvey/os-powerbi-map/issues) page to report bugs, or the [Discussions](https://github.com/OrdnanceSurvey/os-powerbi-map/discussions) page to open a discussion if you'd like to suggest a new feature or are not sure if something is a bug.

When reporting a bug, please include:

- Your Power BI version (Desktop or Service, and the version number)
- A clear description of the expected and actual behaviour
- Steps to reproduce the issue
- Whether the issue is consistent or intermittent

## Queries

If you have a query about using the visual that isn't answered by the docs, please feel free to use the [Discussions](https://github.com/OrdnanceSurvey/os-powerbi-map/discussions) page to ask. This will be seen by the developers of the visual as well as other users and is more likely to get you a speedy answer than contacting OS customer support / consultancy teams.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make your changes. Ensure the code passes linting (`eslint` and `tslint` configurations are included in the repository).
3. **Update `CHANGELOG.md`** — the CI pipeline checks that the changelog has been updated since the last release and will fail if it has not. Add an entry under the appropriate version heading following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.
4. Open a pull request against `main` with a clear description of the change and the motivation for it.

## Commit message guidelines

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) to write commit messages which provides a simple set of rules to create an explicit git history. This convention outlines that commit messages should be structured as:
`<type>(<optional scope>): <description>`.

For more information, see the Conventional Commit documentation, but here are a list of possible types (based on the [Angular convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)):

* **feat**: A new feature
* **fix**: A bug fix
* **build**: Changes that affect the build system or external dependencies
* **ci**: Changes to our CI configuration files and scripts
* **docs**: Documentation only changes
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)

Appending a `!` after the type/scope, introduces a breaking change.

Example: `docs: correct spelling of CHANGELOG`

## Code style

- The project is written in TypeScript. Follow the linting rules defined in `.eslintrc.js` and `tslint.json`.
- Keep pull requests focused — a PR that mixes unrelated changes will be harder to review and slower to merge.

## Before making significant changes

If you are planning a substantial change — for example, switching the mapping library, changing the data view mapping type, adding new geocoding backends, or significantly altering the selection model — please open an issue to discuss it first.

Some architectural decisions have non-obvious downstream implications that are documented in [Design Philosophy](Design-Philosophy) and [Technical Decisions](Technical-Decisions). We would not want you to invest significant effort in a direction that conflicts with the project's design intent, or that affects the geocoding services and API keys the team maintains.

## Licence

By contributing to this repository, you agree that your contributions will be licensed under the [MIT Licence](https://github.com/OrdnanceSurvey/os-powerbi-map/blob/main/LICENSE).
