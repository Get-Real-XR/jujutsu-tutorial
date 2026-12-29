# Updating trunk from upstream

Quick question. Someone has added a file to `trunk` on our server. We run
`jj git fetch`. Do we have the file?

Here are two perfectly reasonable ways to answer that question. Let's
try both of them.

We'll pick up where we left off in [the last section](updating-prs.md).
In `hello-world` we're on the tip of `topic` with two changes,
“add a comment to main” and “restore the goodbye.” Leave that PR
open! In [our second checkout](joining.md), `maintainer`, let's
make a change directly on top of `trunk`. Only do this with our
own example remote. On GitHub you could instead add the file in
the web interface on the example repository's `trunk`.

```console
$ jj st
$ echo 'Please be nice.' > CONTRIBUTING.md
$ jj describe -m "Write a contributing guide"
$ jj bookmark advance trunk
$ jj git push --remote origin -b trunk --dry-run
$ jj git push --remote origin -b trunk
```

Come back to `hello-world`. Don't touch the files here.

## Where's my file?

```console
$ jj git fetch --remote origin
Fetching from Git remotes: origin
bookmark: trunk@origin [updated] tracked
$ jj file show -r trunk@origin CONTRIBUTING.md
Please be nice.
$ jj file show -r @ CONTRIBUTING.md
Error: No such path: CONTRIBUTING.md
```

That last command can't find the file. How about that? We've downloaded
the commit, we can read the file in it, and we haven't changed a single
line of the program we're working on.

Here are the names we care about. Run `jj bookmark list --all-remotes trunk`
to see where yours point.

* `trunk@origin` is where we last saw `trunk` on `origin`.
* `trunk` is our local bookmark. Since we're tracking `trunk@origin` and
  haven't moved `trunk` ourselves, the fetch moved it forward too.
* `@` is still the tip of our pull request.

If you called the project's remote `upstream` and your fork `origin`,
fetch from `upstream` and use `trunk@upstream` below. You can use that
name directly, even without a local `trunk`. If your local bookmark has
a conflict, have a look at [both sides](https://docs.jj-vcs.dev/latest/bookmarks/#conflicts)
before deciding where it ought to go.

## Do we need to do anything else?

Maybe we're finished! If we were about to start an unrelated change,
`jj new trunk@origin` would start it with the new file in place.

But let's say we'd like to try out our *existing* pull request on top
of the latest code. I like to ask two questions first.

```console
$ jj log -r '@..trunk@origin'
◆  qnntuvyv reader@example.com 2026-12-29 08:19:16 trunk 1143e727
│  Write a contributing guide
~
$ jj log -r 'trunk@origin..@'
@  vktnlkqz reader@example.com 2026-12-29 08:19:16 topic e29c4873
│  restore the goodbye
○  ommwosrr reader@example.com 2026-12-29 08:19:16 cecddd16
│  add a comment to main
~
```

The first one asks "what do they have that we don't?" The second one
asks "what do we have that they don't?" All I did was switch the two
sides of the `..` around.

Here's the shape of our history, with the older commits on the left.

```text
        add a comment to main ---- restore the goodbye (@)
       /
old trunk ---- Write a contributing guide (trunk@origin)
```

Which of those two changes on the top row should we start with? If
we use `-s @`, we'll move the goodbye and leave the comment behind.
Oops.

```console
$ jj log -r 'roots(trunk@origin..@)'
```

That should give us just "add a comment to main." `roots` picks the
changes that have no ancestors *in the set we gave it*. Now we can
move that change and everything built on top of it with `-s`.

If the PR has already landed, [check the result](#landing-our-first-pr)
before doing any more rebasing. For our still-open PR, let's be
picky. `exactly(…, 1)` makes this command stop if the roots don't
look the way we expect.

```console
$ jj log -r 'roots(trunk@origin..@)::'
$ jj --ignore-working-copy log -r 'roots(trunk@origin..@):: & working_copies()'
$ jj rebase -s 'exactly(roots(trunk@origin..@), 1)' -o trunk@origin
Rebased 2 commits to destination.
```

Check the first two results before running the rebase. If there are other
branches or workspaces depending on the comment, we'd move those too.
Here we have just our two changes, both ours to rewrite.

```console
$ jj file show -r @ CONTRIBUTING.md
Please be nice.
$ jj diff --from trunk@origin --to @ --summary
M src/main.rs
```

There's the file! And there's no mention of it in our diff. That's
exactly what we want. The person reviewing our pull request has already
seen their own contribution guidelines.

If you have a conflict, [resolve it](../branching-merging-and-conflicts/conflicts.md)
and check your diff again. When you're happy with it, preview the update.

```console
$ jj git push --remote origin --bookmark topic --dry-run
```

A sideways move makes sense here. The change IDs stayed the same, but
we've replaced two commits with two new commits that have different
parents. If this is your branch and that's the update you intended,
leave off `--dry-run` to send it. We never needed to push `trunk`.

## Landing our first PR

On GitHub, merge the example PR now, using a merge commit for this
exercise. With the local remote, play the maintainer again. In
`maintainer` fetch and review the **whole** change before merging.

```console
$ jj git fetch --remote origin
$ jj log -r 'trunk..topic@origin'
$ jj diff --from trunk --to topic@origin
$ jj new trunk topic@origin -m "Merge first PR"
$ cargo run --quiet
Hello, world!
Goodbye, world!
$ jj bookmark advance trunk
$ jj git push --remote origin -b trunk --dry-run
$ jj git push --remote origin -b trunk
```

Back in `hello-world`, regardless of where you merged it, fetch and
inspect the result. Our working copy may have become immutable, in
which case `jj` will have made a fresh child for us.

```console
$ jj git fetch --remote origin
$ jj bookmark list --all-remotes
$ jj log -r 'trunk@origin..topic'
$ jj new trunk@origin
$ cargo run --quiet
Hello, world!
Goodbye, world!
```

If the server deleted `topic` and the local name disappeared when
you fetched, skip that log command. Inspect `jj log -r 'ancestors(trunk@origin, 4)'`
and the merged files instead.

| What happened on the server? | What should I check locally? |
| --- | --- |
| Merged the original commits | `trunk@origin..topic` is empty. The original commits are ancestors of trunk. |
| Squashed the PR | The old commits can still appear. Compare the landed patch with the combined PR and check the files before dropping any local work. |
| Rebased and merged | Compare each replacement with its original using `jj interdiff` and inspect the new base. The hashes may differ. |
| Automatically deleted the branch | Check which local bookmarks remain and whether you had extra commits. Don't recreate the branch just to clean it up. |

In the local exercise we have a true merge. Once we've checked it,
`jj bookmark forget topic` tidies up our local name and leaves
the remote branch alone. Skip this if the local name is already
gone. Keep `trunk`. We'll need it for [stacked PRs](../advanced/stacked-prs.md).

What if we *both* had pushed to `topic` while the review was going
on? Let's do that in a different repository.
