# ŚN1E 1.2

![ŚN1E particle simulator: red particle trails and simulation controls.](docs/screenshot.png)

A single-file, browser-based GPU particle simulator from [Tempolux](https://www.tempolux.life).
By Rafał Borkowski. HTML, JavaScript, WebGPU and WGSL. MIT licensed; see `LICENSE`.

## Run

Serve this folder on localhost and open **`SN1E.html`** in a WebGPU-capable browser.
The filename is version-independent; releases are identified by Git tags.
Version **1.2** uses the latest preserved
snapshot, `iter322_pipeline`, without modifying its source.

The website's [Programs section](https://www.tempolux.life/?scene=CARTRIDGES&lang=en)
also provides runnable Tempolux applications; its deployed snapshot may differ from this repository.

## Releases and history

- **1.2:** `v1.2`, the latest preserved iteration, selected by the author on 2026-11-26.
- **1.1:** `v1.1` and `release/1.1-original`, preserving the original official release
  commit `391ae21ab1ac3bd245625b03b3967d8438f5a2cc` and its exact source.
- [Current file history](https://github.com/rpbk/SN1E/commits/main/SN1E.html)
- [Full imported history before the rename](https://github.com/rpbk/SN1E/commits/archive/post-1.1/TPX_SN1E_11.html)
- [Archive through 1.1](https://github.com/rpbk/SN1E/tree/archive/pre-1.1)
- [Complete archive through iter322](https://github.com/rpbk/SN1E/tree/archive/post-1.1)

The existing two GitHub commits were preserved without rewriting. Archived snapshots
change the same HTML file; duplicate source copies are recorded as aliases, not extra edits.
The 1.1 source is byte-identical to the archived `iter246_ui_glif`.
Older tags and archive branches retain `TPX_SN1E_11.html`. On `main`, it was
renamed to `SN1E.html` without changing its contents. Git can follow this rename.

## Retrospective reconstruction

The archived development history was imported on 2026-11-26. The sequence is a
**provisional reading order, not recovered original Git ancestry**. Author dates
use archived filesystem modification times as proxies, not independently verified
creation dates. Committer dates record the real import. Missing iterations were not invented.

`history.json` records source filenames, hashes, dates, aliases and exclusions.
Every unique imported snapshot was verified against its preserved source after
reading the corresponding Git object. Formatting changes can contribute to large
diffs; `git diff --ignore-space-at-eol` can help distinguish line-ending changes.

```sh
git log --all --graph --oneline
git log --follow --format=fuller -- SN1E.html
git diff v1.1 v1.2 -- TPX_SN1E_11.html
```
