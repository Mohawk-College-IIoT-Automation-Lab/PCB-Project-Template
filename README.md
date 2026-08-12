# KiCad Project Template

A standardized starting point for new PCB projects. It includes custom KiCad
settings (text variables, field templates, design rules, jobset) and links the
shared ECAD component library (symbols, footprints, 3D models) as a Git
submodule under `lib/`.

The ECAD library in turn includes the **CERN KiCad footprint library** as a
nested submodule under `lib/cern_lib/`. Because it is nested, the recursive
flags in the commands below are required — without them the CERN footprints
will be missing.

---

## Prerequisites

- Git 2.13 or newer (for sane submodule defaults) — check with `git --version`.
- KiCad 10.0 or later.
- Nothing extra is needed to use the CERN **footprints** — they are plain
  `.pretty` libraries. The CERN **symbol** library is intentionally **not**
  included (see "The CERN library" below).

---

## Starting a new project from this template

1. On GitHub, click **Use this template** to create your new project repo.

    > **Important:** GitHub's template feature copies the `.gitmodules` file but
    > **not** the contents of any submodule. After cloning your new repo you must
    > initialize the submodules yourself (next step).

2. Clone your new project **with all submodules** (this pulls in both the ECAD
   library and the nested CERN library):

    ```
    git clone --recurse-submodules <your-new-repo-url>
    ```

    If you already cloned without that flag, populate every submodule with:

    ```
    git submodule update --init --recursive
    ```

    The `--recursive` flag is what reaches the nested `lib/cern_lib/` submodule.

3. (Optional, recommended) Load the repo's convenience Git settings:

    ```
    git config --local include.path ../.gitconfig
    ```

    This enables quality-of-life behavior for working with submodules (clearer
    `git status`/`git diff` output and a safety check before pushing). It is
    optional and only affects your local clone.

---

## The CERN library (`lib/cern_lib/`)

The ECAD library embeds the [CERN KiCad Libraries](https://gitlab.com/ohwr/cern-kicad-libs)
as a nested submodule at `lib/cern_lib/`.

**Only the footprint library is used.** The CERN symbol library is a
database-driven library (accessed over ODBC) and is intentionally left out: it
consumes significant resources and noticeably slows KiCad down, and for our
purposes the added symbols are not worth that cost. Only the CERN
`.pretty` footprint libraries are registered in `fp-lib-table`; there is no corresponding entry
in `sym-lib-table`.

If you ever _do_ want the CERN symbol/database library (ODBC driver setup,
`.kicad_dbl` configuration, etc.), follow the instructions in the CERN repo
itself rather than duplicating them here:

- CERN KiCad Libraries: https://gitlab.com/ohwr/cern-kicad-libs
- Their setup guide (README): https://gitlab.com/ohwr/cern-kicad-libs/-/blob/master/README.md

---

## Updating the library to the latest version (consuming)

Use this when you want to pull in newer symbols/footprints/3D models that have
been added to the shared library. Run from the **project root**:

```
git submodule update --remote lib
git submodule update --init --recursive
git add lib
git commit -m "Update component library to latest"
```

- The first command advances the `lib/` submodule to the newest commit on the
  ECAD library's `main` branch (the branch is configured in `.gitmodules`).
- The second command checks out any nested submodules — including
  `lib/cern_lib/` — to the commits the updated library now pins. Skipping it can
  leave the CERN footprints out of sync with the rest of the library.
- The last two commands record the new library commit as this project's pinned
  version, so the update is reproducible for anyone else on the project.

Each project pins a specific library commit. Updating is always a deliberate
act — the library never changes underneath an open project on its own.

> **Note on the CERN library:** `--remote lib` only advances the _ECAD library_
> to its latest. The CERN library moves only when the ECAD library's maintainer
> bumps its pointer — it does not track CERN's upstream automatically. That is
> intentional: the ECAD library controls exactly which CERN commit every project
> receives.

---

## Contributing new parts to the library (authoring)

Use this when you create a new symbol/footprint/3D model **while working in a
project** and want to push it back to the shared library so other projects can
use it.

> All work happens inside the `lib/` submodule, which is its own repository.
> Do **not** edit anything inside `lib/cern_lib/` — that is upstream CERN content
> and is managed by bumping its pointer in the ECAD library, not by local edits.

1. Move into the submodule and get onto a branch (a fresh clone leaves it in
   detached HEAD):

    ```
    cd lib
    git status
    ```

    If status shows `HEAD detached at <hash>`:

    ```
    git checkout main
    ```

    If that fails with _"Your local changes would be overwritten by checkout"_,
    stash first, switch, then restore:

    ```
    git stash
    git checkout main
    git stash pop
    ```

2. Stage, commit, and push your new part **to the library repo**:

    ```
    git add .
    git commit -m "[footprint] Add <part name>"
    git push
    ```

    > Once contributor review is enabled on the library, push a feature branch
    > and open a pull request instead of pushing to `main` directly.

3. Return to the project and record the new library commit as this project's
   pinned version:

    ```
    cd ..
    git add lib
    git commit -m "Update component library pointer"
    git push
    ```

    Step 3 is what links your project to the exact library commit containing the
    new part. Skipping it means the part exists in the library but your project
    still points at the old commit.

---

## Quick reference

| I want to...                                   | Run (from project root unless noted)                                       |
| ---------------------------------------------- | -------------------------------------------------------------------------- |
| Set up a freshly cloned project                | `git submodule update --init --recursive`                                  |
| Pull the latest shared library into my project | `git submodule update --remote lib` then `--init --recursive`, then commit |
| Add a new part to the shared library           | work inside `lib/`, push, then commit `lib` above                          |
| Refresh after pulling a teammate's changes     | `git submodule update --init --recursive`                                  |

---

## Helpful links

- [Submodules chapter — Pro Git book](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [`git submodule` reference](https://git-scm.com/docs/git-submodule)
- [`.gitmodules` reference](https://git-scm.com/docs/gitmodules)
- [CERN KiCad Libraries (upstream footprints)](https://gitlab.com/ohwr/cern-kicad-libs)
