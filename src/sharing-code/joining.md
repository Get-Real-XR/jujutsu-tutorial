# Joining an existing project

We've just spent quite a bit of time getting our program onto a
server. If you're joining someone else's project, here's the part
of the book where you get to skip most of that work.

## A new checkout

Open a second terminal in the directory **containing** `hello-world`.
Let's play the person maintaining the project. For GitHub, substitute
your repository's clone URL for `hello-remote.git`. If you skipped
ahead, you can follow along with any project you can read. Substitute
its default branch and an actual topic branch in the examples.

```console
$ jj git clone hello-remote.git maintainer
$ cd maintainer
$ jj git remote list
$ jj bookmark list --all-remotes
$ jj log -r 'trunk() | @'
```

Mine showed two remote bookmarks. `trunk@origin` was tracked and
`topic@origin` was untracked. The clone also set `trunk()` to
`trunk@origin`. Try `jj config get 'revset-aliases."trunk()"'`.

Do we have to track `topic` to read the proposed change?

```console
$ jj git fetch --remote origin
$ jj log -r 'trunk()..topic@origin'
$ jj diff --from 'trunk()' --to topic@origin
$ jj file show -r topic@origin src/main.rs
```

There's the comment. Go look in your editor. It isn't in the file!
We've just reviewed a change without ever checking it out.

When starting a task, fetch first, check where `trunk()` points,
then make a new change on top of it.

```console
$ jj new 'trunk()'
$ jj st
```

A fresh clone already gave us an empty change there. We could have
used it directly. Leave this second terminal in `maintainer`. We'll
have a little work for it [in a minute](updating-trunk.md).

## I already have a Git checkout

This is an alternative. In a **clean practice clone**, finish any
pending Git operations first, then try the following at its root.

```console
$ git status --short --branch
$ jj git init --colocate
$ jj git colocation status
$ jj log -n 4
$ jj bookmark list --all-remotes
$ git status --short --branch
```

Compare Git's `HEAD` before and after. In my existing Git clone
the branch stayed checked out, but `trunk@origin` wasn't tracked by
`jj` yet. If yours looks like that and you want fetches to update
the local bookmark, try `jj bookmark track trunk@origin` and check
the list again, substituting your actual branch name.

Keep using the editor and build tools you like. If you had a particular selection of staged
hunks in mind, see [splitting changes](../real-world-workflows/splitting.md)
before mixing Git and `jj` writes. We'll [look inside this arrangement](../advanced/colocated-repositories.md)
later.

## I'm working on a fork

Say `origin` is yours and `upstream` is the project. If the second
remote is missing, add it once with `jj git remote add upstream URL`,
using the project's clone URL. Then check the actual names.

```console
$ jj git remote list
$ jj git fetch --remote upstream
$ jj bookmark list --all-remotes
$ jj new main@upstream
```

That last command assumes the project uses `main`. You can start on
`main@upstream` even without a local `main`. When you're ready to
share, push your own topic to `origin`. Open the PR from that topic
to the project's default branch.

Back to our first terminal in `hello-world`. I think our reviewer
has noticed something about that comment.
