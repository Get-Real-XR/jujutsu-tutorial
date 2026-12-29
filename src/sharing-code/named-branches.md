# Bookmarks and named branches

<div class="revision" role="group" aria-label="Revised passage">

We've managed to make several branches without coming up with a single
branch name. Unfortunately, “the one where I took out the goodbye
for the second time” is going to be a little hard to type into GitHub.

Back in `hello-world`, make sure `@` is “remove goodbye message.”
Let's give it a **bookmark**.

```console
$ jj bookmark create trunk
$ jj log -r 'ancestors(trunk, 2)'
$ jj bookmark list
```

I like `trunk`. You might prefer `main`. It's an ordinary local name
and it works anywhere we've used a change ID. `trunk()`, the revset
alias, can still point at the empty root. We haven't told a remote
about our little project yet.

## Where will the name go?

```console
$ jj new
$ jj log -n 2
```

If you're used to Git, you may be a little surprised. `trunk` is
still at “remove goodbye message.” Creating a child left the bookmark
alone. Let's move it ourselves.

```console
$ jj bookmark advance trunk --to @
$ jj log -n 2
```

You might get a warning that the new target is empty. Fair enough.
I was about to publish an empty commit with no description. Let's
put it back.

```console
$ jj show -s @-
$ jj bookmark move trunk --to @-
Warning: Moving bookmarks backwards or sideways: trunk
$ jj bookmark list
$ jj edit @-
```

Read the warning carefully. In `jj` 0.48 the move **already happened**.
Older instructions may use `--allow-backwards`. That flag is now a
deprecated no-op. Our little experiment was entirely local.

| I'd like to… | Command |
| --- | --- |
| Make a new name and catch a collision | `jj bookmark create NAME -r REV` |
| Bring an ancestor's name forward | `jj bookmark advance NAME --to REV` |
| Reposition an existing name | `jj bookmark move NAME --to REV` |
| Set a name whether or not it exists | `jj bookmark set NAME -r REV` |

Now for the funny part. If we *rewrite* a change that has a bookmark,
the bookmark usually follows it. And when we fetch, a tracking
bookmark can move or even develop a conflict. We'll see both shortly.

```console
$ jj log -r 'trunk | @'
```

One commit, two ways of referring to it. Time to share it.

</div>
