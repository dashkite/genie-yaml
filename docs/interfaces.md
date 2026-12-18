# Genie YAML Interfaces

This document defines the architectural boundaries for `@dashkite/genie-yaml`.
For task specifications, lifecycle details, and configuration options, read [Reference](reference.md) and [README](../README.md).

## Public Interface

The public interface exposes the Genie preset initializer, its registered Genie tasks and lifecycle hooks, and the `yaml` configuration block in `genie.yaml`.
Callers and configuration inputs at this boundary are untrusted.
Public entry points MUST validate preconditions and fail fast on contract violations.

- **Preset Module Export (`@dashkite/genie-yaml`)**:
  - `default` (`src/index.coffee`, exported for both `browser` and `node` conditions): Preset initializer invoked by the Genie preset loader with the `Genie` host API. Merges `Genie.get("yaml")` over default target definitions and registers the YAML compilation and cleanup tasks.
- **Genie Tasks & Lifecycle Hooks**:
  - [`yaml:build`](reference.md#yamlbuild): Runs `yaml:clean` as a prerequisite, expands target globs via `@dashkite/masonry-targets`, reads matched YAML sources through `@dashkite/masonry-hooks`, transforms YAML content with `@dashkite/masonry-yaml`, updates output file extensions to match each target preset, and writes compiled artifacts under `build/<target>`.
  - [`yaml`](reference.md#yaml): Task alias for `yaml:build`.
  - [`yaml:clean`](reference.md#yamlclean): Delegates output cleanup to Genie's `clean` task.
  - [`build`](reference.md#build) lifecycle hook: Attaches `yaml` to Genie's `build` lifecycle via `Genie.on("build", "yaml")`.
- **Configuration Surface (`genie.yaml`)**:
  - [`yaml.targets`](reference.md#yamltargets): Target map keyed by environment (`browser` and `node` by default) specifying `preset` output extensions (`"js"` by default) and source `glob` patterns (`src/**/*.yaml` and `test/**/*.yaml` by default).

## Internal Interfaces

Internal interfaces represent boundaries between internal modules within `@dashkite/genie-yaml`.
Callers at these boundaries are trusted.
Internal modules assume boundary contracts are satisfied and MUST NOT duplicate defensive runtime guards.

- **Default Configuration (`src/defaults.coffee`)**:
  - `default` (`defaults`): Static configuration object defining default `browser` and `node` target entries (`preset: "js"` and `glob: ["src/**/*.yaml", "test/**/*.yaml"]`) consumed by `src/index.coffee`.

## Boundary Evolution

Boundaries remain fluid during active development.
Authors MAY adjust public and internal boundaries provided they update the Contract Triad in lockstep:
1. Update Code: Add precondition validation when promoting an interface to public, or remove redundant defensive guards when demoting an interface to internal.
2. Update Tests: Add or update boundary rejection tests and behavioral assertions in `test/index.coffee`.
3. Update Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
