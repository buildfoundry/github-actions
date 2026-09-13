# github-actions

Reusable **composite actions** (use in any job, any project) and optional **workflow wrappers**.

Pin `main` or a tag:

```yaml
- uses: buildfoundry/github-actions/actions/deploy-cloudflare-pages@main
```

For organization private repos: **Actions → General → Access**.

## Composite actions (the components)

Use these from any repository. Pass tokens as inputs (not repo-specific secret names).

| Action | What it does |
| --- | --- |
| [`actions/setup-node-npm`](actions/setup-node-npm/action.yml) | Node.js + `npm ci` with lockfile cache |
| [`actions/deploy-cloudflare-pages`](actions/deploy-cloudflare-pages/action.yml) | Build (optional) and publish to **Cloudflare Pages** or a **Worker** (`platform: workers`) |
| [`actions/deploy-supabase`](actions/deploy-supabase/action.yml) | `supabase db push` + Edge Functions |
| [`actions/semantic-release`](actions/semantic-release/action.yml) | Semver **x.x.x**, changelog, GitHub Release |
| [`actions/require-pr-branch`](actions/require-pr-branch/action.yml) | Only `stage` (or another head) may PR into `main` |

Cloudflare and Supabase deploys **skip** when credentials are empty, unless you set `fail-if-unconfigured: true`.

### Cloudflare Pages — any project

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: buildfoundry/github-actions/actions/deploy-cloudflare-pages@main
        with:
          api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          project-name: my-pages-project
          working-directory: .          # folder with package.json / wrangler.toml
          dist-path: dist
          build: "true"                 # "false" if dist is already built
          platform: pages               # or "workers" for wrangler deploy
```

For a Worker that already exists in the dashboard (static assets, `wrangler.toml` `[assets]`), set `platform: workers`. The Worker **name** in `wrangler.toml` must match. Token needs **Account → Workers Scripts → Edit**.

### Supabase — any project

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: buildfoundry/github-actions/actions/deploy-supabase@main
        with:
          access-token: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
          project-id: ${{ secrets.SUPABASE_PROJECT_ID }}
          working-directory: .          # folder that contains supabase/
```

## Workflows (optional job wrappers)

Same components, as `workflow_call` jobs — useful when you want a one-liner job. Prefer the **actions** when you compose several pieces yourself.

| Workflow | Wraps |
| --- | --- |
| [`node-quality.yml`](.github/workflows/node-quality.yml) | Lint, test, and build as **parallel jobs** (not a single action) |
| [`conventional-pr-title.yml`](.github/workflows/conventional-pr-title.yml) | Conventional Commits PR titles |
| [`require-pr-branch.yml`](.github/workflows/require-pr-branch.yml) | `require-pr-branch` action |
| [`promote-branch-pr.yml`](.github/workflows/promote-branch-pr.yml) | Open a PR from `stage` (or another head) into `main` when the head is ahead |
| [`auto-merge-aged-pr.yml`](.github/workflows/auto-merge-aged-pr.yml) | Merge that PR with a merge commit after it has been open long enough, unless it is labelled to hold |
| [`semantic-release.yml`](.github/workflows/semantic-release.yml) | `semantic-release` action |
| [`deploy-cloudflare-pages.yml`](.github/workflows/deploy-cloudflare-pages.yml) | `deploy-cloudflare-pages` action |
| [`deploy-supabase.yml`](.github/workflows/deploy-supabase.yml) | `deploy-supabase` action |

Keep [semantic-release](https://github.com/semantic-release/semantic-release) config (`.releaserc.json`) in the **caller**.

### Daily promotion and delayed merge

Callers schedule these. Cron only runs from the repository default branch.

```yaml
# .github/workflows/daily-stage-pr.yml
name: Daily stage PR
on:
  schedule:
    - cron: "0 22 * * *"   # 22:00 UTC
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: write
jobs:
  promote:
    uses: buildfoundry/github-actions/.github/workflows/promote-branch-pr.yml@main
    secrets:
      token: ${{ secrets.RELEASE_GITHUB_TOKEN }}
    with:
      head: stage
      base: main
      title: "chore(internal): promote stage"
```

```yaml
# .github/workflows/auto-merge-aged-pr.yml
name: Auto-merge aged stage PR
on:
  schedule:
    - cron: "30 22 * * *"
  workflow_dispatch:
permissions:
  contents: write
  pull-requests: write
jobs:
  merge:
    uses: buildfoundry/github-actions/.github/workflows/auto-merge-aged-pr.yml@main
    secrets:
      token: ${{ secrets.RELEASE_GITHUB_TOKEN }}
    with:
      min-age-hours: 48
      hold-labels: |
        in progress
        may contain a bug
        do not merge
```

Use a PAT or GitHub App token (`RELEASE_GITHUB_TOKEN`) as a **repository** secret so CI runs on the opened PR. Scheduled jobs do not see `production`-only secrets. If that token is missing or rejected, the workflow token is used instead; those PRs will not trigger CI. Enable **Allow GitHub Actions to create and approve pull requests**, **Allow auto-merge**, and **Allow merge commits**. Label a PR `in progress`, `may contain a bug`, or `do not merge` (or mark it draft) to hold it.

## Compose in your repo

Do not call a combined “release everything” workflow. Wire the pieces in the project:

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
jobs:
  quality:
    uses: buildfoundry/github-actions/.github/workflows/node-quality.yml@main
    with:
      working-directory: app
  version:
    needs: quality
    uses: buildfoundry/github-actions/.github/workflows/semantic-release.yml@main
    secrets: inherit
  deploy-frontend:
    needs: [quality, version]
    if: needs.version.outputs.published == 'true' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: buildfoundry/github-actions/actions/deploy-cloudflare-pages@main
        with:
          api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          project-name: ${{ vars.CLOUDFLARE_PAGES_PROJECT }}
          working-directory: app
          version: ${{ needs.version.outputs.version }}
  deploy-backend:
    needs: [quality, version]
    if: needs.version.outputs.published == 'true' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: buildfoundry/github-actions/actions/deploy-supabase@main
        with:
          access-token: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
          project-id: ${{ secrets.SUPABASE_PROJECT_ID }}
```

## Caller secrets

| Input on the action | Typical secret / variable |
| --- | --- |
| `github-token` | `RELEASE_GITHUB_TOKEN` or `GITHUB_TOKEN` |
| `api-token` / `account-id` | `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` |
| `project-name` | `CLOUDFLARE_PAGES_PROJECT` (variable) |
| `access-token` / `project-id` | `SUPABASE_ACCESS_TOKEN` / `SUPABASE_PROJECT_ID` |
