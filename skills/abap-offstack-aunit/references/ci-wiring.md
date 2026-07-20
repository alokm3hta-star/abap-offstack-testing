# CI wiring

The GitHub Actions workflow carries two jobs. `lint` runs abaplint static
analysis over `src/**`; `offstack-aunit` transpiles and runs the ABAP Unit tests
on Node. `offstack-aunit` declares `needs: lint`, so static analysis gates first,
then the tests.

## Greenfield vs merge

- **Greenfield (no CI):** drop `assets/workflows/abaplint.yml` at
  `.github/workflows/abaplint.yml`. It already carries both jobs.
- **Existing abaplint workflow:** do **not** overwrite it. Merge only the
  `offstack-aunit` job from `assets/workflows/offstack-aunit-job.yml` beside the
  existing `lint` job, and make sure the workflow triggers on `pull_request` (and
  push to `main`) so CI runs on PRs.

## Triggers and permissions

```yaml
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:      # run the gate on demand for any branch

permissions:
  contents: read
  checks: write           # lets abaplint push inline annotations via the Checks API
  pull-requests: write    # drop for strict least-privilege if no PR-comment step is added
```

## The two-step lint job (why it runs the CLI directly)

`abaplint/actions-abaplint` posts inline annotations but **never fails its own
job** — it exits 0 and records a separate "results" check-run that branch
protection cannot gate on. So the workflow runs abaplint **twice**:

1. `abaplint/actions-abaplint` (pinned to a commit SHA) — posts the inline
   annotations (nice PR UX).
2. `npx --yes @abaplint/cli@<version>` — runs the CLI directly so the **job**
   fails on lint errors. This job status (`abaplint (src/**)`) is the one branch
   protection should require.

Both the third-party action and the CLI are **pinned** (a commit SHA and a fixed
version, not `@main` / `@latest`) for reproducible, supply-chain-safe builds;
bump them deliberately (Dependabot can update a pinned SHA).

## The fork-PR guard

A pull request from a fork gets a read-only `GITHUB_TOKEN`, so the annotation
push would fail. The annotation step is therefore guarded to run only on pushes
and same-repo PRs:

```yaml
if: ${{ github.event_name == 'push' || github.event.pull_request.head.repo.full_name == github.repository }}
```

The direct-CLI enforcement step has no such guard, so fork PRs are still linted;
they just do not get the inline annotations.

## The off-stack job

```yaml
offstack-aunit:
  name: off-stack ABAP Unit (orchestration)
  runs-on: ubuntu-latest
  needs: lint
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-node@v7
      with: { node-version: '22' }
    - name: Install off-stack toolchain
      working-directory: test-offstack
      run: npm ci
    - name: Run off-stack ABAP Unit (transpiled, pinned dialect)
      working-directory: test-offstack
      run: npm test
```

`npm ci` installs strictly from the committed lockfile; `npm test` transpiles
(cloning `open-abap-core` at the pinned commit, excluding the real adapter and
compiling the shim) and then runs the tests, exiting non-zero on any assertion
failure. Local and CI run the identical command, so a local green is a faithful
preview of the CI result.

## The `abaplint.json` rule set

`assets/abaplint.json` is the tool's own `abaplint --default` output (185 rules,
`abaplint/deps` dependency) with **three** deliberate deviations. Do not
hand-invent rules; keep to the default plus these:

1. `local_variable_names`, `method_parameter_names`, `class_attribute_names` set
   to `false`. The raw `--default` *requires* Hungarian `L_`/`I_`/`R_` prefixes,
   which contradicts `no_prefixes` (kept on) and Clean ABAP's no-prefix stance;
   the unedited default cannot pass no-prefix code.
2. `method_length.statements` tightened from `100` to `20`. On a legacy-seeded
   repo, drop this rule's **severity** to `Warning` rather than relaxing the
   number, to preserve intent without blocking on day one.
3. `local_class_naming.test` set to `^LTC_.+$` (from the default `^LTCL_.+$`).
   Consequence: local test classes must be named `LTC_*`; a test named `LTCL_*`
   will be flagged. Adjust this regex if your convention differs.

Set `syntax.version.release` in this file to your target release and keep it equal
to `syntax_version` in `abap_transpile.json`.
