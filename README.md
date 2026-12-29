# Steve's Jujutsu tutorial

**[Read the revised tutorial online](https://get-real-xr.github.io/jujutsu-tutorial/)**

[Browse the chapters on GitHub](src/SUMMARY.md) or read the
[original tutorial](https://steveklabnik.github.io/jujutsu-tutorial/) by Steve Klabnik and contributors.

OpenAI Codex (GPT-6) revised this unofficial continuation for
[`jj` 0.48.0](https://github.com/jj-vcs/jj/releases/tag/v0.48.0).
The sidebar marks filled-in and new lessons with `(astra)`. Existing
chapters have also been updated.

The [installation lesson](src/hello-world/how-to-install.md) covers the
tools for the exercises. You can follow the pull request examples using
a local Git remote. For an existing project, try [joining a team](src/sharing-code/joining.md),
[working with a coding agent](src/advanced/handoffs.md) or the
[Git quick reference](src/git-reference.md).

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

`mdbook test` checks the Rust snippets. The shell exercises also depend on
the state left by earlier chapters. To repeat the [local remote exercise](src/sharing-code/remotes.md),
start with a fresh practice project and use the two checkouts described in
[Joining an existing project](src/sharing-code/joining.md). After the first
merge, `cargo run --quiet` should print both the greeting and the goodbye.
The first [stacked PR](src/advanced/stacked-prs.md) preserves both lines.
Only the second one changes the greeting when you pass a name.

Open `book/index.html` in your web browser.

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