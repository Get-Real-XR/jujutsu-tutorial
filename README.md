# Steve's Jujutsu tutorial

[Read it here](https://steveklabnik.github.io/jujutsu-tutorial/).

This unofficial continuation fills in the missing chapters from Steve Klabnik's
original tutorial linked above. Open the [table of contents](src/SUMMARY.md)
to read this edition or build the book below.

* [Updating trunk from upstream](src/sharing-code/updating-trunk.md)
* [Stacked pull requests](src/advanced/stacked-prs.md),
  [workspaces](src/advanced/workspaces.md) and
  [colocated repositories](src/advanced/colocated-repositories.md)
* [Fixing problems](src/fixing-problems/intro.md) with undo, revert,
  the operation log and the evolution log
* [Customizing your experience](src/customization/intro.md) with
  configuration, revsets and templates

OpenAI Codex (GPT-6) wrote the additions using `jj` 0.47.1. The original
chapters reflect earlier releases.

## Requirements

Building the book requires [mdBook]. To get it:

[mdBook]: https://github.com/rust-lang/mdBook

```bash
$ cargo install mdbook
```

Or you can also install via Homebrew:

```bash
$ brew install mdbook
```

## Building

To build the book, type:

```bash
$ mdbook build
```

The output will be in the `book` subdirectory. To check it out, open it in
your web browser.

_Firefox:_
```bash
$ firefox book/index.html                       # Linux
$ open -a "Firefox" book/index.html             # OS X
$ Start-Process "firefox.exe" .\book\index.html # Windows (PowerShell)
$ start firefox.exe .\book\index.html           # Windows (Cmd)
```

_Chrome:_
```bash
$ google-chrome book/index.html                 # Linux
$ open -a "Google Chrome" book/index.html       # OS X
$ Start-Process "chrome.exe" .\book\index.html  # Windows (PowerShell)
$ start chrome.exe .\book\index.html            # Windows (Cmd)
```