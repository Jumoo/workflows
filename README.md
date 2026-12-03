# Jumoo shared workflows

Reusable GitHub Actions workflows for Jumoo's Umbraco package repos. Each package repo
keeps a short caller file that owns the triggers and names its project; the steps live
here, so a change is made once instead of on every repo and branch.

Public so that public and private repos, under any owner, can call it. Nothing in here
is secret: secrets come from the calling repo.

## Workflows

| File | Does |
| --- | --- |
| `dotnet-build.yml` | Builds and tests the package project on non-draft PRs, nightly on each changed `{version}/main`, and on demand. Scans NuGet and npm dependencies: a PR fails if it adds a high or critical advisory. |

## Calling it

`.github/workflows/dotnet-build.yml` in the package repo:

```yaml
name: Build

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    branches: ["main", "*/main"]
    paths-ignore:
      - "**.md"
  schedule:
    - cron: "17 3 * * *"
  workflow_dispatch:

# event_name keeps the nightly dispatcher out of the group of the build it dispatches.
concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

permissions:
  actions: write # the nightly job dispatches this workflow on each changed branch
  contents: read

jobs:
  build:
    uses: Jumoo/workflows/.github/workflows/dotnet-build.yml@v1
    with:
      package_project: ./src/Jumoo.Foo/Jumoo.Foo.csproj
      client_folder: ./src/Jumoo.Foo/Client # leave out if there's no client
      # client_format: true                 # if package.json has a "format" script
      # test_project: ./tests/Jumoo.Foo.Tests/Jumoo.Foo.Tests.csproj
```

### Repos that build more than one project

All optional; leave them out and the build is as above.

| Input | Use |
| --- | --- |
| `projects` | More projects or a CI solution, one per line, restored, built and scanned in order after `package_project` (which can then be left out). |
| `client_folders` | More client folders, one per line. |
| `test_projects` | More test projects, or a solution, one per line. |
| `locked_mode: false` | Repos without `packages.lock.json` files. |
| `runs_on: windows-latest` | Only if the build needs Windows: it bills at twice the Linux rate. |
| `setup_node: true` | A csproj that builds its own client during `dotnet build`. |
| `post_build` | A bash command run after the build and tests, for a repo-specific check (uSync runs its schema generator). |
| `build_action: true` | The repo has its own `./.github/actions/build-and-test` composite action, shared with its `prerelease.yml` and `release.yml`. That action does the build (with `collect-coverage`, and `check-format` when `client_format` is set); this workflow adds the vulnerability scan. `projects` still names what to scan, `client_folder(s)` what to `npm audit`. Used by uSync.Complete and Jumoo.Processing. |

```yaml
    with:
      projects: |
        ./uSync.Hangfire/uSync.Hangfire.csproj
        ./uSync.Complete.Hangfire/uSync.Complete.Hangfire.csproj
      locked_mode: false
```

Keep the caller's triggers as above even if they look broader than needed. Triggers
can't move into the shared workflow, so the decisions (skip drafts, which job runs on
which event) are made here, and the caller rarely has to change.

## Versions

Callers use `@v1`, a tag that we move forward. To release a change:

1. Merge it to `main`.
2. Try it on one repo by pointing a PR's caller at `@main`.
3. Move the tag: `git tag -f v1 && git push -f origin v1`.

A breaking change to the inputs gets `v2`, and callers move over when they're next touched.
