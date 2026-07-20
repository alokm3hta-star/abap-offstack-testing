# CUT isolation: shim vs factory

The off-stack transpile can only compile ABAP it can fully resolve. A
class-under-test (CUT) that instantiates a heavy adapter — one that drags in
database access, classic BAPIs, HTTP, or the large DDIC structures those need —
cannot be transpiled as-is, because those types are not present off-stack. You
break that drag at a seam. There are two seams; pick per the rule below.

## The two seams

### Shim (default)

Replace the real adapter with an **empty, same-named** class that satisfies the
compiler and is never executed. Concretely:

1. Add the real adapter's file to `exclude_filter` in `abap_transpile.json`,
   anchored on `/src/` so only the real class is dropped:
   `"/src/ZCL_MY_ADAPTER\\.clas\\."`.
2. Drop an empty `ZCL_MY_ADAPTER.clas.abap` (and its `.clas.xml`) into
   `test-offstack/shim/`. It declares the same public methods with empty bodies.

The transpile now resolves the CUT against the shim; the tests exercise the CUT's
orchestration and never enter the adapter. This is the default because it needs no
change to production source.

### Factory seam

Introduce (or use an existing) factory that the CUT calls to obtain the adapter,
and have the test inject a double. Prefer this **only** when the CUT has exactly
**one** production call site that constructs the adapter, so the seam is a clean,
low-risk edit. With more than one call site (or zero), the edit spreads or is
pointless, and shimming is the safer, smaller move.

## The decision rule

> Factory-first only when the CUT constructs the collaborator at **exactly one**
> production call site. Otherwise — including zero call sites — **shim-first**.

Rationale: the factory seam changes production code, so it must earn its keep with
a single, obvious insertion point; the shim changes only the test harness and is
therefore the default when the seam is not clean.

## Mapping each choice to the config

| Choice | `exclude_filter` | `shim/` | Production source |
|---|---|---|---|
| **Shim** | add the real adapter | add an empty same-named class | unchanged |
| **Factory** | usually none (the CUT compiles once the double is injected) | test double lives with the tests | one call site routes through the factory |

## Anchoring gotcha

`exclude_filter` regexes are matched against the full path. If you write
`"ZCL_MY_ADAPTER\\.clas\\."` without the `/src/` anchor, it matches **both** the
real class under `src/` **and** the shim under `shim/`, so the compiler loses the
stand-in too and the transpile fails with the type unresolved. Always anchor the
exclude on `/src/`.
