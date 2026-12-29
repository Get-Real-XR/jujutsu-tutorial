# What happened to my bookmark?

My branch was fine when I went to lunch. Then someone pushed to it.
So did I. Neither of us even edited the same file.

Can we still have a conflict?

## Before lunch

In a fresh directory outside our other projects, make a practice
remote and give it a trunk and a topic. Everything in this section
stays on your computer.

```console
$ git init --bare --initial-branch=trunk practice.git
$ jj git init writer
$ cd writer
$ echo hello > base.txt
$ jj describe -m "Say hello"
$ jj bookmark create trunk
$ jj git remote add origin ../practice.git
$ jj git push --remote origin -b trunk
$ jj new trunk -m "Plan lunch"
$ echo lunch > plan.txt
$ jj bookmark create topic
$ jj git push --remote origin -b topic
```

Our teammate starts by cloning the project. Look at the bookmark
list before and after we ask to track `topic@origin`.

```console
$ cd ..
$ jj git clone practice.git teammate
$ cd teammate
$ jj bookmark list --all-remotes
$ jj bookmark track topic@origin
$ jj bookmark list --all-remotes topic
$ jj new topic -m "Pick a place"
$ echo park > place.txt
$ jj bookmark advance topic
$ jj git push --remote origin -b topic
```

The teammate has picked a lovely spot. Nobody's told me.

## After lunch

Back in the first checkout, make a different child. The last
command here is *supposed* to fail.

```console
$ cd ../writer
$ jj new topic -m "Pick a time"
$ echo noon > time.txt
$ jj bookmark advance topic
$ jj git push --remote origin -b topic
```

Mine said the reference unexpectedly moved on the remote. Good!
The last time we saw `topic` it pointed to “Plan lunch.” Updating
it blindly would take “Pick a place” off the shared branch.

```console
$ jj git fetch --remote origin
$ jj bookmark list --all-remotes topic
$ jj log -r 'bookmarks(topic)'
$ jj log -r 'conflicts()'
```

`topic` is conflicted. The bookmark list shows the common old
target with a minus and two proposed targets with pluses. The bare
name is ambiguous, so we used `bookmarks(topic)` to see both.
The last log is empty. No file has a conflict!

```text
                Pick a time   (@)
              /
Plan lunch --+
              \
                Pick a place  (topic@origin)
```

## Keeping both

Read `jj show @` and `jj show topic@origin`. We agree we want a
merge here. We've checked the two tips, so we can name them both.

```console
$ jj new @ topic@origin -m "Meet in the park at noon"
$ jj file show place.txt
park
$ jj file show time.txt
noon
$ jj st
$ jj bookmark set topic -r @
$ jj git push --remote origin -b topic --dry-run
```

A forward move from our teammate's commit! Once you've verified
that, finish the push.

```console
$ jj git push --remote origin -b topic
```

A project that wants a straight line might prefer rebasing our
unpublished change onto `topic@origin`, checking the result, then
setting `topic` to that revision. What matters is that we made a
decision about both patches before choosing a name for the result.

## Four ways to stop working on something

Let's try an experiment on our practice remote. Start a fresh child
of trunk so we're out of the way.

```console
$ jj new trunk
$ jj bookmark untrack topic@origin
$ jj bookmark list --all-remotes topic
$ jj bookmark track topic@origin
$ jj bookmark forget topic
$ jj bookmark list --all-remotes topic
```

`untrack` left our local name in place. `forget` removed the
local name and stopped tracking the remote. Neither tells the
server to delete anything. One more experiment.

```console
$ jj bookmark track topic@origin
$ jj bookmark delete topic
$ jj git push --remote origin -b topic --dry-run
```

This time the preview proposes **deleting the remote branch**.
Leave it at the dry run. This is why I like to ask what I mean by
“clean up” first.

And `jj abandon`? That removes a *change* from visible history.
It can rebase children and delete bookmarks pointing at the change.
`--retain-bookmarks` moves them to parents instead, which may also
be quite the wrong place. When all you want to lose is a local
name, use `jj bookmark forget`.

The [bookmark guide](https://docs.jj-vcs.dev/latest/bookmarks/)
has more examples. We're done with `writer` and `teammate`. Leave
them separate from our Rust project.
