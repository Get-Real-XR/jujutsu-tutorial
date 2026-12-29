# Responding to pull request feedback

Oh no! Someone has asked for changes to our pull request.

<div class="revision" role="group" aria-label="Revised passage">

> Could the documentation say what the function does, instead of
> asking somebody to add some documentation?

Well. Fair enough.

Some projects want an extra commit for each round of review. Some
want the patch cleaned up as you go. Let's try both on our own
practice branch. For the second half we'll assume we're the only
writer on `topic` and the project allows rewriting it.

## Adding a commit

In `hello-world`, `@` and `topic` should both be “add a comment to
main.” Start a child.

```console
$ jj new -m "respond to feedback"
```

Now replace the line we added with
`/// The main function runs when our program starts`.
Save the edit. Time for a small puzzle.

```console
$ jj diff
$ jj log -n 3
$ jj git push --remote origin -b topic --dry-run
```

There's our change. Why doesn't the push have anything to do?
`topic` still points at our original comment. The new change is
its child. Let's move the name forward.

```console
$ jj bookmark advance topic --to @
$ jj git push --remote origin -b topic --dry-run
$ jj git push --remote origin -b topic
```

Two commits on the PR. If that was what our reviewer wanted, we're
done. I find it easiest to think about the bookmark once, just
before pushing. I can make as many commits as I want in between.

## One commit, please

How about putting the fix in the original change? First check that
`@` is the response, its parent is our original comment and both
are ours to rewrite.

```console
$ jj log -r 'trunk..topic'
$ jj squash -u
$ jj bookmark list --all-remotes topic
$ jj diff --from topic@origin --to topic
```

`-u` uses the destination's message. The bookmark has followed the
squash onto the revised comment. There's a fresh empty `@` above it.
And that last diff is empty! The old two commits and the new single
commit produce exactly the same files.

```console
$ jj log -r 'trunk..topic'
$ jj git push --remote origin -b topic --dry-run
```

We expect a sideways move. Check the old and new tips. Rewriting a
published branch can invalidate review comments or disrupt someone
building on it. Only proceed on the practice branch or where this
is agreed. If a push is rejected, [fetch and compare](bookmark-conflicts.md).

```console
$ jj git push --remote origin -b topic
```

## A review comment on the first of two changes

Our users have written in. They miss the goodbye.

```console
$ jj new topic -m "restore the goodbye"
```

Add `print("Goodbye, world!");` just below the hello inside `main`.
Run the program and update the PR.

```console
$ cargo run --quiet
Hello, world!
Goodbye, world!
$ jj bookmark advance topic
$ jj git push --remote origin -b topic --dry-run
$ jj git push --remote origin -b topic
```

One more review comment. We missed a period at the end of the
documentation. I'd like to fix that in the first change.

```console
$ jj edit @-
```

The goodbye went away. Good. Add the period after “starts” and save.

```console
$ jj st
$ jj next --edit
$ jj log -r 'trunk..topic'
$ jj interdiff --from topic@origin --to topic
$ jj interdiff --from topic@origin- --to topic-
$ jj diff --from topic@origin --to topic
```

Look closely at the two `interdiff` commands. The first compares
what the two *tip commits* do. Both add the same goodbye, so there's
nothing to see. The second compares their parents' patches. There's
our punctuation. The final command compares the two entire trees.
In this case we get the same little period.

Both commit IDs have changed. We only edited one file in one change,
and didn't move a single bookmark by hand.

```console
$ jj git push --remote origin -b topic --dry-run
$ jj git push --remote origin -b topic
```

Leave the PR open. Meanwhile somebody's been working on `trunk`.

</div>
