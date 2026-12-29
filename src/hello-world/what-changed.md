# What changed?

I've developed an extremely efficient way to review my work.

```console
$ jj diff
```

Nothing. Ship it!

Wait a second. We just added a comment. Where did it go?

```console
$ jj diff -r @-
$ jj show @-
$ jj log -p -r 'ancestors(@, 3)'
```

`jj diff` starts with `@`. We made an empty change after adding the
comment. `jj diff -r @-` shows what its parent introduced. `jj show`
also tells us who did it and why. `-p` on the log gives us a patch
for each commit. Scroll down far enough and you'll see the creation
of the program itself.

## Two ends of a diff

```console
$ jj diff --from @-- --to @ --summary
M src/main.rs
$ jj diff --from @-- --to @ src/main.rs
```

Here we're comparing two trees. Try swapping `--from` and `--to`.
Congratulations, you've just written a patch removing the documentation.
We haven't touched the file on disk.

Later, when we have a stack built on the current `trunk()`, we'll use
`jj diff --from 'trunk()' --to @` to read the whole thing. If trunk
has moved ahead, check the common starting point first. Otherwise
you'll also see the effect of comparing against work missing from
your branch.

## Who wrote that?

```console
$ jj file show -r @-- src/main.rs
$ jj file annotate src/main.rs
$ jj file search -p Hello 'glob:"src/**/*.rs"'
$ jj log -p src/main.rs
```

There's something very satisfying about asking who wrote a particular
line and being told, once again, that it was you. Look for two
different change IDs in the annotation. Find the one for the comment
and try `jj show` with that ID.

`@--` selects a revision. `glob:"src/**/*.rs"` selects files. We call
the first sort of expression a *revset* and the second a
[fileset](https://docs.jj-vcs.dev/latest/filesets/). The outer quotes
let `jj` do the matching, even for files missing from your current
checkout.

## How much of a mistake did I make?

Add `// temporary` above the program and `// keep this` at the end.
Save. Let's get rid of just the first addition.

```console
$ jj diff
$ jj restore -i src/main.rs
$ jj diff
```

In the built-in picker select only the removal of the temporary
line. With a two-pane editor, leave the result with `// keep this`
at the end. Check the resulting diff. You should have just the second addition.
For this exercise we can throw that away too. Check that it's the
only edit in this file first.

```console
$ jj restore src/main.rs
$ jj diff
```

Without the path we'd be restoring every file in the change. I find
that's an excellent reason to get into the habit of typing paths.

## And that file I wanted to ignore?

Put a harmless line in `target/note.txt`. It's ignored. Let's make
a deliberate exception and then change our minds.

```console
$ jj file track --include-ignored target/note.txt
$ jj diff --summary
A target/note.txt
$ jj file untrack target/note.txt
$ jj st
```

The note is still on disk. `untrack` needs an ignore rule in place
or the next snapshot would pick it right back up. Use `jj file track PATH`
for ordinary paths excluded by your automatic tracking settings.
`--include-ignored` can also override the size limit. Check the
contents before using it. Untracking a file doesn't erase earlier
copies from history.

We're back at an empty `@`. Have a look at `jj diff -r @-` one more
time. There's our comment.
