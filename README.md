# lockfile-v13-tool-specifier

## Feature exercised

pnpm 12.30.1 (PR 19186) writes a project's `devEngines.runtime`
specifier as `tool:` (not `runtime:`) in the experimental v13
lockfile format. pnpm 12.30.0 (PR 19069) already wrote the package
key as `node@tool:<version>`. The v13 format
(`lockfileVersion: '13.0'`, opt-in via `lockfile.format: v13` in
`pnpm-workspace.yaml`) also differs structurally from v9:

- tab-indented JSON with trailing commas (valid YAML, still named
  `pnpm-lock.yaml`)
- `projects` map instead of `importers`
- one `packages` entry per version, dependencies inline, no
  `snapshots` section

Release: https://github.com/pnpm/pnpm/releases/tag/v12.30.1

Mend must parse this lockfile and treat `tool:` the same as
`runtime:`.

## Provisional format notice

The v13 format details are **provisional**. They are derived from
pnpm docs and unit-test snippets (see `lockfile-format.md`,
"Lockfile v13"), NOT from a fixture produced by a released pnpm.
Key order, whitespace, the exact `packages` entry shape for the
`node@tool:` runtime (the `variations` resolution block was carried
over from the v9 runtime entry), and how ordinary range deps are
written in `projects` are unverified. `pnpm install` was never run.

Integrity values are synthetic (deterministic SHA-512/256 of
`probe:<name>@<version>`, valid syntax, not the registry hashes).
Package names, versions and dependency edges are real. A real
`pnpm install --frozen-lockfile` would fail integrity checks.

## Project layout

| Project               | Tool entry                      | Registry deps            |
|-----------------------|---------------------------------|--------------------------|
| `.` (root)            | `devEngines.runtime` node `24.6.0` (exact) | chalk, is-odd, debug (dev) |
| `packages/range-tool` | `devEngines.runtime` node `^24.4.0` (range) | semver |

Lockfile `projects` entries for the tool:

```text
"."                    devDependencies  "node": "tool:24.6.0"
"packages/range-tool"  devDependencies  "node": {
                         "specifier": "tool:^24.4.0",
                         "version": "tool:24.6.0" }
```

Both resolve to the single package key `node@tool:24.6.0`.

Ordinary deps: `debug` is declared exactly (`4.3.7`) so it is a
plain version string in `projects`; `chalk`, `is-odd` and `semver`
are ranges so they are `{specifier, version}` maps.

## Expected dependency tree

Root project `.`:

- direct (prod): `chalk@4.1.2`, `is-odd@3.0.1`
- direct (dev): `debug@4.3.7`, `node` tool `24.6.0`
- `chalk@4.1.2` -> `ansi-styles@4.3.0` -> `color-convert@2.0.1`
  -> `color-name@1.1.4`
- `chalk@4.1.2` -> `supports-color@7.2.0` -> `has-flag@4.0.0`
- `is-odd@3.0.1` -> `is-number@6.0.0`
- `debug@4.3.7` -> `ms@2.1.3`

Workspace project `packages/range-tool` (`@probe/range-tool`):

- direct (prod): `semver@7.6.3` (no dependencies)
- direct (dev): `node` tool `24.6.0` (from range `tool:^24.4.0`)

Expectations:

- The tool is reported identically to a `runtime:`-spelled v9
  lockfile of the same manifest (version `24.6.0`, name `node`).
- `tool:` is not treated as an unknown protocol and the tool is not
  reported as a plain registry package with version `tool:24.6.0`.
- Dependencies come from `projects` and inline `packages`
  entries; no `snapshots` section exists.
- Total packages in lockfile: 12 (11 registry + 1 tool).

## Mend config

Bucket A - default-emit with `pnpm, node` pinned to
`pnpm: "12.30.1"`, `node: "24.6.0"` in `.whitesource`
(`scanSettings.versioning`). `configMode` is `AUTO` because no
`whitesource.config` ships. No additional dimensions added.

Resolver knowledge (UA `javascript.md`, section 6): the UA has a
`PnpmParserV13Impl` for lockfileVersion `13.x`. It parses content
starting with `{` with Jackson (`ALLOW_TRAILING_COMMA`), reads
workspaces from `projects`, reads children inline from `packages`,
and takes a direct's value as a plain version string (local
specifiers keep the `{specifier, version}` map). The UA doc does not
mention `tool:` / `runtime:` handling, so this probe is exploratory
for the tool specifier. Note: this probe writes range deps as
`{specifier, version}` maps (per `lockfile-format.md`); if the UA
only expects a plain string there, that is a finding.

## Validation notes

- `validate_package_json.py`: both manifests valid.
- `shared/scripts/validate_lockfile.py`: reports "missing
  `lockfileVersion:`" for this file. This is a validator
  limitation (its pnpm check is a line-start block-YAML regex, so
  it cannot recognise tab-indented v13 JSON), not a probe defect.
  The file was verified separately as parseable JSON (after
  stripping trailing commas) with every dependency reference
  resolving to a `packages` key.

## Sibling pair (optional)

A `runtime:`-spelled v9 lockfile of the same manifests would form
a version-variation pair for `tool:` / `runtime:` equivalence.
