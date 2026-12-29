# Updating trunk from upstream

Quick question. Someone has added a file to `trunk` on GitHub. We run
`jj git fetch`. Do we have the file?

Here are two perfectly reasonable ways to answer that question. Let's
try both of them.

We'll pick up where we left off in [the last section](updating-prs.md).
We have a pull request open, with `@` on "add a new function," and
"add a comment to main" just below it. Leave that pull request open!
On GitHub, in your **example repository**, add a `CONTRIBUTING.md` file
directly to `trunk`. Mine says "Please be nice."

> The examples added in this edition use `jj` 0.47.1. If you installed
> 0.23.0 way back in [Hello, world!](../hello-world/how-to-install.md),
> check `jj --version` and [update jj](https://docs.jj-vcs.dev/latest/install-and-setup/)
> before following along.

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
@  vktnlkqz reader@example.com 2026-12-29 08:19:16 push-vmunwxsksqvk e29c4873
│  add a new function
○  ommwosrr reader@example.com 2026-12-29 08:19:16 cecddd16
│  add a comment to main
~
```

The first one asks "what do they have that we don't?" The second one
asks "what do we have that they don't?" All I did was switch the two
sides of the `..` around.

Here's the shape of our history, with the older commits on the left.

```text
        add a comment to main ---- add a new function (@)
       /
old trunk ---- Write a contributing guide (trunk@origin)
```

Which of those two changes on the top row should we start with? If
we use `-s @`, we'll move the function and leave the comment behind.
Oops.

```console
$ jj log -r 'roots(trunk@origin..@)'
```

That should give us just "add a comment to main." `roots` picks the
changes that have no ancestors *in the set we gave it*. Now we can
move that change and everything built on top of it with `-s`.

```console
$ jj log -r 'roots(trunk@origin..@)::'
$ jj rebase -s 'roots(trunk@origin..@)' -o trunk@origin
Rebased 2 commits to destination.
```

Check that first command before running the second. If there are other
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
and check your diff again. When you're happy with it, use your own
pull request's bookmark in place of mine.

```console
$ jj git push --remote origin --bookmark push-vmunwxsksqvk --dry-run
```

A sideways move makes sense here. The change IDs stayed the same, but
we've replaced two commits with two new commits that have different
parents. If this is your branch and that's the update you intended,
leave off `--dry-run` to send it. We never needed to push `trunk`.
