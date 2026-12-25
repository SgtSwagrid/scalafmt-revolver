<div align="center">
  <h1>🔫 Scalafmt Revolver</h1>
  <p>A GitHub tool to automatically fix <a href="https://scalameta.org/scalafmt/">Scalafmt</a> violations.</p>
</div>

## 💡 Overview

<br/>

> "Better to light a candle than curse the darkness." — William L. Watkinson

<br/>

Scalafmt is a popular linter for ensuring that Scala code lives up to project-dependent style rules,
and then automatically fixing it when it doesn't.
_Scalafmt Revolver_ provides Scalafmt with GitHub integration,
which includes automated correction of violations.

## ⬇️ Installation

### 1. Add the linter workflow

Create a new workflow definition in `.github/workflows/linter.yml`:

```yaml
# linter.yml

name: Linter
on:
  pull_request:
    branches: [ main ]
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  lint:
    uses: SgtSwagrid/scalafmt-revolver/.github/workflows/linter.yml@main
    secrets:
      GH_TOKEN: ${{ secrets.GH_TOKEN }}
```

Alternatively, to lint as a step of a job of your own, such as the one which builds your project,
use the action after checking out your repository with the token (see below):

```yaml
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ github.head_ref }}
          token: ${{ secrets.GH_TOKEN }}

      - name: Lint
        id: lint
        uses: SgtSwagrid/scalafmt-revolver@main
        with:
          token: ${{ secrets.GH_TOKEN }}
```

Its output `formatted` is `false` when a fix was needed, after which you may want to stop the job,
since the fix will be checked again by the run which it starts.

### 2. Create a Personal Access Token

In order for GitHub Actions to automatically commit fixes and manage pull requests,
you'll need a [Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) (PAT) with at least the following permissions in your repository:
- `Contents` with access `Read and write`.
- `Pull requests` with access `Read and write`.

> **Note:** Without a PAT, the built-in `GITHUB_TOKEN` can still create PRs and commits,
> but those commits won't trigger further CI workflows due to a GitHub limitation.
> As such, this isn't supported here.

You can manage your tokens [here](https://github.com/settings/personal-access-tokens).
Once created, add it as a repository secret named `GH_TOKEN` under:
> **Settings → Secrets and variables → Actions → New repository secret**

## 🔨 Usage

Once installed, the linter runs automatically on every push and pull request targeting the default branch.
No further configuration is required beyond having a `.scalafmt.conf` in your repository.
It runs the native image of the Scalafmt version which that names, so needs neither Java nor sbt,
and checks what `sbt scalafmtCheckRepo` would (in sbt-scalafmt 2.6.2 or later): every Scala file in your repository,
the build definition included (`*.sbt` and `project/*.scala`), other than those in a directory named `target` or beginning with a dot.
To leave anything else out, name it in `project.excludePaths` in your `.scalafmt.conf`.

If a formatting violation is detected:
- On a **pull request**, the fix is committed directly to the PR branch and the workflow passes.
  The commit names the author of the branch's last commit as its author, and `github-actions[bot]` as its committer,
  so that a tool which stops updating its branch once someone else has committed to it (as Scala Steward does) carries on.
- On a **push to main**, a new pull request is opened with the fix applied.

The workflow can also be triggered manually from the **Actions** tab using `workflow_dispatch`.

## 👁️ See also

- See [GitHub Graph](https://github.com/SgtSwagrid/github-graph) for a similar tool to duplicate files across multiple GitHub repositories.
- See [GitHub Rules](https://github.com/SgtSwagrid/github-rules) for a similar tool to define GitHub [rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) in-source.
- This project is configured by [GitHub Config](https://github.com/SgtSwagrid/github-config).
