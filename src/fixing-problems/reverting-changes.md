# Reverting changes

Bad news. We've shipped "Say hello," and it turns out that some of
our users would prefer a little peace and quiet.

We'd like to keep "Say goodbye." And we'd like anyone looking at the
history of our program to see both the day we added the greeting and
the day we took it out.

Back in `recovery`, let's pretend the two commits we just got back
have already been published. No actual pushing required.

```console
$ jj diff -r @-- --summary
A hello.txt
$ jj diff -r @- --summary
A goodbye.txt
```

I like doing this before a revert. Where am I standing? What exactly
am I about to undo?

```console
$ jj revert -r @-- -B @
$ jj log
@  tsuvmsor reader@example.com 2026-12-29 08:18:33 7bece7df
│  (empty) (no description set)
○  nxwytvyt reader@example.com 2026-12-29 08:18:33 336affab
│  Revert "Say hello"
○  lorlmysw reader@example.com 2026-12-29 08:18:33 f7d5f928
│  Say goodbye
○  tnmzosqr reader@example.com 2026-12-29 08:18:33 0a00fe9d
│  Say hello
◆  zzzzzzzz root() 00000000
```

There are two separate decisions in that command.

* `-r @--` says *which* change we'd like to reverse. When we ran
  the command, we were two steps away from "Say hello."
* `-B @` says *where* we'd like the new commit to go. `-B` is short
  for `--insert-before`. We slipped it in just before our empty working
  copy, after "Say goodbye."

Here's a little gotcha. What's `@--` **now**? Count the lines up
there before you look.

```console
$ jj diff -r @-- --summary
A goodbye.txt
$ jj diff -r @- --summary
D hello.txt
$ jj file list
goodbye.txt
```

Right! `@--` has changed its mind about which commit it refers to.
If you're going to refer to "Say hello" a few more times, grab its
change ID from your log. Mine is `tnmzosqr`.

The original change added a file, so its inverse deletes that file.
Restoring the entire project to the point before "Say hello" would
have lost us `goodbye.txt` as well. That's a pretty big difference
for such a small program.

What if "Say goodbye" had changed the contents of `hello.txt`? Now
we'd have a perfectly good question for a human. Should we delete the
file, or keep the newer edits? If you get a conflict, inspect it with
`jj st`, [resolve it](../branching-merging-and-conflicts/conflicts.md)
in the revert change and check the resulting diff. In a real project
I'd run the tests and send that new commit through review like any
other change.

We've been talking about the history of our *program*. Where did the
squash go? Or the undo? They clearly happened. Yet I can't find either
of them in `jj log`.
