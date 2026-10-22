## README

This folder is a wiki: a `Home.md`, a `_Sidebar.md`, and one markdown page per
topic. It is laid out for GitHub's wiki, and it also reads correctly straight
from the repository.

### Two kinds of page

| kind | location | owned by |
|---|---|---|
| **hand-written** | `wiki/*.md` (top level), including `Home.md` and `_Sidebar.md` | people |
| **generated** | `wiki/processes/<module>.md`, `wiki/functions/<module>/*.md`, `wiki/reference/*.md` | `tools/afd_report.py` |

`make wiki` rewrites every generated page and never touches a top-level page.
Do not edit a generated page by hand: the next `make wiki` will discard the
change. Edit `tools/afd_report.py` (for what is generated) or add a top-level
page (for prose).

Generated pages describe the code that is on disk *now*, so they are the right
place for exhaustive lists — every function, every memory block, every SVC. The
hand-written pages explain the findings and link to the generated lists instead
of copying them.

### Rebuilding

```sh
make export      # Ghidra → src/, asm/, symbols/, analysis/
make normalize   # make the emitted C compile
make wiki        # analysis/*.json, symbols/all.*, this folder's generated pages
```

`make distclean` removes `src/`, `asm/`, `symbols/`, `analysis/` and the
generated wiki directories, and deliberately keeps the hand-written pages.

### Writing a page

* **Name** it `Title-Case-With-Hyphens.md`, and link it as `[Text](Page-Name)`
  (no `.md` needed for a wiki, but keep the extension when linking from a
  generated page, which uses relative file paths).
* **Open** with a breadcrumb and a rule, e.g.
  `[Features](Home) > Link cable` followed by `---`, so a reader knows where
  the page sits. `Home.md` is the exception.
* **Cite evidence, not memory.** Addresses are exact and belong in a table.
  A claim that has not been measured belongs in [Open questions](Open-Questions),
  not in the body of a page.
* **Link out** to `docs/` for long-form reasoning; the wiki is a reference, not
  a second copy of the design documents.

### Publishing

Copy the contents of `wiki/` into a GitHub wiki repository (or point a wiki at
it); `Home.md` becomes the landing page and `_Sidebar.md` the navigation.
Generated pages then become wiki subpages under `processes/`, `functions/` and
`reference/`, which is why those names are stable.

### Guarantees

* No firmware bytes live in this folder. Extracted blobs stay in `build/`
  (git-ignored); see [Credits](Credits) for what comes from where.
* Every number on a hand-written page is traceable to `docs/`, `analysis/`,
  `symbols/`, or a run record under `tools/linkprobe/runs/`.
