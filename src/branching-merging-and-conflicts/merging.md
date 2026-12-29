# Merging anonymous branches

<div class="revision" role="group" aria-label="Revised passage">

```console
$ jj log -r 'heads(all())'
```

We've got “add better documentation” and “create hello and goodbye
functions.” Both are children of “only print hello world.” We're
editing the functions. Let's pretend another change landed while
we were busy.

```console
$ jj new @- -m "add a project note"
$ echo 'An example.' > NOTES.md
$ jj log --limit 5
```

Three children of the same parent. I'll use descriptions in the
commands so you can type them too. Short change IDs work just as
well. Check the selections if you've repeated any exercises.

## Merging branches

What is a merge, anyway? A change with more than one parent.
How do we make a change?

```console
$ jj new @ 'description(substring:"better documentation")' -m "merge better documentation"
$ jj log --limit 6
$ jj file list
```

`jj new` again! If you've seen `jj merge` in older examples, it
was removed in 0.24. Here we pass two parents to `jj new`. Open
`README.md` and `NOTES.md`. We've got both. Open `src/main.rs`.
Still the old program. Why?

```text
                 documentation ----.
                /                   \
only hello ----+----- note ---------- merge (@)
                \
                 functions
```

We left the functions sitting on their own branch. I wonder how
many parents we're allowed to have.

In this private, single-writer practice repository, check that the
most recent operation is our merge. Then undo it. If you see a
different operation, [investigate first](../fixing-problems/operation-log.md).
Even a `jj log` can create a snapshot if you saved a file.

```console
$ jj --ignore-working-copy op log -n 2
$ jj undo
$ jj log -r 'heads(all())'
```

We're back on the note. Let's try all three this time.

```console
$ jj new @ 'description(substring:"better documentation")' 'description(substring:"goodbye functions")' -m "merge three branches"
$ jj log --limit 6
$ jj log -r @-
$ cargo run --quiet
Hello, world!
Goodbye, world!
```

There are *three* commits in `@-`. And our functions are back.
You might see `(empty)` on the merge. It means we didn't add
anything beyond the automatic combination of those parents.

## Rebasing branches

Suppose we wanted a straight line instead. Check that the merge
is still the last operation and undo just that experiment.

```console
$ jj --ignore-working-copy op log -n 2
$ jj undo
$ jj rebase -r 'description(substring:"goodbye functions")' -o @
$ jj log --limit 5
$ cargo run --quiet
Hello, world!
```

Wait. Didn't we just move the functions here? Where did goodbye go?

`-r` picked the revision to move. `-o` means *onto*. We put the
functions on top of the note. We're still editing the note! That's an
observation I learned from [Austin Seipp](https://github.com/thoughtpolice).
So much of what `jj` does happens right in its repository. We can
rearrange a branch without checking it out.

```console
$ jj edit @+
$ cargo run --quiet
Hello, world!
Goodbye, world!
$ jj rebase -r 'description(substring:"better documentation")' -o @
$ jj edit @+
$ jj log -n 4
```

`@+` means the children of `@`. Each time we used it with `edit`
here we had just one. Read upwards from “only print hello world.”
You should see the note, the functions and finally the documentation.

## How much am I moving?

Imagine we have this little history. The letters stand for change
IDs. Consider each row in the table starting from the same drawing.

```text
       B -- C -- D
      /
A ---+----- X
```

| Command | What ends up above X? | What stays on the old side? |
| --- | --- | --- |
| `jj rebase -r C -o X` | C | D gets reattached to B |
| `jj rebase -s C -o X` | C, then D | B |
| `jj rebase -b C -o X` | B, C and D | A |

`-b` includes the ancestors on our side since the histories split,
plus their descendants. That last part can include another person's
work. Look at `jj log -r '(X..C)::'` first, using real IDs.

One last trick. We can insert a change in the middle too.

```text
start                   B -------- C
jj new -B C             B -- @ --- C
jj new -A B             B -- @ --- C
```

The two drawings agree because B has just one child and C has one
parent. With a fork, `-A B` can pull multiple children along.
`-B C` starts from C's parents. Those options work with `jj rebase`
too.

A rebase can be refused, for instance if we'd rewrite an immutable
commit. But what if the problem is simply that two people changed
the same line? Let's find out.

</div>
