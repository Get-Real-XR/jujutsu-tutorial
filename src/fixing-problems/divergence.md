# One change, two versions

When we changed “See you later!” to “Bye!” the old version disappeared
from the ordinary log. Suppose two people each started with the
*same* draft and made different edits before either saw the other.
Which version should disappear?

Let's leave `recovery` alone for the next chapter. Start a different
practice repository in the directory containing it. Only run this
experiment in that new repository, with one writer.

```console
$ jj git init drafts
$ cd drafts
$ echo Hello > hello.txt
$ jj describe -m "Hello"
$ jj bookmark create draft
$ jj describe -m "Greet the reader"
$ jj --ignore-working-copy op log -n 2
```

We just rewrote the description. Verify that the newest operation
is that description edit and the previous one created `draft`.
What if we had chosen a different description at exactly that point?

```console
$ jj --at-op @- describe -r draft -m "Say hello"
$ jj log -r 'divergent()'
$ jj bookmark list
```

Be careful with this trick. In `--at-op @-`, `@-` is the parent
**operation**. The command after it is a write. We made a second
edit starting from the state *before* “Greet the reader.” On my
machine `jj` reported a concurrent modification and reconciled the
operations. There are now two visible commits with one change ID.

## Reading the log

Mine looked roughly like this, with the dates left out.

```text
@  slotkyyw/1  9611b2d9  (divergent) Greet the reader
○  slotkyyw/0  4b2f6297  (divergent) Say hello
```

The suffixes let us distinguish two current versions. They can
change. Use your own **commit hashes** to compare exact versions.

```console
$ jj evolog -r 'divergent()'
$ jj show -s 9611b2d9
$ jj show -s 4b2f6297
$ jj diff --from 9611b2d9 --to 4b2f6297
$ jj log -r 'conflicts()'
```

No file differences. No conflicted file. A *divergent change*.
And `draft` may have a [bookmark conflict](../sharing-code/bookmark-conflicts.md)
because it followed both rewrites. Those are three different questions
we can ask about one pair of commits.

## I'd like one draft, please

Both versions here are mutable, ours, and meant to be the same
change. Check their descendants, then ask `jj` to combine them.

```console
$ jj log -r 'divergent()::'
$ jj --ignore-working-copy log -r 'divergent():: & working_copies()'
$ jj converge -r 'divergent()'
```

If asked to merge the descriptions, say yes and replace the whole
conflicted message with `Say hello to the reader`. Save and close.
Check the description too, even if the file diff was empty.

```console
$ jj op show -p
$ jj show -s draft
$ jj bookmark list
$ jj log -r 'conflicts() | divergent()'
$ jj evolog -r draft
```

One visible change. Two routes back through its history. When files
differ, converging can leave content conflicts, rebase descendants
and move bookmarks. Review all three.

## What if one version already landed?

A server can rewrite a commit while accepting it. Fetch, inspect the
landed version, and compare patches with `jj interdiff --from LOCAL --to LANDED`
using the exact hashes. Check for work that exists only on your side.
For example, if a later unpublished fix is still sitting on the old
version, move that fix onto the accepted version after inspecting
its descendants. Leave immutable history alone. There's no reason
to combine two patches again just because they share a change ID.

```console
$ cd ../recovery
```

Back to the goodbye and the milk. That was a whole lot of log output
for two files. I wonder if we can do something about that.
