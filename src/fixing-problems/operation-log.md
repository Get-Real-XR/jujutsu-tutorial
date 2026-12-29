# The Operation Log

It would be awfully handy if we could put our version control system
under version control.

```console
$ jj op log
```

We did!

Scroll down a bit. There's the revert we just did. There's an undo,
a redo, another undo, and, a little further back, our squash. We
undid the squash, and yet there's still a record of it. We can even
go look at the repository as it was when the two changes were squashed
together.

Let's do something slightly more interesting. In `recovery`, suppose
we'd like to mark the last release of our program. That was the one
with both "Say hello" and "Say goodbye" in it.

```console
$ jj bookmark create release -r @--
$ jj bookmark move release --to @-
$ jj bookmark create keep -r @---
$ jj bookmark list
keep: tnmzosqr 0a00fe9d Say hello
release: nxwytvyt 336affab Revert "Say hello"
```

I got the release right the first time, then helpfully moved it to
the wrong commit. And *then* I made a bookmark I'd like to keep.
What would `jj undo` undo right now?

## Finding the move

```console
$ jj op log -n 3
```

Here's an abbreviated version of mine. I've left the operation IDs
and the commands that produced them.

```text
@  47d06ee98d6b
│  args: jj bookmark create keep -r @---
○  3dc5e680e87b
│  args: jj bookmark move release --to @-
○  aaf7e3a307e5
   args: jj bookmark create release -r @--
```

See that `@`? In the *operation* log, it marks the current operation.
Three different operations, and we're still on the exact same
working-copy commit. We haven't touched a file!

The middle one is the one we're interested in. Substitute the ID
next to **your** move for `3dc5e680e87b` from here on out.

```console
$ jj op show 3dc5e680e87b
```

Towards the bottom you'll see something like this.

```text
Changed local bookmarks:
release:
+ nxwytvyt 336affab release | Revert "Say hello"
- lorlmysw f7d5f928 Say goodbye
```

There's a `+` next to the new value and a `-` next to the old one.
For an operation that changed files, try `jj op show -p` with its ID
to see the patch too.

Want a second opinion? Look at the bookmarks as they were immediately
*before* that operation. The little `-` at the end of the ID means its
parent, just like it did for commits.

```console
$ jj --at-op 3dc5e680e87b- bookmark list
release: lorlmysw f7d5f928 Say goodbye
$ jj bookmark list
keep: tnmzosqr 0a00fe9d Say hello
release: nxwytvyt 336affab Revert "Say hello"
```

I love this. We got to visit the past for exactly one command. No
need to remember how to get back.

## Undoing just the move

```console
$ jj op revert 3dc5e680e87b
$ jj bookmark list
keep: tnmzosqr 0a00fe9d Say hello
release: lorlmysw f7d5f928 Say goodbye
```

There's `keep`, and `release` is back where we wanted it. If you
look at `jj op log` again, you'll see a new operation recording the
fact that we reverted the move.

Compare that with [the previous section](reverting-changes.md).
`jj revert` took a *commit* and made a new commit reversing its patch.
`jj op revert` took an *operation* and reversed its effect on the
repository. Our bookmark move didn't even have a patch to reverse.

This worked particularly nicely because the two bookmarks had nothing
to do with each other. If we'd kept moving `release`, we might have a
bookmark conflict to sort out now. Check `jj st` and `jj bookmark list`
afterwards. In a shared repository, inspect the operation and coordinate
with anyone using the affected changes before reverting it. And a
local operation can't un-push a branch on GitHub.

So we can find a mistake if we remember *what we did*. What if all we
remember is that a file used to say something much funnier?
