# specs-laravel-project-template

A [Specs](https://github.com/specsnl/specs-cli) template for PHP Laravel 13 projects.

## Install/Usage instructions

**Requirements:**

- [Specs CLI](https://github.com/specsnl/specs-cli)
- [Docker](https://www.docker.com/products/docker-desktop) and [Task](https://taskfile.dev/installation/), for the
  post-use hook that creates `.env` and aligns the Markdown tables
- [gh](https://cli.github.com), logged in, with the [actions-lock](https://github.com/github/gh-actions-lock) extension
  (`gh extension install github/gh-actions-lock`), for the post-use hook that writes `.github/workflows/actions.lock`.
  Without them the hook only warns; run `task actions:lock` in the project later, because its CI fails without the
  lockfile

Download the template and store it locally:

```bash
specs template download specsnl/specs-laravel-project-template laravel-project
```

Or use it directly without downloading:

```bash
specs use specsnl/specs-laravel-project-template <dir-name>
```

## Variables

| Variable             | Default                                | Used for                                                                         |
|----------------------|----------------------------------------|----------------------------------------------------------------------------------|
| `ProjectName`        | `My Acme Project`                      | `APP_NAME` and the README heading                                                |
| `ProjectShortName`   | `acme`                                 | The Compose project, `*.local` domains, database and `package.json` name         |
| `ProjectDescription` | `This Laravel project is scaffolded …` | The `composer.json` description and the README                                   |
| `PhpVersion`         | `8.5` (or `8.4`, `8.3`)                | The minimum PHP version and the `specsnl/php` images                             |
| `RepoName`           | `specsnl/project`                      | The `composer.json` name and the `source` of the rulesets in `.github/rulesets/` |
| `ComposerLicense`    | `MIT` (or `proprietary`)               | The license in `composer.json`                                                   |
| `IssueTracker`       | `github` (or `linear`)                 | The PR title scope: `#123` or `<IssuePrefix>-123`                                |
| `RepoVisibility`     | `public` (or `private`)                | `private` adds `.claude/settings.json` with the private plugin marketplace       |
| `IssuePrefix`        | `ACME`                                 | The Linear team key, when `IssueTracker` is `linear`                             |
| `Database`           | `postgres` (or `mariadb`, `mysql`)     | The database of the application and the tests                                    |
| `WebServer`          | `nginx` (or `frankenphp`)              | nginx with PHP-FPM, or FrankenPHP                                                |
| `AddBugSnag`         | `false`                                | Adds `bugsnag/bugsnag-laravel`                                                   |
| `AddFilament`        | `false`                                | Adds `filament/filament` with a dashboard panel                                  |
| `AddE2E`             | `false`                                | Playwright E2E tests, with a CI job that the ruleset for `main` requires         |

Most image versions are pinned once, under `computed` in `project.yml`. Dependabot keeps them up to date in the
generated project.

## Overview task commands

An overview of all Task commands:

```bash
$ task --list

task: Available tasks for this project:
* check:                  Run every check of the template, and those of the project rendered for every case in cases/
* cleanup:                Cleanup of almost all git gitignored files and untracked files
* test:                   Test the specs template
* update:                 Update the specs template
* validate:               Validate the specs template
* actions:lock:           Write .github/workflows/actions.lock, the commit of every action the workflows use
* check:case:*:           Render one case with its hooks and run the checks of the project, e.g. "task check:case:default"
* check:files:            Render every case without hooks, and check its JSON, YAML, TOML, GitHub workflows and links
* check:own:              Check the workflow and the README of the template itself
* cleanup:dry-run:        Display all files that are either ignored or untracked
* test:cleanup:           Cleanup specs template test files
* test:interactive:       Test the specs template interactively
```

Pass variables to `task test` after `--`, e.g. `task test -- --arg AddE2E=true`.

## Checks

```bash
task check                # everything below
task validate             # validate the template
task check:own            # check the workflow and the README of the template itself
task check:files          # render every case without hooks, and check its files (see below)
task check:case:default   # render one case with its hooks and run the project's own checks
```

A case is a values file in `cases/`; what it leaves out gets its default. CI runs every file in that directory, on
each pull request and every week, so a new case only needs a new file.

In each, `task check:case:<case>` runs `task up` and `task checkall`, builds the production PHP image and verifies the
lockfile of the actions, which needs `gh` and its extension; with `AddE2E` it also runs the Playwright tests. The
containers, volumes and images it makes have a Compose project name of their own and are removed afterwards. Without
OrbStack the ports of the project (8080, 8025 and the one of the database) have to be free.

`task check:files` checks the JSON, YAML, TOML and GitHub workflows, and the links between the Markdown files.

The images of the tools for `task check:own` and `task check:files` are in `compose.yml`, where Dependabot keeps them up
to date.

The ruleset for `main` requires the `CI gate` check: it fails when any other job does, and its name doesn't change with
the cases. The ruleset is in `.github/rulesets/`, but GitHub does not read it from there: import it under the
repository's Settings → Rules → Rulesets after changing it.

The workflow of this repository has a lockfile of its own, `.github/workflows/actions.lock`, apart from the one the
post-use hook writes in a new project. After changing a `uses:` in `.github/workflows/`, run `task actions:lock` and
commit the lockfile with it: the `Actions lockfile` job fails when they don't match. Dependabot updates both.

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
