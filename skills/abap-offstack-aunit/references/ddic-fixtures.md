# DDIC fixtures

The transpiler needs a definition for every DDIC type on the tested path — data
elements, structures, table types. On-stack these live in the Data Dictionary;
off-stack you supply the **minimum** set as abapGit-serialised XML in
`test-offstack/ddic/`. You supply only what the tested path touches, not the
adapter's full data model (the adapter is shimmed away).

## Fail loud, discover iteratively

Keep `"unknownTypes": "compileError"` in `abap_transpile.json`. A missing DDIC
type then **fails the transpile with the type named**, rather than being silently
invented. The workflow is:

1. Run `npm test`.
2. The transpile reports the first unresolved type.
3. Add a minimal fixture for it in `ddic/`.
4. Repeat until the transpile is clean and the tests run.

This is deliberately iterative: you converge on exactly the fixtures the tested
path needs, and nothing more.

## Minimal shapes

Author domain-less fixtures — enough structure for the transpiler, no domain
attachments.

### Data element (`.dtel.xml`, `DD04V`)

Set the primitive typing directly and omit the domain (`DOMNAME` empty):

- `DATATYPE` — e.g. `CHAR`, `NUMC`, `DEC`.
- `LENG` and `OUTPUTLEN` — the length.
- no `DOMNAME`.

### Table type (`.ttyp.xml`, `DD40V`)

For a standard table of a structure:

- `ROWKIND` = `S` (row is a structure)
- `DATATYPE` = `STRU`
- `ACCESSMODE` = `T` (standard table)
- `KEYDEF` = `D` (default key)
- `KEYKIND` = `N`

Structures (`.tabl.xml`) referenced by the path are supplied the same way — only
the fields the test path reads or writes.

## Keep fixtures generic

Fixtures are test scaffolding, not documentation of any particular system. Name
them for their role on the tested path and keep them free of any customer-specific
identifiers; a fixture set that names a real business object couples the test
harness to one estate for no benefit. If a fixture starts to look like a copy of a
real data model, it is doing more than the tested path needs — trim it back to the
fields under test.
