# TestVibe affected-tests action

Runs only the TestVibe tests that cover the files a pull request changed, and writes the
result to the job summary — so the affected tests are listed on the PR itself.

It is a thin wrapper over one CLI call:

```bash
testvibe verify --git origin/<base> --wait --summary "$GITHUB_STEP_SUMMARY"
```

Everything the action adds is CI ergonomics: resolving the base ref from the event,
failing with a readable message when the checkout is shallow, finding the pull request of a
preview deployment, and distinguishing exit 3 ("we stopped waiting", no verdict) and exit 4
("nothing verified") from exit 1 ("a test failed").

Unlike a bare CLI call, the action **fails when nothing was verified** (`on-unmapped: fail`,
exit 4): a pull request no test covers does not get a green check. The CLI keeps `pass` as
its default so existing pipelines do not change.

## Requirements

- A TestVibe API key (paid plan), stored as a repository secret.
- `testvibe` CLI **0.7.0 or later** (the default `cli-version: latest` gets it). Older CLIs reject `--on-unmapped`, `--pr`, `--no-pr-comment` and `--junit`.
- A coverage map for the project (connect the app repository and run a coverage scan), or `run-everything-when-unmapped: true`.

## Usage

```yaml
name: Affected tests
on: pull_request

jobs:
  affected:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0            # verify --git needs the merge base

      - uses: testvibe/affected-tests@v1
        with:
          project: checkout-service
          api-key: ${{ secrets.TESTVIBE_API_KEY }}
```

### On a preview deployment (Vercel, Netlify)

[`examples/preview-deployment.yml`](examples/preview-deployment.yml) is a ready-to-copy
workflow: it triggers on `deployment_status`, runs the affected tests against
`github.event.deployment_status.environment_url`, finds the pull request that owns the
deployed commit, and lets TestVibe comment on it.

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `project` | `$TESTVIBE_PROJECT` | Project slug or id |
| `api-key` | — | **Required.** Always a secret, never inline |
| `server` | `https://testvibe.app` | Override for self-hosted |
| `base` | PR base branch | Falls back to `HEAD~1` outside a pull request |
| `url` | project default | Site URL override for this run |
| `wait` | `true` | `false` dispatches and reports nothing about the outcome |
| `timeout` | CLI default | Seconds for the whole job's wait |
| `run-everything-when-unmapped` | `false` | See below |
| `on-unmapped` | `fail` | `fail` exits 4 when nothing was verified; `pass` keeps the job green (the summary still says "Not verified") |
| `pr-comment` | `true` | TestVibe posts one verdict comment on the PR (edited in place), with a video link per test. Needs the TestVibe GitHub App |
| `pr` | from the event | PR number override. On `deployment_status` it is looked up from the deployed commit |
| `github-token` | `github.token` | Only used for that lookup (`pull-requests: read`) |
| `junit` | — | Path for a JUnit XML report (needs `wait`) — for Xray, Zephyr, or a test-report action |
| `cli-version` | `latest` | Pin for reproducibility |

## Why `run-everything-when-unmapped` defaults to off

When a changed file maps to no test, there are two honest options: report that, or run the
whole suite. Running everything turns an unmapped file into a surprise 26-minute job, and —
worse — produces a green check that reads as "this change is covered" when what actually
happened is "we ran unrelated tests".

The default reports it instead: the summary leads with **"Not verified: 0 tests ran"** and
lists the files nothing covers, and — with the default `on-unmapped: fail` — the job fails
with exit 4 so the PR does not show a green check for a change nothing tested.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Every affected test passed — or nothing was mapped and `on-unmapped: pass` (the summary says which) |
| 1 | An affected test failed |
| 3 | The wait ended before every run finished. **No verdict — not a failure.** Raise `timeout` |
| 4 | **Nothing verified** — 0 tests ran (empty diff, no coverage map, nothing mapped) and `on-unmapped: fail` |
