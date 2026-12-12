# AGENTS.md

This file applies to the entire repository. These guidelines reflect the existing code, workflows, and Git history. Recheck the current files and local Git records before relying on version numbers, branch status, or CI configuration.

## Required collaboration rules

- Check the working tree and staging area before editing. Reread the relevant section before editing it again, and preserve changes made by the user or other tools. Use the file's supported comment syntax for TODOs. JSON does not support comments; document the file, location, and disagreement in a nearby Markdown file instead.
- Keep changes focused on the task and follow the surrounding style. Avoid unrelated repository-wide formatting, dependency upgrades, or refactoring of the generation logic.

## Project purpose and code map

SwapSort is a Julia sorting network package for small collections of individual arguments and tuples. Its runtime dependencies are `JSON` and `Unroll`. Network data comes from the MIT-licensed [SorterHunter](https://github.com/bertdobbelaere/SorterHunter) project.

| Path | Responsibility |
| --- | --- |
| `src/SwapSort.jl` | Module entry point, exports, public API documentation, and the loop that generates and registers sorting functions |
| `src/core.jl` | `@makesorter` reads JSON and generates functions; `@registersorter` registers public API dispatch methods |
| `src/utils.jl` | `min_max` with `lt` and `by` support, plus expression-building helpers |
| `src/consts.jl` | All networks in `SORTERS`, default networks in `BESTSIZE`, length constants, and the data directory |
| `src/Sorters/` | `Sort_N_L_D.json` network data used as input for function generation |
| `scripts/consts.jl` | Scans filenames and prints network lists to help maintain `src/consts.jl` |
| `test/runtests.jl` | Aqua checks and tests for all internal networks and both public APIs |
| `docs/` | Separate Julia environment, Documenter configuration, API documentation, and executable benchmarks |
| `.github/workflows/` | Testing, documentation builds and deployment, and release automation |

Preserve the following public behavior:

- `swapsort(a...; lt=isless, by=identity)` currently supports 1 to 64 arguments through the imported upstream networks. A single argument is returned directly; multiple arguments produce a sorted tuple.
- `tuplesort(t::Tuple; lt=isless, by=identity)` currently supports tuples of 1 to 64 elements through the same networks and returns a tuple. Keep the two APIs distinct to avoid ambiguity between a single tuple argument and multiple elements to sort.
- The current 64-element upper bound is inherited from the upstream network data used by this checkout. Extend coverage as larger upstream networks become available; do not treat 64 as a project-imposed limit.
- `lt` and `by` have the corresponding meanings from `Base.sort`. Mixed types are supported; avoid unintentionally narrowing accepted argument types.
- There are currently no sorting methods for empty inputs and no dedicated vector sorting API. Adding either would change the public API.
- Internal functions are named `swapsortN_L_D`. Default dispatch uses `BESTSIZE`, which selects networks with the fewest comparators. A smaller depth does not automatically make a network the default.

## Network data and generated code

- Reuse data in `src/Sorters/` and the existing macros. Before updating networks, check [SorterHunter](https://github.com/bertdobbelaere/SorterHunter) and its [network list](https://bertdobbelaere.github.io/sorting_networks.html). Record the source commit or specific network link and preserve license information.
- Triples use the order `(N, L, D)`: `N` is the input count, `L` is the comparator count, and `D` is the network depth. Some test variables have been named `(N, D, L)`; determine their meaning from the data, filenames, and generation logic.
- Filenames, JSON fields `N`/`L`/`D`, and `SORTERS` entries must agree. Channel indices in `nw` start at **0**. There must be `L` comparators, with channels in `0:N-1`. Do not add 1 to match Julia indexing or arbitrarily reorder comparators.
- Keep `SORTERS` and `BESTSIZE` consistent when adding or removing networks. Every supported input count must retain a default network that belongs to `SORTERS` and has the smallest `L`. Continue deriving both length constants with `length`.
- Use `scripts/consts.jl` to assist updates. Run it from the repository root with `Scanf`, which is listed in `[extras]`. It only prints two arrays; it neither writes files nor generates a complete `src/consts.jl`. Review its output before updating the constants, preserving docstrings and `MAINPATH`. Do not add `Scanf` as a runtime dependency merely to run the script.
- Multiple networks with different size/depth tradeoffs may coexist for the same input count. Before removing an old network, check its distinct uses and references in constants, tests, documentation, and internal function calls.
- `@makesorter` reads data and builds functions during macro expansion; `@registersorter` handles dispatch. Consider the expansion module, variable scope, keyword forwarding, and generated method names when editing them. Avoid bypassing this process with duplicate handwritten sorting functions.

## Language, Julia style, and dependencies

- **English is the official language of this project.** Write repository documentation, including `AGENTS.md`, comments, docstrings, commit messages, and pull request descriptions in English.
- Check Base, the standard library, and existing dependencies before adding a dependency. Distinguish runtime dependencies, test dependencies, and documentation dependencies in `docs/Project.toml`. Keep plotting and benchmarking packages out of the core module.
- The root `Manifest.toml` and `test/debug.jl` are ignored local environment or debugging files. Do not force them into commits or use the debug file as the official test entry point.

## Commit, branch, and release practices

The following practices reflect Git history and the maintainer's conventions:

- For updates that follow upstream sorting networks, copy the corresponding upstream commit subject verbatim and use the URL of that upstream commit as the commit body.
- Other commit subjects are generally short English descriptions of the concrete change. Conventional Commits have not been used consistently.
- Dependency maintenance has used `dependabot/...` and `compathelper/...` branches. `gh-pages` contains generated documentation. Keep ordinary source development out of these branches.
- Release tags include `v1.0.0`, `v1.0.1`, `v1.1.0`, `v1.2.0`, and `v1.3.0`. Version bumps have generally been separate commits. Change versions or perform release operations only when the task explicitly concerns a release, following the existing TagBot configuration.
