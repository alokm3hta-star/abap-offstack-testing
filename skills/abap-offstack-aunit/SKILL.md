---
name: abap-offstack-aunit
description: Bootstrap off-stack ABAP Unit testing plus an abaplint static-analysis gate onto an abapGit-serialised ABAP repository, with no live SAP system. Use when you need to run a repo's existing ABAP Unit tests in CI (GitHub Actions) by transpiling serialised ABAP to JavaScript with the abaplint transpiler and open-abap-core and executing them on Node. Covers pinning the transpiler parse dialect to a specific SAP_BASIS release (e.g. v816) via a small programmatic runner because the transpiler CLI cannot pin it; breaking a class-under-test free of heavy DDIC drag with a shim or factory seam (factory-first only at exactly one production call site, otherwise shim-first); authoring minimal domain-less DDIC fixtures (data elements as DD04V, table types as DD40V) with unknownTypes=compileError for fail-loud discovery; a reproducible npm ci committed-lockfile setup; and wiring the off-stack unit-test job beside the abaplint lint job (needs: lint) on every push and pull request. Triggers on "off-stack ABAP Unit", "transpiled ABAP Unit on Node", "abaplint transpiler CI", "run ABAP tests without a SAP system", "ABAP GitHub Actions unit tests", "abaplint new-repo bootstrap". Scope boundary is load-bearing: it verifies orchestration and pure-ABAP logic only; any class calling classic BAPIs, the database, or HTTP is shimmed and remains an on-stack ATC + ABAP Unit concern, and an off-stack green is CI-grade provenance, not an in-system verification.
---

# Off-stack ABAP Unit + abaplint CI bootstrap

Stand up two CI gates on an abapGit-serialised ABAP repository, running entirely
on GitHub Actions with **no live SAP system**:

1. **abaplint** — static analysis over `src/**` (the de-facto community ABAP linter).
2. **off-stack ABAP Unit** — the repo's existing ABAP Unit tests, transpiled to
   JavaScript with the abaplint transpiler and `open-abap-core`, and executed on Node.

Both are grounded entirely in open-source tooling (abaplint and open-abap are
MIT, by Lars Hvam and the open-abap organisation) plus GitHub Actions. Nothing in
this skill requires a provisioned SAP system, an ADT connection, or any
proprietary component.

## When to use this skill

- You maintain ABAP in an **abapGit-serialised** Git repository (`.clas.abap`,
  `.clas.xml`, etc.) and want CI to catch regressions before a human pulls the
  change back on-stack.
- You want to run **existing ABAP Unit tests without a live SAP system** — on a
  laptop or in a headless pipeline.
- You are bootstrapping CI onto a **greenfield** ABAP repo, or adding off-stack
  tests **beside an existing** abaplint workflow.
- You need the parse dialect of the off-stack run to match the on-stack
  ATC/abaplint dialect (a specific SAP_BASIS release), not a permissive default.

Do **not** reach for this to verify code that talks to the database, classic
BAPIs, or HTTP; those are shimmed out and remain an on-stack concern (see
**Scope boundary** below).

## Prerequisites

- The ABAP is **serialised into the repo by abapGit** (this skill does not
  serialise; that is a human action inside the SAP system).
- **Node.js 22+** and **npm** available locally and in CI.
- A **GitHub Actions** repository (the CI wiring targets Actions; the local
  workflow is plain `npm`).

## How it works

The runner (`run.mjs`) constructs an `@abaplint/core` `Registry` at a **pinned
dialect**, feeds it `src/**` (minus the excluded real adapter) plus `shim/` and
`ddic/`, adds `open-abap-core` as the standard-library dependency, transpiles,
and writes a Node-executable test index. `npm test` then runs that index; any
ABAP Unit assertion failure exits non-zero and fails the job.

The runner exists rather than the plain `abap_transpile` CLI because the CLI
hard-codes its parse dialect to a permissive sentinel and exposes no
version pin; the runner reads `syntax_version` from `abap_transpile.json` so the
off-stack parse reads the **same** dialect as the static gate. See
[references/setup-and-dialect-pinning.md](references/setup-and-dialect-pinning.md).

## Steps

### 1. Choose greenfield vs existing

- **Greenfield (no CI at all):** copy `assets/abaplint.json` to the repo root
  (set `syntax.version.release` to your target release, e.g. `v816`) and
  `assets/workflows/abaplint.yml` to `.github/workflows/abaplint.yml`. It already
  carries **both** the `lint` and `offstack-aunit` jobs.
- **Existing abaplint workflow:** leave it. Confirm its dialect, then merge only
  the `offstack-aunit` job from `assets/workflows/offstack-aunit-job.yml` beside
  the existing `lint` job.

### 2. Create `test-offstack/`

Copy `assets/test-offstack/` into the repo. It holds the generic runner,
the per-repo config, the pinned `package.json`, and the committed
`package-lock.json`. Append `assets/gitignore-snippet` to the repo `.gitignore`.

### 3. Make the three per-repo judgement calls

No template can make these; each is documented in a reference file.

| Judgement call | What to decide | Reference |
|---|---|---|
| **Dialect** | Set `syntax_version` in `abap_transpile.json` to match the repo-root `abaplint.json` (e.g. `v816`). | [setup-and-dialect-pinning.md](references/setup-and-dialect-pinning.md) |
| **Shim vs factory** | For each collaborator a class-under-test drags in via `NEW`, decide the isolation seam: factory-first only when there is exactly one production call site, otherwise shim-first. Add each shimmed class to `exclude_filter`. | [cut-isolation-shim-vs-factory.md](references/cut-isolation-shim-vs-factory.md) |
| **DDIC fixtures** | Supply only the data elements / table types on the tested path as abapGit-serialised XML in `ddic/`. `unknownTypes: "compileError"` fails loudly on a missing one. | [ddic-fixtures.md](references/ddic-fixtures.md) |

### 4. Run it locally

```bash
cd test-offstack
npm ci        # installs strictly from the committed lockfile
npm test      # transpile, then run the tests on Node; exit 0 = all passed
```

### 5. Confirm CI

The identical `npm ci && npm test` runs as the `offstack-aunit` job after the
`lint` job (`needs: lint`) on every push to `main` and every pull request. A red
job blocks the PR. Wiring details, least-privilege token, and the fork-PR guard:
[references/ci-wiring.md](references/ci-wiring.md).

## Reference files

| Reference | Contents |
|---|---|
| `references/setup-and-dialect-pinning.md` | The runner, `abap_transpile.json` fields, why the CLI cannot pin the dialect, and the `npm ci` committed-lockfile rule. |
| `references/cut-isolation-shim-vs-factory.md` | The decision rule for breaking DDIC drag: when to shim, when to introduce a factory seam, and how each maps to `exclude_filter` + `shim/`. |
| `references/ddic-fixtures.md` | Authoring minimal domain-less DDIC fixtures (DD04V data elements, DD40V table types) and the `compileError`-driven discovery loop. |
| `references/ci-wiring.md` | The GitHub Actions workflow: `lint` + `offstack-aunit` jobs, `needs: lint`, permissions, the fork-PR annotation guard, and greenfield-vs-merge. |

## Assets

The copyable scaffold under `assets/`:

| Asset | Copy to (in target repo) | Repo-specific? |
|---|---|---|
| `assets/test-offstack/run.mjs` | `test-offstack/run.mjs` | No — generic; dialect read from config |
| `assets/test-offstack/package.json` | `test-offstack/package.json` | Only the `name` field |
| `assets/test-offstack/package-lock.json` | `test-offstack/package-lock.json` | No — committed verbatim for reproducible `npm ci` |
| `assets/test-offstack/abap_transpile.json` | `test-offstack/abap_transpile.json` | **Yes** — `syntax_version`, `exclude_filter`, input folders |
| `assets/test-offstack/README.md` | `test-offstack/README.md` | Fill the shimmed-adapter name |
| `assets/gitignore-snippet` | append to repo `.gitignore` | No |
| `assets/workflows/abaplint.yml` | `.github/workflows/abaplint.yml` (greenfield only) | Set the release in `abaplint.json` |
| `assets/workflows/offstack-aunit-job.yml` | merge into an existing `.github/workflows/abaplint.yml` | No |
| `assets/abaplint.json` | repo root (greenfield only) | Set `syntax.version.release` |

You also create two folders by hand in the target repo:

- `test-offstack/shim/` — empty, same-named fake(s) of each excluded adapter class.
- `test-offstack/ddic/` — the minimal DDIC fixtures for the tested path.

## Scope boundary (load-bearing)

This gate verifies **orchestration and pure-ABAP logic only**: sequence,
commit-once, rollback, guard and duplicate branches — anything the transpiler
faithfully reproduces. Any class that calls classic BAPIs, the database, or HTTP
is replaced by an empty **shim** so the transpile resolves without dragging its
DDIC in; the shim is never executed, and the real adapter stays an **on-stack ATC
+ ABAP Unit** concern.

An off-stack green is **CI-grade provenance, not an in-system verification**.
In-system ABAP Unit and ATC remain outstanding until a human performs an abapGit
pull and an on-system run. Never present "the tests pass off-stack" as "the tests
pass, full stop."

## Attribution

- **abaplint** (`@abaplint/core`, `@abaplint/transpiler`, `@abaplint/runtime`,
  `@abaplint/cli`) and **open-abap-core** are MIT-licensed open-source projects by
  Lars Hvam and the open-abap organisation. `run.mjs` clones `open-abap-core` at a
  pinned commit at build time; it is not vendored into this skill.
- `assets/abaplint.json` derives from `abaplint --default` with three documented
  deviations described in `references/ci-wiring.md`.
- This skill and its scaffolding are licensed Apache-2.0 (see the repository
  `LICENSE`).
