# ŚN1E

A single-file, browser-based GPU particle simulator from [Tempolux](https://www.tempolux.life).
By Rafał Borkowski. HTML, JavaScript, WebGPU and WGSL. See `LICENSE` for the existing MIT license.

## Run

Serve this folder with a local HTTP server and open `TPX_SN1E_11.html` in a WebGPU-capable browser.
The published applications are available in [Programs](https://www.tempolux.life/?scene=CARTRIDGES&lang=en).

## Official release and development history

`main` keeps the exact HTML from the existing **ŚN1E 1.1 official release**, commit
`391ae21ab1ac3bd245625b03b3967d8438f5a2cc`. The original two commits were not rewritten.
The tag `release/1.1-original` points to that original release commit.

Archived snapshots change the **same HTML filename**, so each step has an ordinary Git diff:

- [History up to 1.1](https://github.com/rpbk/SN1E/commits/archive/pre-1.1/TPX_SN1E_11.html)
- [Later experimental history](https://github.com/rpbk/SN1E/commits/archive/post-1.1/TPX_SN1E_11.html)

The release corresponds to archived `iter246_ui_glif` after normalizing line endings.
Later experiments through iter322 are kept separately; they do not replace the official release.
The pre-release archive is connected to `main` with a provenance merge that leaves official source bytes unchanged.

## Reconstruction provenance

This history was imported retrospectively on 2026-11-26 from preserved snapshots.
The sequence is a **provisional reading order, not recovered original Git parentage**.
Historical author dates use file modification timestamps as proxies; they are not
independently verified creation dates. Committer dates record the actual import.
Identical source copies are aliases, not extra edits. No missing versions were invented.
`history.json` records original filenames, hashes, dates, aliases and exclusions without local source paths.
Formatting changes can contribute to large diffs; use `git diff --ignore-space-at-eol` when useful.
Every unique imported snapshot was verified byte-for-byte from its Git object against the preserved source.
