# Does every commit pass?

I've written four commits. The tests pass. How many of those commits
have I tested?

One. Oops.

## A very small test suite

Start in a fresh directory outside the other examples. Use a project
you trust. We're about to run code from several different revisions.

```console
$ cargo new checks --lib --vcs=none
$ cd checks
$ echo /target/ > .gitignore
```

Replace `src/lib.rs` with this very compact library.

```rust
pub fn greeting() -> &'static str { "Hello" }
#[test] fn says_hello() { assert_eq!(greeting(), "Hello"); }
```

```console
$ cargo test --quiet
$ jj git init
$ jj describe -m "A passing test"
$ jj new -m "Document it"
$ echo 'Print Hello.' > README.md
$ jj new -m "Document the function"
```

Add `/// Returns a greeting.` above the function. While we're
here, introduce a typo. Change `"Hello"` to `"Helo"` **only in the
function**. Save the file. Leave the test alone.

```console
$ jj new -m "Fix the spelling"
```

Now correct the spelling in the function. Keep the documentation.

```console
$ jj bookmark create fixed
$ jj log -n 4
$ cargo test --quiet
```

Good. Try it across all four revisions. Expect a failure.

```console
$ jj run --ignore-changes -r 'fixed---::fixed' -- cargo test --quiet
```

Look for “Failed revision.” Mine was “Document the function.”
The test saw `Helo`. The range includes both endpoints. In a real
stack you might use `jj run --ignore-changes -r 'trunk()..@' -- cargo test`.

Why `--ignore-changes`? By default `jj run` can record changes made
by the command in each revision. That's useful for a mechanical edit.
Here we only wanted test results. The flag doesn't sandbox programs
or prevent other side effects.

## What if there were four hundred commits?

We know the first revision passed and the one just before our fix
failed. Let's search **between those two**. Stop anything else
using the working directory. Bisection checks out different versions
while it works.

```console
$ jj bisect run -r 'fixed---..fixed-' -- cargo test --quiet
$ jj st
$ jj log -n 5
```

The left side of `..` is our known good starting point, excluded
from the suspects. The right side is the known bad end. Bisection
expects a transition from good to bad that stays bad in the range.
Including the fix would break that assumption. It should identify
“Document the function.”

Check where `@` ended up. Aren't you glad we gave the tip a name?

## Fixing the middle

In our private four-commit project, go back to the correction and
fold it into the change with the typo.

```console
$ jj edit fixed
$ jj diff
$ jj squash -u
$ jj log -n 4
$ jj run --ignore-changes -r 'fixed--::fixed' -- cargo test --quiet
```

Three commits now. They should all pass. The fresh empty change on
top isn't part of the range.

## One last nit

The reviewer would like our library to occupy more than two lines.
If you have `rustfmt` installed, try these settings in this practice
repository. The formatter reads a file on standard input and writes
the result to standard output.

```console
$ rustfmt --version
$ jj config set --repo fix.tools.rustfmt.command '["rustfmt", "--edition", "2024"]'
$ jj config set --repo fix.tools.rustfmt.patterns '["glob:**/*.rs"]'
$ jj log -r 'fixed--::'
$ jj --ignore-working-copy log -r 'fixed--:: & working_copies()'
```

Check that the history is all ours to rewrite. `jj fix -s` starts
at the selected revision and processes descendants too.

```console
$ jj fix -s fixed--
$ jj op show -p
$ jj run --ignore-changes -r 'fixed--::fixed' -- cargo test --quiet
```

Open `src/lib.rs`. Much better. And if our formatter had made a
spectacular mess, how would we get out of it?
