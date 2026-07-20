# Setup and dialect pinning

## Why a runner instead of the plain CLI

The `@abaplint/transpiler-cli` `abap_transpile` command hard-codes its parse
dialect to `Release.Newest` — a permissive sentinel that accepts syntax from any
release. That is fine for a quick transpile, but it means the off-stack parse can
silently accept constructs your on-stack ATC / abaplint gate (pinned to a real
SAP_BASIS release) would reject. The two gates then disagree.

`run.mjs` closes that gap. It builds the `@abaplint/core` `Registry` explicitly at
a chosen dialect:

```js
const version = Version[CFG.syntax_version ?? "Newest"];
const config  = Config.getDefault(version);
const reg     = new Registry(config);
```

`syntax_version` is read from `abap_transpile.json`, so the runner itself stays
generic across repositories and only the config carries the per-repo choice.

## `abap_transpile.json` fields

```json
{
  "syntax_version": "v816",
  "input_folder": ["../src", "shim", "ddic"],
  "exclude_filter": ["/src/REPLACE_WITH_SHIMMED_ADAPTER\\.clas\\."],
  "output_folder": "build",
  "libs": [ { "folder": "/vendor-open-abap-core", "files": "/src/**" } ],
  "write_unit_tests": true,
  "options": {
    "ignoreSyntaxCheck": false,
    "addFilenames": true,
    "addCommonJS": true,
    "unknownTypes": "compileError"
  }
}
```

| Field | Meaning |
|---|---|
| `syntax_version` | An `@abaplint/core` `Version` key (e.g. `v816` for SAP_BASIS 816 / S/4HANA 2025). **Must match** the repo-root `abaplint.json` `syntax.version.release`. |
| `input_folder` | Source roots fed to the transpiler: the repo `src` (via `../src`), the local `shim/`, and the local `ddic/` fixtures. |
| `exclude_filter` | Case-insensitive regexes; each names the **real** adapter class file to exclude so its shim stands in. Anchor on `/src/` so it drops the real class, not the shim. |
| `libs` | The standard-library dependency (open-abap-core), added as dependencies, not compiled objects. |
| `options.unknownTypes` | `compileError` makes a missing DDIC type fail loudly rather than being silently invented. See `ddic-fixtures.md`. |

## Picking the dialect

Set `syntax_version` to the `@abaplint/core` `Version` key for your target
release. If the repo has no `abaplint.json` yet, add one first (greenfield path in
the main skill) and choose the SAP_BASIS / release you build against; then set
both files to the same release so the static gate and the off-stack parse agree.

An unknown key throws immediately with a clear message, so a typo never degrades
silently to the permissive default.

## The lockfile rule — commit it, do not regenerate per repo

`package-lock.json` ships in the scaffold and is copied verbatim. It is committed
alongside `package.json` so that `npm ci` — used by **both** the local run and the
CI job — is reproducible out of the box. `npm ci` fails hard without a committed
lockfile (`npm ci can only install with an existing package-lock.json`), so there
is deliberately no per-repo `npm install`-then-commit step.

Regenerate the lockfile only when the pinned `devDependencies` in `package.json`
change:

```bash
cd test-offstack
npm install --package-lock-only   # rewrites the lockfile, no on-disk node_modules
```

## What the runner writes

Into `build/`: one `.mjs` per transpiled object, plus the generated `index.mjs`
(the ABAP Unit runner entry point), `init.mjs`/`_init.mjs` (initialisation), and
`_top.mjs` (binds the `@abaplint/runtime` ABAP global). `npm test` runs
`node run.mjs && node build/index.mjs`; the second command executes the tests and
exits non-zero on any assertion failure.
