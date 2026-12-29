# The Squash Workflow

<div class="revision" role="group" aria-label="Revised passage">

If you like `git add -p`, I have a little experiment for you. Let's
build a commit a piece at a time. The first thing we're going to do
is give the commit a description. The second thing we're going to do
is stop editing it.

</div>

The workflow goes like this:

1. We describe the work we want to do.
2. We create a new empty change on top of that one.
3. As we produce work we want to put into our change, we use `jj squash` to move
   changes from `@` into the change where we described what to do.

In some senses, this workflow is like using the `git` index, where we have our
list of current changes (in `@`), and we pull the ones we want into our commit
(like `git add`).

## Starting work by describing it

Let's recap where we are in our project: `@` currently is an empty commit:

```console
$ jj log
@  ywnkulko reader@example.com 2026-12-29 08:00:03 46b50ed7
│  (empty) (no description set)
○  puomrwxl reader@example.com 2026-12-29 08:00:02 7a096b8a
│  it's important to comment our code
○  yyrsmnoo reader@example.com 2026-12-29 08:00:01 ac691d85
│  hello world
◆  zzzzzzzz root() 00000000
```

Let's describe the work that we want to do:

```console
$ jj describe -m "print goodbye as well as hello"
Working copy  (@) now at: ywnkulko 4bfe3940 (empty) print goodbye as well as hello
Parent commit (@-)      : puomrwxl 7a096b8a it's important to comment our code
```

This change is currently empty, but we've now given it a useful name. This
is the change we're going to build up over time. But for now, it's empty.

## Create a new empty change

We need a place to hold our changes until we decide if we want to put them in
our commit or not. So let's make a new one:

```console
$ jj new
Working copy  (@) now at: rkvxolny 5e020e00 (empty) (no description set)
Parent commit (@-)      : ywnkulko 4bfe3940 (empty) print goodbye as well as hello
```

We now have our change. It's also empty! There's no issue having two empty
commits, one after the other. And since we are using this like an index, we
don't really need to give it a name either. It's just a scratch space, but
since it's part of a change, we're "always committed" in a sense.

Now it's time for the fun stuff.

## Use `jj squash` to move things into our "real" change

Let's make a change to our code:

```rust
/// A "Hello, world!" program.

fn main() {
    println!("Hello, world!");
    println!("Goodbye, world!");
}
```

Now that our "feature" has been implemented, let's see our current changes:

```console
$ jj st
Working copy changes:
M src/main.rs
Working copy  (@) : rkvxolny aee5266d (no description set)
Parent commit (@-): ywnkulko 4bfe3940 (empty) print goodbye as well as hello
```

We now have an even wilder situation than before: our current change has stuff
in it, but the parent is empty! Let's change that. We want to take our change
from our "staging area" and put it into our commit (change). We can do that with
`jj squash`:

```console
$ jj squash
Working copy  (@) now at: oopolqyp 9fb63b14 (empty) (no description set)
Parent commit (@-)      : ywnkulko ed71bb54 print goodbye as well as hello
```

Lots of changes here! `@` is now empty, with no description, and the parent is
now no longer empty. Our changes are now in `ywnkulko`.

<div class="revision" role="group" aria-label="Revised passage">

## A little less than everything

We only had one modified file. We could have typed `jj squash src/main.rs`
and gotten the same result. Let's make that choice interesting.

In `src/main.rs`, add `// an experiment` above the first line and
`// another experiment` below the last one. Save the file. Then make
a little shopping list as well.

```console
$ echo milk > shopping.txt
$ jj diff --summary
A shopping.txt
M src/main.rs
$ jj squash -i src/main.rs
```

The path already took the shopping list out of consideration. In the
built-in diff editor, expand the file, select only the first addition
and confirm. Look for the key hints in your editor. Here's the part
I care about, drawn with the unchanged lines left out.

```text
selected      + // an experiment
              … the program …
unselected    + // another experiment
```

Where did those two lines end up?

```console
$ jj diff -r @- src/main.rs
$ jj diff
```

The first diff has our goodbye and the first experiment. The second
has the other experiment and some milk. Open `src/main.rs`. Both
comments are still there! We changed the history without changing
what's on disk.

Let's put it back the way we found it. In this private practice repo
with no other writers, check the last operation. If it's the interactive
squash, undo it. If you skipped the picker, skip the undo too.

```console
$ jj --ignore-working-copy op log -n 2
$ jj undo
$ jj diff
```

Both experiments should now be in `@`. Check before restoring them.

```console
$ jj restore src/main.rs
$ jj diff --summary
A shopping.txt
```

Just milk. We can discard this entire scratch change with `jj abandon`.
First check that it contains only the practice list and has no bookmarks
or children. Abandoning a change can delete bookmarks pointing at it
and rebase its descendants.

```console
$ jj abandon
$ jj st
$ jj diff -r @-
```

We have a fresh empty change on top of our goodbye. Next I'd like to
try a workflow where we [edit the change itself](the-edit-workflow.md).

</div>
