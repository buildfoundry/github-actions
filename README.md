# github-actions

Reusable [GitHub Actions](https://docs.github.com/en/actions/using-workflows/reusing-workflows) and composite actions for BuildFoundry repos.

Pin a tag (recommended) or `main`:

```yaml
uses: buildfoundry/github-actions/.github/workflows/node-quality.yml@main
```

For organization private repos, allow this repository under **Actions → General → Access**.

## Workflows

| Workflow | When to call it |
| --- | --- |
| [`node-quality.yml`](.github/workflows/node-quality.yml) | Lint, unit tests, production build |
| [`require-pr-branch.yml`](.github/workflows/require-pr-branch.yml) | Only `stage` (or another head) may PR into `main` |
| [`conventional-pr-title.yml`](.github/workflows/conventional-pr-title.yml) | Conventional Commits PR titles for semver |
| [`semantic-release.yml`](.github/workflows/semantic-release.yml) | Compute **x.x.x**, changelog, GitHub Release |
| [`deploy-cloudflare-pages.yml`](.github/workflows/deploy-cloudflare-pages.yml) | Deploy frontend to Cloudflare Pages |
| [`deploy-supabase.yml`](.github/workflows/deploy-supabase.yml) | `supabase db push` + Edge Functions |
| [`release-web.yml`](.github/workflows/release-web.yml) | Quality → release → frontend + backend |

## Composite actions

| Action | Purpose |
| --- | --- |
| [`actions/setup-node-npm`](actions/setup-node-npm/action.yml) | Node.js + `npm ci` with lockfile cache |

Reusable workflows reference the composite action as `buildfoundry/github-actions/actions/setup-node-npm@main` (not a relative path), because the checkout belongs to the **caller**.

## Example — protected `main`, develop on `stage`

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [stage, main]
  pull_request:
    branches: [main]
jobs:
  require-stage:
    uses: buildfoundry/github-actions/.github/workflows/require-pr-branch.yml@main
    with:
      allowed-head: stage
      protected-base: main
  quality:
    uses: buildfoundry/github-actions/.github/workflows/node-quality.yml@main
    with:
      working-directory: app
```

```yaml
# .github/workflows/pr-title.yml
name: PR title
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
    branches: [main]
permissions:
  pull-requests: write
jobs:
  title:
    uses: buildfoundry/github-actions/.github/workflows/conventional-pr-title.yml@main
    secrets: inherit
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: write
  issues: write
  pull-requests: write
  id-token: write
jobs:
  release:
    uses: buildfoundry/github-actions/.github/workflows/release-web.yml@main
    with:
      working-directory: app
      cloudflare-project: my-pages-project
    secrets: inherit
```

Keep a [semantic-release](https://github.com/semantic-release/semantic-release) config (`.releaserc.json`) in the **caller** so version assets (`CHANGELOG.md`, `package.json`) stay project-specific.

## Secrets and variables (caller)

| Name | Used by |
| --- | --- |
| `RELEASE_GITHUB_TOKEN` | Optional PAT/App token that can push tags and changelog commits to protected `main`. Falls back to `GITHUB_TOKEN`. |
| `CLOUDFLARE_API_TOKEN` | Pages deploy |
| `CLOUDFLARE_ACCOUNT_ID` | Pages deploy |
| `CLOUDFLARE_PAGES_PROJECT` | Optional; pass as `cloudflare-project` from the caller |
| `SUPABASE_ACCESS_TOKEN` | Backend deploy |
| `SUPABASE_PROJECT_ID` | Backend deploy |

Missing Cloudflare or Supabase secrets skip that deploy instead of failing the release.
