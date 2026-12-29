# Viewing the current status with `jj st`

<div class="revision" role="group" aria-label="Revised passage">

```console
$ jj st --no-pager
Working copy changes:
A .gitignore
A Cargo.lock
A Cargo.toml
A src/main.rs
Working copy  (@) : yyrsmnoo bc915fcd (no description set)
Parent commit (@-): zzzzzzzz 00000000 (empty) (no description set)
```

`st` is short for `status`. If you leave off `--no-pager`, a long
result may open in a pager. Try `q` to get out of it. If you really
dislike pagers, `jj config set --user ui.paginate never` turns yours off.

I have a question. When did we run `git add`?

We didn't! There are four `A`s up there, and we haven't told `jj`
to add a single file. `A` means added, `M` means modified, and `D`
means deleted. You can still [pick out precisely the lines you want](../real-world-workflows/the-squash-workflow.md)
for a commit. We'll do that without a staging area.

## Did we make a commit?

Take another look at the last two lines. `@` is the working-copy
commit. `@-` is its parent. Our parent here is the empty root commit,
the foundation of the repository. It's always there. The four files
are the difference between that empty tree and `@`.

`yyrsmnoo` is the beginning of a **change ID**. `bc915fcd` is the
beginning of a **commit ID**. One uses the letters k through z, the
other uses hexadecimal. Each time we make another version of this
change, we'll get a new commit ID. We'll try it in a minute.

## When does that happen?

Save a file called `scratch.txt` with a word in it. Try these in order.

```console
$ jj --ignore-working-copy file list
$ jj st
$ jj --ignore-working-copy file list
```

The first list has four files. The last has five! Most repository
commands, even `jj st`, start by taking a *snapshot* of your saved
work. The first and last commands looked at the last recorded version.
`jj util snapshot` explicitly asks for a snapshot.

Delete just our practice file in your editor and run `jj st` again.
We're back to the four additions. That didn't require an “unstage”
command either.

What about the files Cargo put in `target`? We asked `jj` to ignore
them. An unsaved editor buffer is invisible to it too. New files over
the default 1 MiB limit need attention. Read any warnings, inspect
`jj config get snapshot.max-new-file-size`, and decide whether that
file belongs in version control. We'll [try tracking files by hand](what-changed.md)
shortly.

Both commits say `(no description set)`. Let's do something about one
of those.

</div>
