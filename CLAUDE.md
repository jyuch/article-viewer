# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`article-viewer` is a small Rust CLI static-site generator. Given an input directory of images arranged as `<input>/<category>/<article>/*.{avif,jpg,png}`, it writes `index.html` files **in place** into the input tree: one at the root (category list), one per category (article list), and one per article (lazy-loaded image list). The README is in Japanese.

## Commands

```sh
cargo build --release          # binary: target/release/article-viewer(.exe)
cargo run -- <input_dir>       # generate HTML into <input_dir>
cargo test --locked            # what CI runs (ubuntu, stable toolchain); there are currently no tests
cargo test <name>              # run a single test by name filter
cargo clippy                   # lint
```

## Architecture

All logic is in `src/main.rs`:

- `Cli` (clap derive) takes a single positional `input` path.
- `Index`, `Category`, `Article` are Askama templates bound to `templates/index.html`, `category.html`, `article.html`. Askama compiles templates at build time, so template changes require a rebuild, and template/struct field mismatches are compile errors.
- `main` walks exactly two directory levels with `scan_dir` (subdirectory names, sorted), collects images with `scan_file` (filenames filtered by extension, sorted), renders each template, and writes it with `write`, overwriting any existing `index.html`.

Behaviors to be aware of when changing the code:
- Extension matching is case-sensitive (`IMG.JPG` is ignored).
- Directories deeper than category → article are not traversed; non-image files at any level are ignored.
- Non-UTF-8 file/directory names are silently skipped.
- Templates emit relative links (`./{{ category }}/`, `./{{ page }}`), so the generated tree works when served or opened from any location.

## Build configuration

- `.cargo/config.toml` statically links the CRT on Windows MSVC (`+crt-static`) and sets `registry.global-min-publish-age = "7 days"` (cargo will not resolve crate versions published less than 7 days ago).
- Dependabot manages Cargo dependency updates.
